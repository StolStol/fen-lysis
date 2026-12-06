# **Chess Backend System — 3\. Implementation Plan**

**Governing Charter:** [1\. Central Core Document](https://docs.google.com/document/d/1lfImMmTgp0Q9XViPHsKKITX3YAKQm5yQ8G4UYc5SprA/edit)  
**Authoritative Reference:** [2\. Compiled Research](https://docs.google.com/document/d/1EGrLjpj84y7VWjs4LAjowI-3JyV1s0sO3mJzvJeaIsU/edit)

# **1\. System Topology and Technology Stack**

## **1.1 Recommended Implementation Stack**

Ingestion, bitboard replay, Zobrist hashing, and beam expansion require high CPU and I/O throughput. The design implements the core engine in Rust using a modular crate workspace. The system integrates an external Stockfish 19 UCI worker pool and an optional ONNX Runtime (ort) module for zero-IPC Maia behavioral inference.

| Layer | Technology / Crate | Technical Justification (per Compiled Research) |
| :---- | :---- | :---- |
| Chess Rules & Bitboards | Rust (`shakmaty` or custom bitboard engine modeled on `gigachess-rs`) | 44k–46k games/s streaming PGN import; 33.6M plies/s incremental Zobrist hashing; \~30 ns/ply branchless `moves2` replay. |
| Key-Value / LSM Storage | `rocksdb` (C++ bindings via Rust `rust-rocksdb`) with Ribbon filters & zstd | Supports Warm/Cold column families, pinned 7-bit/key Ribbon filters, offline SSTable bulk ingestion, and OS page-cache compression. |
| Bitmap & Posting Codecs | `roaring` \+ SIMD integer packing (`SIMD-BP128*` / VByte) | Optimal space and intersection speed across sparse (`f < 50k`) and dense (`f >= 50k`) posting tiers. |
| Live Engine Oracle | Stockfish 19 binary via managed async UCI pool | Native SFNNv16 NNUE, `UCI_ShowWDL`, `MultiPV`, deterministic node/depth budgets. |
| Parallelism & Async I/O | `rayon` (CPU ingestion/search) \+ `tokio` \+ `axum` (HTTP/JSON API) | Lock-free concurrent replay verification and bounded worker concurrency. |

## **1.2 Modular Workspace Architecture**

t  
chess-backend/  
├── crates/  
│   ├── chess-core/           \# Canonicalizer, FIDE EP/castling, 96b/48b Zobrist, moves2 codec  
│   ├── ingest-gigabase/      \# Lumbra's Gigabase OTB (.si4) extractor, curation gate, Q(g) scorer, SST builder  
│   ├── ingest-lichess-eval/  \# lichess\_db\_eval.jsonl.zst (418.7M) streaming indexer  
│   ├── position-index/       \# Warm/Cold RocksDB reader, Roaring filters, exact bridge & fallback search  
│   ├── eval-oracle/          \# Lichess Eval cache client, Stockfish 19 UCI pool, WDL-\>E converter, Maia ONNX hook  
│   ├── path-solver/          \# Stage 1 retrograde invariants, Stage 2 Beam/Weighted A\*, Stage 3 Memetic QD GA  
│   ├── meta-analyzer/        \# Certainty metric calculator, transposition diamond detector, PGN formatter  
│   └── api-server/           \# REST/gRPC gateway, request validation, observability, rate/budget limits  
├── config/                   \# Profiles: workbench\_b2.toml, web\_api\_b1.toml, skill\_priors.toml  
└── benchmarks/               \# Masked OTB holdout reconstruction suite & latency/collision tests

```

## 2. Component 1: Canonical Position & Chess Core (`chess-core`)

### 2.1 Core Data Structures
* **`CanonicalPosition`:** 12 piece bitboards (`[u64; 12]`), `side_to_move: bool`, `castling_files: u16` (bit `color * 8 + rook_file`, supporting both Standard and Chess960), `legal_ep_file: Option<u8>` (strict FIDE Article 9.2 check verifying at least one EP capture leaves own king out of check).
* **`PositionKey96`:** Struct `{ polyglot_64: u64, aux_32: u32 }`. Both hashes update incrementally in 4–6 XOR instructions per ply. The 48-bit Cold Prefix is extracted from `polyglot_64 >> 16`.
* **`SecondaryKeys`:**
  * `board_only_64: u64` (pieces + side to move only, ignoring castling and EP).
  * `material_sig_19: u32` (3 bits each for W/B Queens, Rooks, Minors, plus 1 bit side to move).
  * `pawn_skeleton_64: u64` (16-pawn bitboard hash, plus a center-6-file variant excluding a/h pawns).
* **`Move16` (`moves2` format):** Packed `u16`: bits `0..5` = `from_sq`, bits `6..11` = `to_sq`, bits `12..14` = promotion piece (0=none, 1=N, 2=B, 3=R, 4=Q), bit `15` = castling/special flag (castling encoded king-onto-rook for Chess960 compatibility).

### 2.2 Verification Functions
* `canonicalize_fen(raw_fen: &str) -> Result<(CanonicalPosition, NormalizationLog), FenError>`: Strips fields 5–6, sanitizes stale castling flags against actual piece locations, drops pseudo-legal or pinned en passant squares, and logs every normalization adjustment for `meta_analysis.assumptions`.
* `flip_color_vertical(pos: &CanonicalPosition) -> CanonicalPosition`: Performs zero-allocation rank inversion and color swap for reversed-color lookups.
* `replay_and_verify(start_pos, moves2_slice, target_pos) -> Vec<u16>`: Replays a `moves2` array via branchless bitboards and returns every ply index matching `target_pos` exactly.

## 3. Component 2: Historical Corpus Ingestion (`ingest-gigabase`)

### 3.1 Input Extraction from Lumbra's Gigabase OTB (`.si4`)
Lumbra's Gigabase OTB uses Scid v4 format (`.si4` index, `.sg4` move data, `.sn4` namebase; ~11M+ OTB games). Two extraction paths are supported:
1. **Direct Native `.si4` Binary Reader (Preferred):** Implement a streaming Rust reader per the reverse-engineered `si4spec` binary specification to decode `.si4` headers, `.sn4` interned name strings, and `.sg4` move streams directly without intermediate text expansion.
2. **Fallback Streaming Export:** Export `.si4` via Scid vs PC CLI (`scid` / `pgnscid`) into zstd-compressed PGN chunks and feed into the zero-allocation Rust `pgn-reader` pipeline (~4.5 minutes total on single core; <45 seconds across 8–16 cores).

### 3.2 Three-Stage Curation Gate and Quality Scoring
1. **Validation & Quarantine:** Replay every move through `chess-core`. Quarantine games with illegal moves, corrupted headers, aborted miniatures (<5 moves), or non-standard `[SetUp "1"]` puzzle fragments into a separate rejected log. Infer Chess960 strictly from starting FEN geometry.
2. **Dual-Hash Deduplication & Subsumption:** Compute `(final_pos_hash_96, cumulative_move_hash_64)`. Drop exact duplicates. When one game's move sequence is a strict prefix of another game between the same players and date, retain the complete game (subsumption).
3. **Static Historical Quality Score `Q(g)` (0–1000):**
   * `S_strength` (45%): Min/mean FIDE Elo when present; for pre-1971 games with missing Elo, query an embedded CSV lexicon of historical grandmasters, World Championship/Candidates/Olympiad event whitelists, and historical rating tables.
   * `S_format` (25%): OTB Classical (1.0) > OTB Rapid (0.8) > Correspondence (0.7) > Blitz (0.4).
   * `S_completeness` (15%): Penalize draws under 15 plies.
   * `S_annotation` (15%): Bonus if PGN/Scid record contains human commentary or variations.
4. **Impact-Ordered GameID Assignment:** Sort all surviving games by descending `Q(g)` (tie-break: descending date). Assign dense `u32` GameIDs `0 .. N-1`.

### 3.3 Storage Artifacts and Deployment Profiles
All artifacts are built offline and mounted read-only via atomic directory swap:
* `games.moves2` (~1.75 GiB for 11M games): Concatenated `Move16` arrays indexed by byte offset.
* `games.meta56` (~616 MiB): Fixed 56-byte record per GameID containing `moves2` byte offset, ply count, White/Black/Event interned IDs, Elo/prestige tier, date, result, quality score `Q(g)`, 8-byte `HomePawnData`, and 24-bit `FinalMatSig`.
* `namebase.dict`: Interned player/event/site dictionary.
* `filters.roaring` (~15–25 MiB): Pre-built in-RAM Roaring bitmaps for rating tiers (`2200+`, `2400+`, `2500+`, `2600+`, `2700+`, `Pre1970_Master`), time controls, results, decade buckets, and annotated flags.
* **Position Index (Selectable Profile):**
  * **Profile B1 (Recommended for Multi-User API; ~7.5 GiB disk, ~80 MiB pinned RAM):** RocksDB with `warm_positions` CF (96-bit key -> continuation stats + inline Top-8 GameIDs + `first_played_game_id` + adaptive VByte / SIMD-BP128* / Roaring postings) and `cold_positions` CF (48-bit prefix -> 4-byte GameID list), both configured with 7-bit/key Ribbon filters and zstd block compression.
  * **Profile B2 (Recommended for Single Workstation; ~3.5 GiB disk, ~650 MiB hot RAM):** RocksDB `warm_positions` CF only (`freq >= 2`), falling back to Rayon parallel `HomePawnData` + `FinalMatSig` signature-pruned `moves2` scan (~100 ms cold latency on 16 cores).
* **Secondary Structural Index (`pawn_index`):** Lightweight RocksDB CF mapping 64-bit pawn-skeleton hash -> top-K representative GameIDs for Stage-0 structural fallback.

## 4. Component 3: Lichess Evaluations Cache & Live Stockfish 19 Pool (`ingest-lichess-eval` & `eval-oracle`)

### 4.1 Ingesting `lichess_db_eval.jsonl.zst` (418,731,891 Positions)
1. Stream-decompress `lichess_db_eval.jsonl.zst` with multi-threaded `zstd` + parallel JSON line parsing (`simd-json` / `serde_json`).
2. Canonicalize each line's 4-field `fen` through `chess-core` (ensuring strict FIDE Article 9.2 en passant alignment with `position-index`). Compute `PositionKey96` and `material_sig_19`.
3. Select the highest-depth (and widest MultiPV) evaluation record per position; pack into a compact binary `EvalRecord` (~24–48 bytes):
   * `depth: u8`, `knodes: u32`, `pv_count: u8`, plus up to 5 `PvEntry` structs (`first_move: Move16`, `score_type: Cp | Mate`, `score_val: i16`, `pv_continuation: [Move16; 3]`).
4. **Dual Storage Modes (Configurable):**
   * **Mode 1 — RocksDB Eval Store (Default for Random API Queries):** Key = `PositionKey96` (12 bytes), Value = `EvalRecord` (zstd-compressed SSTables, 7-bit/key Ribbon filter). Estimated disk footprint: ~14–18 GiB; pinned Ribbon filter RAM: ~366 MiB; NVMe lookup latency: <0.5 ms.
   * **Mode 2 — Material-Sharded SSTables (Optional Sequential Accelerator):** Partitioned by `material_sig_19` with LRU-100 shard cache (~93.4% hit rate during sequential game stepping).

### 4.2 Live Stockfish 19 UCI Worker Pool
* Manages `W` persistent Stockfish 19 OS processes (configurable `Threads` per worker, shared or per-worker `Hash` MB, `UCI_ShowWDL = true`).
* **Request Deduplication & In-Memory TT:** Wraps the worker pool with a bounded LRU cache (`PositionKey96 + depth + multipv -> EvalRecord`) shared across all beam nodes and concurrent requests so transpositions never trigger duplicate engine searches.
* **Two-Tier Escalation Policy:**
  * **Tier 0 (Cache Hit):** Query Lichess Eval Cache. Accept directly during beam expansion if `depth >= min_cache_depth` (default `18`) and required PV spread is present.
  * **Tier 1 (Fast Filter):** On cache miss, run shallow Stockfish 19 (`depth = 10` or `nodes = 50,000`, `MultiPV = 3`) or optional Maia ONNX single-pass policy (~1–2 ms).
  * **Tier 2 (Deep Oracle Verification):** Run Stockfish 19 (`depth = 22..26`, `MultiPV = 5`, `UCI_ShowWDL = true`) strictly on: (a) tactically sharp/ambiguous beam nodes passing Tier 1, and (b) every ply of the final Top-K candidate PGNs in Stage 4.

### 4.3 WDL and Expected-Score Conversion Module
Exposes `eval_to_expected_score(cp_or_mate, wdl_opt, material_count, curve_mode) -> ExpectedScore`:
* `EngineWDL`: Uses native Stockfish 19 `info ... wdl W D L` output when live, or material-parameterized Stockfish logistic approximation for cached centipawns.
* `HumanLichess`: Applies the empirical logistic conversion formula:
  E = 0.5 + 0.5 * (2 / (1 + exp(-0.00368208 * cp)) - 1)
* Guardrail: Clamps insufficient-mating-material draws strictly to `E = 0.50` (`W=0, D=1, L=0`) to override statistical WDL artifacts.

## 5. Component 4: Historical Position & Bridge Search Engine (`position-index`)

### 5.1 Stage-0 Exact Historical Bridge Algorithm
Given canonical `(pos_start, pos_end)` and compiled Roaring metadata filter `F`:
1. Query `pos_start` and `pos_end` in Warm/Cold RocksDB.
2. **Case A (Both positions exist in index):**
   * Intersect posting lists `G_both = Postings(pos_start) ∩ Postings(pos_end) ∩ F` in ascending Impact-Ordered GameID order.
   * Take up to `M` (default `50`) highest-quality games in `G_both`.
   * Replay each candidate in parallel via `moves2` (`~2.5 us/game`): confirm exact canonical match for both positions AND verify `ply_start < ply_end` (and `ply_end - ply_start <= max_plies` if constrained).
   * Group verified exact move slices `(moves[ply_start..ply_end])`, count historical frequency per unique move sequence, and emit them immediately as **Gold-Standard Historical Candidates**.
3. **Case B (Only `pos_start` exists, or no shared game exists):**
   * Extract empirical continuation frequencies from `pos_start` (and subsequent reached historical positions) to serve as `NLL_historical` transition priors during Stage-2 search.
   * If `pos_end` has zero exact matches and fallback is requested, run the progressive relaxation ladder (`BOARD_ONLY` -> vertical color-reversal -> pawn-skeleton index) to supply context metadata.

## 6. Component 5: Path-Dependent Inference Solver (`path-solver`)

### 6.1 Stage 1: Retrograde Invariant Gate (`invariants.rs`)
Before expanding any search node, execute exact monotonic checks on `(pos_curr, pos_end)`:
1. **Legality Sanity:** Verify both FENs have exactly one king per side, opponent is not already in check on non-moving turn, no pawns on ranks 1 or 8, and total piece counts do not exceed promotion capacity.
2. **Material & Promotion Accounting:** For each color `c`:
   * `missing_pawns(c) = pawns(curr, c) - pawns(end, c)` (must be `>= 0`; pawns cannot be created).
   * `excess_pieces(c) = sum_{type in Q,R,B,N} max(0, count(end, c, type) - count(curr, c, type))`.
   * **Hard Invariant:** `excess_pieces(c) <= missing_pawns(c)` (every extra piece requires a promoted pawn).
   * **Total Capture Budget:** `captures_available(opp) >= min_pawn_captures_needed(c)`.
3. **Bipartite Pawn-Capture Matching:** Construct a bipartite graph matching each remaining pawn in `pos_end` to an eligible ancestor pawn in `pos_curr` (where an ancestor on `(file_a, rank_a)` can reach `(file_b, rank_b)` only if `delta_rank >= |file_b - file_a|` in the pawn's forward direction). Solve minimum-cost bipartite matching (Hungarian / min-cost max-flow on <=8 pawns per side, executing in <2 microseconds):
   * If no valid matching exists -> **prune immediately** (`IMPOSSIBLE_INVARIANT_VIOLATION`).
   * The matching yields `min_captures_required(c)` and `min_pawn_pushes_required(c)`.
4. **Castling & Irreversibility Invariants:** If `pos_end` retains a castling right absent in `pos_curr` -> **prune immediately**.
5. **Admissible Remaining-Ply Lower Bound (`h_struct`):**
   `h_struct = max(min_white_plies * 2 - adj, min_black_plies * 2 - adj)`
   where `min_color_plies` sums mandatory pawn pushes, mandatory promotion marches, mandatory king/rook displacement moves to match piece positions, and mandatory moves to forfeit castling rights absent in `pos_end`. Prune any branch where `h_struct > remaining_ply_budget`.

### 6.2 Stage 2: Invariant-Pruned Heuristic Beam / Weighted A* Solver
* **Search State:** `BeamNode { pos: CanonicalPosition, key: PositionKey96, ply: u16, g_nll: f32, h_struct: u16, h_eval: f32, parent_edge: EdgePtr }`.
* **Transposition-Preserving Table:** Map `PositionKey96 -> SmallVec<BeamNode, K_PREFIX>` (default `K_PREFIX = 8`). Retaining the top `K_PREFIX` distinct prefixes per intermediate Zobrist key preserves move-order transpositions for downstream nuance analysis.
* **Edge Scoring (`g`-cost increment):**
  For each surviving legal move `a` from state `s`:
  1. Compute oracle expected-score loss `delta_E(s, a) = max(0, E_best(s) - E(s, a))` from `eval-oracle`.
  2. Compute AQRE / Regan–Haworth negative log-likelihood `NLL_oracle(s, a)`.
  3. Blend with `NLL_historical(s, a)` (from Lumbra's Gigabase Warm continuation stats when available) and optional `NLL_maia(s, a)` (when human behavioral mode is enabled):
     `edge_cost = w_oracle * NLL_oracle + w_hist * NLL_historical + w_behav * NLL_maia`
* **Evaluation-Gap Heuristic (`h_eval`):**
  `h_eval = alpha_eval * max(0, |E(s) - E(pos_end)| - expected_noise_margin)`
  Penalizes branches drifting away from the target evaluation regime when few plies remain.
* **Priority & Beam Width:** Rank frontier by `f = g_nll + w_h * (h_struct_cost + h_eval)`. Default beam width `B = 256..1024` (configurable by latency budget).
* **Bidirectional Intersection:** When `pos_end` has narrow retrograde un-move branching (low missing material and low capture/promotion ambiguity), run a bounded retrograde frontier of depth `d_back = 2..4` plies backward from `pos_end`, storing retrograde keys in a hash set; any forward beam node intersecting this set completes a full path immediately.

### 6.3 Stage 3: Memetic Quality-Diversity Layer (`qd_solver.rs`, Optional Wide-Gap Mode)
Triggered when `enable_qd_diversity = true` or when Stage 2 stalls on gaps >16 plies:
1. **Population Seeding:** Generate `P = 100` valid legal prefix rollouts via softmax-sampled Stage-2 heuristics filtered by Stage-1 invariants.
2. **Transposition-Point Crossover:** Index all intermediate `PositionKey96` values across the population. Select parent pairs sharing any intermediate key `k` and splice `P1[..k] + P2[k..]`, preserving 100% move legality.
3. **Memetic Repair Mutation:** Select a sub-interval `[t1, t2]` or suffix `[t1..end]` and run a narrow local Stage-2 beam (`B_local = 32`, max 6 plies) to bridge legally to `pos_end` or reconnect the interval.
4. **MAP-Elites / NSGA-II Archive:** Evaluate `(f1: structural_error, f2: oracle_stability_cost, f3: behavioral_nll)`. Retain only `f1 = 0` valid solutions in the final Pareto/MAP-Elites grid partitioned by `(opening_plan_hash, intrinsic_ACPL_bin, ply_length)`.

### 6.4 Stage 4: High-Depth Verification
Collect up to `Top-K` distinct valid move sequences (combining Stage 0 historical bridges, Stage 2 beam winners, and Stage 3 elites). Run live Stockfish 19 (`depth >= 22`, `UCI_ShowWDL = true`, `MultiPV = 3`, plus Syzygy probing if `<= 7` pieces) along every ply of the Top-K candidates to replace any shallow or heterogeneous cache scores with uniform, authoritative evaluations.

## 7. Component 6: Meta-Analysis & Certainty Engine (`meta-analyzer`)

### 7.1 Transposition Diamond & Move-Order Nuance Detector
Construct a directed acyclic graph (DAG) from the union of all verified Top-K valid trajectories and retained `K_PREFIX` beam prefixes:
* Identify every **diamond subgraph**: two distinct move paths `U` and `V` of length 2 to 6 plies sharing identical start key `k_a` and end key `k_b` (`k_a != k_b`).
* For each diamond, compute `max_delta_E_diff = |sum_delta_E(U) - sum_delta_E(V)|` and historical frequency ratio in Lumbra's Gigabase.
* Emit a structured `MoveOrderNuance` annotation whenever `max_delta_E_diff <= nuance_threshold` (default `0.03` expected score): specifies ply range, primary subsequence, interchangeable alternative subsequence, evaluation stability delta, and historical precedent count.

### 7.2 Composite Certainty Score Formula
Compute four normalized sub-metrics in `[0.0, 1.0]`:
1. **`posterior_dominance` (`C_dom`):** `P(tau_1) / sum_{k=1..K} P(tau_k)`, where `P(tau_k) = exp(-total_cost_k) / Z`.
2. **`structural_uniqueness` (`C_uniq`):** `1.0 / (1.0 + 0.35 * num_equivalent_diamonds + 0.15 * (num_within_margin_paths - 1))`.
3. **`evaluation_stability` (`C_stab`):** `exp(-lambda_stab * unexplained_delta_E_excess)`, where `unexplained_delta_E_excess = max(0, sum(delta_E) - |E(end) - E(start)|)`. This ensures a path is not unfairly penalized when `FEN_start` and `FEN_end` inherently differ in evaluation, while heavily penalizing unnecessary back-and-forth blunders.
4. **`historical_support` (`C_ground`):** Fraction of plies observed in Lumbra's Gigabase OTB (`1.0` if full path is a verified exact historical bridge; weighted by log-frequency of matching games).

**Composite Score:**
`certainty_score = 0.35 * C_dom + 0.25 * C_uniq + 0.25 * C_stab + 0.15 * C_ground`

The score maps directly to confidence tiers: `HIGH` (`>= 0.80`), `MEDIUM` (`0.55–0.79`), `LOW` (`0.30–0.54`), and `AMBIGUOUS` (`< 0.30`).

### 7.3 Assumption & Provenance Logger
Automatically attaches an explicit `assumptions` array documenting:
* Any FEN canonicalization fixes applied (e.g., `"Dropped illegal pinned en passant square e6 from FEN_starting"`).
* Active skill model (`beta` or Regan–Haworth `s, c`, WDL curve type, Maia prior enabled/disabled).
* Ply-length derivation (explicit `max_plies`, FEN counter difference, or iterative deepening).
* Any forced suboptimal move (`delta_E > 0.10`) mathematically required by Stage-1 invariants to reach `FEN_ending`.

## 8. Component 7: API Gateway, Testing, and Phase 2 Extensibility

### 8.1 Endpoints (`api-server`)
* `POST /v1/infer-path`: Executes Stage 0–4 FEN-to-PGN inference and returns PGN + `meta_analysis`.
* `POST /v1/search-fen`: Direct historical game search over Lumbra's Gigabase OTB with Roaring filters (`Elo`, `Pre1970_Master`, `OTB`, `Result`, `Decade`) and progressive structural fallback.
* `POST /v1/eval-position`: Fast lookup against the 418.7M Lichess Evaluation Cache with optional live Stockfish 19 fallback.
* `GET /v1/health`: Reports RocksDB status, pinned RAM usage, Stockfish 19 worker pool availability, and dataset versions.

### 8.2 Verification and Holdout Benchmark Protocol
Because no published peer-reviewed benchmark exists for adversarial FEN-to-PGN reconstruction, validate the backend with an automated holdout harness:
1. **Stratified Holdout Split:** Withhold 10,000 OTB games (stratified across openings, middlegames, endgames, pre-1970 classics, and modern 2600+ games) from Lumbra's Gigabase before indexing.
2. **Gap-Length Sweep:** Extract `(FEN_t, FEN_{t+k})` pairs at `k = 4, 8, 12, 16, 20` plies.
3. **Evaluation Metrics:**
   * **Exact Sequence Match Rate** (Top-1 and Top-5).
   * **Transposition-Adjusted Match Rate** (validating whether predicted move-order nuances correctly cover the ground-truth move order).
   * **Certainty Calibration Error (ECE):** Confirm that `HIGH` certainty outputs correlate monotonically with higher ground-truth recovery accuracy.
   * **Latency & Cache Efficiency:** Measure p50/p95/p99 latency, Lichess Eval Cache hit rate, and live Stockfish 19 invocation counts per query.

### 8.3 Phase 2 Extensibility Hooks (General Chess Understanding)
The indexed storage and oracle layers directly support future analytical endpoints without schema rewrites:
* **Pawn-Structure Evolution Graphs:** Query the `pawn_skeleton_64` index to trace how historical grandmasters transition between pawn structures.
* **Critical-Moment Fragility Analysis:** Compute local move-spread entropy and `delta_E` cliffs using the Lichess Eval Cache + Stockfish 19 MultiPV pool.
* **Repertoire & Novelty Detection:** Leverage O(1) `first_played_game_id` headers and Impact-Ordered postings to track historical opening novelties and model-game lineages.
```

