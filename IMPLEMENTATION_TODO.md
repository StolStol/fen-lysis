# Chess Backend System — Stepwise Implementation Todo List

This document translates the full architecture, research specifications, and engineering blueprint into an actionable, dependency-ordered implementation checklist covering every functionality defined across the six reference documents:

1. [1. Central Core Document](instructions/Chess%20Backend%20System%20-%201.%20Central%20Core%20Document.md)
2. [2. Compiled Research](instructions/Chess%20Backend%20System%20-%202.%20Compiled%20Research.md)
3. [3. Implementation Plan](instructions/Chess%20Backend%20System%20-%203.%20Implementation%20Plan.md)
4. [4. System Documentation](instructions/Chess%20Backend%20System%20-%204.%20System%20Documentation.md)
5. [Chess FEN Search System Architecture](instructions/Chess%20FEN%20Search%20System%20Architecture.md)
6. [Chess Path Inference Algorithms](instructions/Chess%20Path%20Inference%20Algorithms.md)

---

## Phase 0: Project Initialization, Parameter Confirmation & Workspace Scaffold

- [ ] **0.1 Confirm & Parameterize Unspecified Operational Parameters** (Central Core §7.2)
  - [ ] Document target host hardware (CPU cores, RAM, NVMe vs. HDD) to select default storage profile (`Profile B1` Web API vs. `Profile B2` Local Workbench) and Stockfish worker pool sizing.
  - [ ] Confirm concurrency & deployment model (single workstation vs. multi-user HTTP/gRPC API; keep Tier-2 billion-game abstractions decoupled).
  - [ ] Confirm primary implementation stack (Rust core workspace with optional Python/HTTP facade).
  - [ ] Confirm default player strength profile (`master_otb` vs. club/engine), default WDL curve (`EngineWDL` vs. `HumanLichess`), and whether optional Maia ONNX behavioral inference is enabled by default.
- [ ] **0.2 Initialize Modular Rust Workspace (`chess-backend/`)**
  - [ ] Create workspace `Cargo.toml` with crates:
    - `crates/chess-core`
    - `crates/ingest-gigabase`
    - `crates/ingest-lichess-eval`
    - `crates/position-index`
    - `crates/eval-oracle`
    - `crates/path-solver`
    - `crates/meta-analyzer`
    - `crates/api-server`
  - [ ] Create `config/` directory with baseline templates: `workbench_b2.toml`, `web_api_b1.toml`, and `skill_priors.toml`.
  - [ ] Create `benchmarks/` crate/directory for holdout reconstruction, latency, throughput, and collision tests.
  - [ ] Configure shared workspace dependencies (`shakmaty` or custom bitboards, `rocksdb` with Ribbon filters & zstd, `roaring`, `rayon`, `tokio`, `axum`, `serde`, `simd-json`, optional `ort` for ONNX).
- [ ] **0.3 Provision External Data Assets & Engines**
  - [ ] Acquire and checksum **Lumbra's Gigabase OTB** (`.si4`/`.sg4`/`.sn4`, ~11M–13M OTB games).
  - [ ] Acquire and checksum **Lichess Evaluations Dataset** (`lichess_db_eval.jsonl.zst`, 418,731,891 evaluated positions).
  - [ ] Install and verify **Stockfish 19** binary (SFNNv16 NNUE, confirm `UCI_ShowWDL` and `MultiPV` support).
  - [ ] Configure optional paths for **Syzygy endgame tablebases** (`<= 7` pieces) and optional **Maia / Maia-2 / Maia-3** ONNX weights.

---

## Milestone 1: Chess Core, Canonicalizer & Binary Move Codec (`crates/chess-core`)

- [ ] **1.1 Core Position Representation (`CanonicalPosition`)**
  - [ ] Implement `CanonicalPosition` with 12 piece bitboards (`[u64; 12]`: WP..WK, BP..BK), `side_to_move: bool`, `castling_files: u16` (`bit = color * 8 + rook_file`; standard chess `a/h` = bits `0, 7, 8, 15`), and `legal_ep_file: Option<u8>`.
  - [ ] Implement fast bitboard legal move generator (Standard chess + Chess960 castling encoded king-onto-rook).
  - [ ] Implement retrograde un-move generator for narrow backward expansion (handling un-captures, un-promotions, and reversible castling/EP restoration).
- [ ] **1.2 FIDE Article 9.2 FEN/EPD Parser & Canonicalizer**
  - [ ] Implement `canonicalize_fen(raw_fen: &str) -> Result<(CanonicalPosition, NormalizationLog), FenError>` accepting 6-field FEN, 4-field EPD, X-FEN, and Shredder-FEN.
  - [ ] Always discard path-dependent fields 5 (halfmove clock) and 6 (fullmove number) for canonical identity while optionally returning parsed counters separately for ply-budget inference.
  - [ ] Sanitize stale/impossible castling flags against actual king and rook squares before hashing.
  - [ ] Enforce **FIDE Article 9.2 strict en passant legality**: retain `legal_ep_file` *only* if at least one en passant capture is strictly legal (does not expose own king to check via rank, file, or diagonal pin).
  - [ ] Implement automatic Chess960 detection strictly from starting FEN geometry (never relying solely on `[Variant "Standard"]`).
  - [ ] Record every sanitization/normalization adjustment in `NormalizationLog` for `meta_analysis.assumptions`.
  - [ ] Support `StrictnessMode`: `FIDE_EXACT` (default) and `BOARD_ONLY` (pieces + side-to-move only).
- [ ] **1.3 Dual-Width Incremental Zobrist Hashing & Secondary Keys**
  - [ ] Implement `PositionKey96 { polyglot_64: u64, aux_32: u32 }`:
    - Standard 781 Polyglot random keys (768 piece-square + 4 standard / 16 Chess960 castling + 8 EP file + 1 side-to-move) for `polyglot_64`.
    - Disjoint `splitmix64`-seeded auxiliary 32-bit Zobrist table for `aux_32`.
    - Extract 48-bit Cold Prefix as `polyglot_64 >> 16`.
  - [ ] Implement incremental O(1) Zobrist XOR updates during move application (2–6 XOR instructions per ply).
  - [ ] Implement `SecondaryKeys`:
    - `board_only_64: u64` (pieces + side-to-move, ignoring castling and EP).
    - `material_sig_19: u32` (3 bits each for W/B Queens, Rooks, Minors `[B+N]`, + 1 bit side-to-move).
    - `pawn_skeleton_64: u64` (16-pawn bitboard hash) + `pawn_skeleton_center_64: u64` (excluding `a`/`h` flank pawns).
  - [ ] Implement Scid-style game-level signature extractors: `HomePawnData` (8 bytes) and `FinalMatSig` (24 bits).
- [ ] **1.4 Symmetry Utilities**
  - [ ] Implement zero-allocation `flip_color_vertical(pos: &CanonicalPosition) -> CanonicalPosition` (rank `1 <-> 8`, color swap, piece case swap, castling case swap, EP rank `3 <-> 6`).
  - [ ] Implement optional horizontal file-mirroring helper strictly guarded to return an error/no-op whenever any castling rights exist (endgame/motif use only).
- [ ] **1.5 Compact Binary Move Codec (`Move16` / `moves2`) & Branchless Replay**
  - [ ] Implement `Move16` (`u16`): bits `0..5` = `from_sq`, bits `6..11` = `to_sq`, bits `12..14` = promotion piece (`0=none, 1=N, 2=B, 3=R, 4=Q`), bit `15` = castling/special flag (king-onto-rook for Chess960).
  - [ ] Define a storage-agnostic `MoveCodec` trait so `moves2` (2 B/ply) is the Tier-1 default and heuristic move-ordered Huffman/ANS `PackedMoves` (~0.5 B/ply) can be plugged in for Tier-2 billion-game corpora.
  - [ ] Implement `replay_and_verify(start_pos, moves2_slice, target_pos) -> Vec<u16>` using branchless bitboard updates, returning every matching ply index (handling within-game repetitions).
  - [ ] Implement bidirectional SAN/UCI/PGN formatting helpers (emitting `[SetUp "1"]` and `[FEN "..."]` headers automatically whenever `start_pos` is not the standard initial array).
- [ ] **1.6 Milestone 1 Verification & Exit Criteria**
  - [ ] Pass 100% of unit tests covering FIDE Article 9.2 pinned en passant (rank, file, diagonal pins), stale castling flags, X-FEN/Shredder-FEN/Chess960 castling, vertical color-reversal invariance, horizontal mirroring castling guard, and `moves2` round-trip encoding.
  - [ ] Run microbenchmark verifying `>= 30M plies/s` single-core incremental Zobrist replay (`~30 ns/ply`, `~2.5 µs` per 84-ply game).

---

## Milestone 2: Lumbra's Gigabase OTB Ingestion & Historical Storage (`crates/ingest-gigabase`)

- [ ] **2.1 Dual-Path Corpus Extraction**
  - [ ] Implement **Native `.si4` Binary Reader (Preferred)** following the `si4spec` format to stream `.si4` index records, `.sn4` interned namebase strings, and `.sg4` move streams directly without text expansion.
  - [ ] Implement **Fallback Streaming `.pgn.zst` Importer** (supporting Scid CLI export via `scid`/`pgnscid`) using zero-allocation streaming parsing with reused line buffers and fast byte-level SAN lexing (target `>= 40k games/s` single-core, `~10 MB` constant RAM).
- [ ] **2.2 Three-Stage Curation Gate**
  - [ ] **Stage 1 — Legality & Quarantine:** Replay every move through `chess-core`; infer Chess960 from starting FEN geometry; quarantine games with illegal moves, corrupted headers, color swaps, aborted miniatures (`< 5` moves), or non-standard `[SetUp "1"]` puzzle fragments to a structured quarantine log.
  - [ ] **Stage 2 — Dual-Hash Deduplication, Subsumption & Header Interning:**
    - Compute `(final_pos_hash_96, cumulative_move_hash_64)` to drop exact duplicates.
    - Execute subsumption pass replacing prefix-truncated game fragments with complete records sharing players and date.
    - Reconcile variant player name spellings (fuzzy matching / FIDE ID normalization) and intern `White`, `Black`, `Event`, `Site`, `Round` into append-only `namebase.dict`.
  - [ ] **Stage 3 — Pre-1970 Rating Gap & Static Historical Quality Scoring `Q(g)` (`0..=1000`):**
    - Embed curated CSV assets: historical pre-1971 master lexicon, landmark tournament whitelist (World Championships, Candidates, Olympiads, major classical tournaments), and retroactive rating estimates (Chessmetrics).
    - Compute `Q(g) = 0.45 * S_strength + 0.25 * S_format + 0.15 * S_completeness + 0.15 * S_annotation`:
      - `S_strength`: mean/minimum FIDE Elo when present; fallback to pre-1971 lexicon/whitelist/Chessmetrics when Elo missing or zero.
      - `S_format`: OTB Classical (`1.0`) > OTB Rapid (`0.8`) > Correspondence (`0.7`) > Online Classical/Rapid > Blitz (`0.4`); heavily penalize/exclude bullet (`<= 2 min`), engine matches, and `[SetUp "1"]` fragments.
      - `S_completeness`: penalize premature draws (`< 15` plies) and time-scramble flag-fests (`[%clk] < 15s` when clock tags exist).
      - `S_annotation`: bonus for human commentary or analytical variations.
- [ ] **2.3 Stratified Holdout Split & Impact-Ordered GameID Assignment**
  - [ ] Implement optional `--holdout-count 10000` flag to deterministically withhold and export a stratified holdout set (openings, middlegames, endgames, pre-1970 classics, modern 2600+ games) prior to index build for Milestone 6 benchmarking.
  - [ ] Sort all surviving indexed games by descending `Q(g)` (tie-break: descending date/prestige) and assign dense sequential `u32` GameIDs `0 .. N-1`.
- [ ] **2.4 Flat Binary Store & Metadata Bitmap Generation**
  - [ ] Write `games.moves2` (concatenated `Move16` arrays, `~1.56–1.75 GiB` for 10M–11M games).
  - [ ] Write `games.meta56` (fixed 56-byte record per GameID: `moves2` byte offset, ply count, White/Black/Event interned IDs, Elo/prestige tier, date, result, `Q(g)`, 8-byte `HomePawnData`, 24-bit `FinalMatSig`).
  - [ ] Write `namebase.dict` (interned string lookup tables).
  - [ ] Build and serialize `filters.roaring` (`~15–25 MiB` compressed): in-RAM Roaring bitmaps for rating tiers (`2200+`, `2400+`, `2500+`, `2600+`, `2700+`, `Pre1970_Master`), provenance/format (`OTB`, `Classical`, `Rapid`, `Human`, `Annotated`, `StandardStart`), results (`1-0`, `0-1`, `1/2-1/2`), and decade/era buckets.
- [ ] **2.5 Frequency-Tiered RocksDB Index & Secondary Structural Indexes**
  - [ ] Implement offline external-sort / SSTable bulk builder (producing immutable RocksDB SSTables mounted read-only via atomic blue/green directory swap; configure 7-bit/key **Ribbon filters**, zstd block compression, pinned index/filter metadata, and `O_DIRECT` disabled so OS page cache holds compressed SST blocks).
  - [ ] Build **`warm_positions` Column Family (`freq >= 2`)**:
    - Key: 96-bit `PositionKey96`.
    - Value: continuation stats (next move counts, W/D/L counts, avg rating) + inline Top-8 notable GameIDs (e.g., 4 highest-rated + 4 most recent) + 4-byte `first_played_game_id` (earliest chronological precedent) + adaptive compressed posting list:
      - `2 <= f <= 128`: inline delta-encoded VByte.
      - `128 < f < 50,000`: SIMD-BP128* or SIMDPforDelta*.
      - `f >= 50,000`: Roaring Bitmap.
  - [ ] Build **`cold_positions` Column Family (`freq = 1`, enabled in Profile B1)**:
    - Key: truncated 48-bit prefix (`polyglot_64 >> 16`).
    - Value: packed 4-byte candidate GameID list (appending multiple GameIDs on rare 48-bit prefix collisions).
  - [ ] Build **`pawn_index` Column Family**: 64-bit `pawn_skeleton_64` (plus center-6-file variant) -> top-K representative GameIDs.
  - [ ] Build **`board_only_index` (or secondary mapping)** supporting `BOARD_ONLY` fallback queries when castling/EP are relaxed.
  - [ ] Add incremental update design hook (generation-prefixed keys + RocksDB associative merge operators + rollover script) for future weekly/monthly OTB refreshes.
- [ ] **2.6 Milestone 2 Verification & Exit Criteria**
  - [ ] Ingest full Lumbra's Gigabase OTB (`~11M+` games) cleanly under both Profile B1 and Profile B2 configs; audit quarantine counts and pre-1970 master game retention (verify Morphy, Capablanca, Alekhine, Tal, pre-1970 Fischer games score highly and survive filters).
  - [ ] Verify zero false positives after mandatory replay verification across 10,000 random warm and cold queries.
  - [ ] Verify storage and memory budgets (`Profile B1`: `~7.5 GiB` disk / `~80 MiB` pinned RAM / `< 2 ms` warm NVMe lookup; `Profile B2`: `~3.5 GiB` disk / `~650 MiB` hot RAM / `~100 ms` 16-core cold pruned scan).

---

## Milestone 3: Lichess Evaluations Cache & Live Stockfish 19 Oracle (`crates/ingest-lichess-eval` & `crates/eval-oracle`)

- [ ] **3.1 Lichess Evaluations Streaming Indexer (`ingest-lichess-eval`)**
  - [ ] Build multi-threaded `.jsonl.zst` streaming reader + parallel JSON parser (`simd-json`/`serde_json`) for all 418,731,891 records in `lichess_db_eval.jsonl.zst`.
  - [ ] Canonicalize each line's 4-field `fen` through `chess-core` (strict FIDE Article 9.2 EP alignment with `position-index`) and compute `PositionKey96` and `material_sig_19`.
  - [ ] Select the highest-depth (and widest MultiPV) evaluation per position and pack into compact binary `EvalRecord` (`~24–48 bytes`): `depth: u8`, `knodes: u32`, `pv_count: u8`, plus up to 5 `PvEntry` (`first_move: Move16`, `score_type: Cp | Mate`, `score_val: i16`, `pv_continuation: [Move16; 3]`).
  - [ ] Implement **Mode 1 — RocksDB Eval Store (Default)**: `PositionKey96` -> `EvalRecord` in zstd-compressed SSTables with pinned 7-bit/key Ribbon filters (`~14–18 GiB` disk, `~366 MiB` pinned RAM, `< 0.5 ms` NVMe lookup).
  - [ ] Implement **Mode 2 — Material-Sharded SSTables (Optional Sequential Accelerator)**: partition sorted SSTables by `material_sig_19` backed by an LRU-100 shard cache for high-locality sequential stepping.
- [ ] **3.2 Live Stockfish 19 Async UCI Worker Pool (`eval-oracle`)**
  - [ ] Implement managed pool of `W` persistent Stockfish 19 OS child processes configured with `Threads`, `Hash`, `UCI_ShowWDL = true`, `MultiPV`, and optional `SyzygyPath` (auto-probed when `<= 7` pieces).
  - [ ] Add crash detection, timeout cancellation, automatic worker respawn, and per-request node/time/call budgets.
  - [ ] Wrap the pool with a shared bounded in-memory LRU Transposition Cache keyed by `(PositionKey96, depth, multipv)` so concurrent requests and beam transpositions never duplicate engine work.
  - [ ] Implement the **Two-Tier Escalation Policy**:
    - **Tier 0 (Cache Hit):** Query Lichess Eval Cache; accept directly during search if `depth >= min_cache_depth` (default `18`) and required PV spread exists.
    - **Tier 1 (Fast Filter):** On cache miss, invoke shallow Stockfish 19 (`depth = 10` or `nodes = 50,000`, `MultiPV = 3`) and/or optional Maia ONNX single-pass policy (`~1–2 ms`, zero tree search).
    - **Tier 2 (Deep Oracle Verification):** Invoke Stockfish 19 (`depth = 22..26`, `MultiPV = 3..5`, `UCI_ShowWDL = true`) strictly on tactically sharp/ambiguous Tier-1 survivors and every ply of the final Top-K candidate PGNs.
- [ ] **3.3 WDL & Expected-Score Conversion Module**
  - [ ] Implement `eval_to_expected_score(cp_or_mate, wdl_opt, material_count, curve_mode) -> ExpectedScore`:
    - `EngineWDL`: consume native Stockfish 19 `info ... wdl W D L` when live; apply material-parameterized Stockfish logistic model `W(v, m)`, `L(v, m)`, `D(v, m)`, `E = W + 0.5 * D` for cached centipawns.
    - `HumanLichess`: compute `E = 0.5 + 0.5 * (2 / (1 + exp(-0.00368208 * cp)) - 1)`.
    - Handle `Mate(n)` scores cleanly without overflow.
  - [ ] Implement **Insufficient-Mating-Material Guardrail**: override statistical WDL artifacts and clamp theoretical insufficient-material draws strictly to `E = 0.50` (`W=0, D=1, L=0`).
- [ ] **3.4 Probabilistic Transition & Behavioral Scoring Models**
  - [ ] Implement **AQRE / MaxEnt IRL** Boltzmann softmax scorer: `P(a | s) ∝ exp(-beta * L(s, a))` and corresponding `NLL_oracle(s, a)` over expected-score losses `delta_E = max(0, E_best(s) - E(s, a))`.
  - [ ] Implement **Regan–Haworth Intrinsic Rating Shares** model: `p_i ∝ 1 / (1 + (delta_i / s)^c)` with high-evaluation proportional scaling correction, supporting both forward move-probability scoring and inverse `(s, c)` / intrinsic rating estimation from a reconstructed game.
  - [ ] Implement **Optional Maia / Maia-2 / Maia-3 ONNX Plug-in** (`ort` runtime): zero-IPC single-pass policy inference (no tree search) supporting 12-ply move-history context; configurable weight `w_behav` (`0.0` for super-GM/engine profiles).
  - [ ] Implement unified blended edge cost: `cost(s, a) = w_oracle * NLL_oracle + w_hist * NLL_historical + w_behav * NLL_behavioral`.
- [ ] **3.5 Milestone 3 Verification & Exit Criteria**
  - [ ] Verify sub-millisecond p95 lookup latency on the 418.7M-position Lichess Eval Cache.
  - [ ] Verify exact numerical agreement against Compiled Research §3.1–3.2 reference tables:
    - Lichess Human Expected Score: `0 cp -> 50.00%`, `+50 -> 54.59%`, `+100 -> 59.10%`, `+167 -> 64.91%`, `+300 -> 75.11%`.
    - AQRE on `[+30, +5, -50, -170]` cp: `beta=0.02 -> [54.74%, 33.20%, 11.05%, 1.00%]`, `beta=0.10 -> [92.39%, 7.58%, 0.03%, 0.00%]`.
    - Regan–Haworth on `[0.00, 0.25, 0.80, 2.00]` pawns (`s=0.15, c=1.5`): `[64.15%, 26.76%, 7.13%, 1.97%]`.
  - [ ] Verify Stockfish 19 MultiPV throttling, deduplication cache hit behavior, and deterministic budget enforcement under concurrent load.

---

## Milestone 4: Historical Bridge Search & Path-Inference Engine (`crates/position-index` & `crates/path-solver`)

- [ ] **4.1 Historical Position Search Engine (`position-index`)**
  - [ ] Implement 6-step online FEN lookup pipeline:
    1. Canonicalize & hash (`PositionKey96`, 48-bit cold prefix, secondary keys).
    2. Compile requested metadata predicates into a lazy in-RAM Roaring bitmap intersection.
    3. Probe `warm_positions` (Ribbon filter check -> inline Top-K fast path when unfiltered -> impact-ordered adaptive VByte / SIMD-BP128* / Roaring streaming with O(K) early termination).
    4. On warm miss: probe `cold_positions` (Profile B1) OR execute Rayon parallel `HomePawnData` + `FinalMatSig` signature-pruned `moves2` scan (Profile B2).
    5. Run parallel async fetch (`io_uring` / worker pool) + mandatory branchless `moves2` replay verification to eliminate false positives, locate all matching plies, and extract played continuations.
    6. Execute **3-Step Progressive Structural Fallback Ladder** when zero exact hits exist and fallback is enabled: (1) `BOARD_ONLY` -> (2) `flip_color_vertical` -> (3) `pawn_skeleton_64` / `HomePawnData`+`FinalMatSig`, tagging returned games transparently as structural matches.
  - [ ] Support optional `include_reversed_colors` flag issuing a zero-extra-storage vertical color-reversed query.
- [ ] **4.2 Stage 0 — Exact Historical Bridge Lookup**
  - [ ] Query `pos_start` and `pos_end` in Warm/Cold RocksDB and intersect `G_both = Postings(pos_start) ∩ Postings(pos_end) ∩ F` in ascending Impact-Ordered GameID order.
  - [ ] Replay top `M` (default `50`) intersecting games in parallel via `moves2`: verify exact canonical equality for both positions AND `ply_start < ply_end` (plus `ply_end - ply_start <= max_plies` when bounded).
  - [ ] Group verified exact move slices, count OTB frequency per unique sequence, and emit as Gold-Standard Historical Candidates (`SOLVED_HISTORICAL`).
  - [ ] When no exact bridge exists, extract empirical continuation frequencies from `pos_start` (and subsequent historical hits) as `NLL_historical` priors for Stage 2.
- [ ] **4.3 Stage 1 — Retrograde Invariant Gate (`path-solver/src/invariants.rs`)**
  - [ ] Implement legality sanity checks on `(pos_curr, pos_end)`: exactly 1 king per side, non-moving side not in check, no pawns on ranks 1 or 8, total piece counts within promotion bounds.
  - [ ] Implement monotonic material & promotion accounting per color:
    - `missing_pawns(c) = pawns(curr, c) - pawns(end, c) >= 0`.
    - `excess_pieces(c) = sum_{Q,R,B,N} max(0, count(end, c, t) - count(curr, c, t)) <= missing_pawns(c)`.
    - Promotion ceilings accounting for blocked pawns.
    - Total capture budget `captures_available(opp) >= min_pawn_captures_needed(c)`.
  - [ ] Implement **Constrained Bipartite Pawn-Capture Matching** (Hungarian or min-cost max-flow on `<= 8` pawns/side, target `< 2 µs`): enforce forward reachability `delta_rank >= |file_b - file_a|`; reject impossible transitions immediately (`IMPOSSIBLE_INVARIANT_VIOLATION` with structured explanation); output `min_captures_required(c)` and `min_pawn_pushes_required(c)`.
  - [ ] Enforce irreversible castling, pawn-rank overshoot, and required-material preservation invariants.
  - [ ] Compute admissible remaining-ply lower bound `h_struct = max(min_white_plies * 2 - adj, min_black_plies * 2 - adj)` summing mandatory pawn pushes, promotion marches, shortest-path piece displacements, and castling-forfeiture king/rook moves; prune any branch where `h_struct > remaining_ply_budget`.
- [ ] **4.4 Stage 2 — Invariant-Pruned Heuristic Beam / Weighted A* Solver**
  - [ ] Support both single-pair `(FEN_start, FEN_end)` and multi-waypoint sequences `[FEN_0, FEN_1, ..., FEN_m]` decomposed into consecutive segments.
  - [ ] Implement ply-budget derivation: explicit `max_plies`, inferred from fullmove difference when counters are valid, or iterative ply deepening when counters are absent/unreliable.
  - [ ] Implement `BeamNode` state and **Transposition-Preserving Table** (`PositionKey96 -> SmallVec<BeamNode, K_PREFIX>`, default `K_PREFIX = 8`) retaining top distinct prefixes per intermediate hash instead of overwriting transpositions.
  - [ ] Integrate Stage-1 invariant pruning on every child move and Stage-3/Oracle two-tier transition scoring (`g_nll`).
  - [ ] Implement game-theoretic evaluation-gap cost-to-go heuristic: `h_eval = alpha_eval * max(0, |E(s) - E(pos_end)| - expected_noise_margin)`.
  - [ ] Rank frontier by `f = g_nll + w_h * (h_struct_cost + h_eval)` with configurable beam width (`B = 256..1024`) and strict time/node/engine budgets returning `SEARCH_BUDGET_EXCEEDED` cleanly on exhaustion.
  - [ ] Implement **Bidirectional Intersection**: when retrograde un-move branching from `pos_end` is narrow (low missing material and capture/promotion ambiguity), expand a bounded backward retrograde frontier (`d_back = 2..4` plies) into a hash set and terminate/harvest full paths upon forward beam intersection.
- [ ] **4.5 Stage 4 — Multi-PGN Stitching & High-Depth Verification**
  - [ ] Collect Top-K distinct terminal trajectories within log-likelihood margin across Stage 0, Stage 2 (and Stage 3 when enabled), concatenating multi-waypoint segments if present.
  - [ ] Execute uniform high-depth live **Stockfish 19** verification (`depth >= 22`, `UCI_ShowWDL = true`, `MultiPV = 3`, plus Syzygy probing if `<= 7` pieces) along every ply of surviving Top-K trajectories, replacing heterogeneous/shallow cache scores.
- [ ] **4.6 Milestone 4 Verification & Exit Criteria**
  - [ ] Verify immediate rejection of impossible FEN pairs (e.g., backward pawns, excess promoted pieces, regained castling rights, insufficient capture budget, illegal check) with clear diagnostic explanations.
  - [ ] Verify Stage 0 recovers exact historical bridges in milliseconds on known OTB games.
  - [ ] Verify Stage 2 solves masked OTB holdout gaps (`4–16` plies) with 100% legal PGN output and measured Top-1/Top-5 recall.

---

## Milestone 5: Meta-Analysis, Certainty Metrics & Stage 3 Quality-Diversity Solver (`crates/meta-analyzer` & `crates/path-solver`)

- [ ] **5.1 Transposition Diamond & Move-Order Nuance Detector (`meta-analyzer`)**
  - [ ] Construct transposition DAG from the union of verified Top-K trajectories and retained `K_PREFIX` beam prefixes.
  - [ ] Detect every **diamond subgraph**: pairs of distinct move sequences `U`, `V` of length `2..=6` plies sharing identical start key `k_a` and end key `k_b` (`k_a != k_b`).
  - [ ] Compute `max_delta_E_diff = |sum_delta_E(U) - sum_delta_E(V)|` and historical frequency ratio in Lumbra's Gigabase for each diamond.
  - [ ] Emit structured `MoveOrderNuance` entries whenever `max_delta_E_diff <= nuance_threshold` (default `0.03`), reporting ply range, primary subsequence, alternative subsequence, `delta_E` variance, and OTB precedent counts.
- [ ] **5.2 Composite Certainty Metric Calculator**
  - [ ] Compute normalized sub-scores in `[0.0, 1.0]`:
    - `C_dom` (`posterior_dominance`): `P(tau_1) / sum_{k=1..K} P(tau_k)` where `P(tau_k) = exp(-total_cost_k) / Z`.
    - `C_uniq` (`structural_uniqueness`): `1.0 / (1.0 + 0.35 * num_equivalent_diamonds + 0.15 * (num_within_margin_paths - 1))`.
    - `C_stab` (`evaluation_stability`): `exp(-lambda_stab * max(0, sum(delta_E) - |E(end) - E(start)|))`.
    - `C_ground` (`historical_support`): fraction of plies supported by Lumbra's Gigabase OTB (`1.0` for verified exact historical bridge; log-frequency weighted) combined with deep-oracle verification coverage.
  - [ ] Compute composite `certainty_score = 0.35 * C_dom + 0.25 * C_uniq + 0.25 * C_stab + 0.15 * C_ground`.
  - [ ] Map to `certainty_tier`: `HIGH` (`>= 0.80`), `MEDIUM` (`0.55–0.79`), `LOW` (`0.30–0.54`), `AMBIGUOUS` (`< 0.30`).
- [ ] **5.3 Evaluation Profile, Provenance, Assumptions & PGN Packaging**
  - [ ] Populate `evaluation_profile`: starting/ending eval, per-ply Stockfish `cp` & WDL expected score `E`, cumulative `delta_E`, max single-ply drop, ACPL by color, and inferred intrinsic performance rating (Regan–Haworth).
  - [ ] Populate `provenance`: exact OTB bridge game count, Lichess Eval Cache hit rate, and total live Stockfish 19 nodes/calls invoked.
  - [ ] Populate `assumptions`: FEN canonicalization adjustments from `NormalizationLog`, active skill profile (`beta` or `s, c`, WDL curve, Maia flag), ply-bound derivation method, and any forced suboptimal moves (`delta_E > 0.10`) mathematically dictated by Stage-1 invariants.
  - [ ] Format `primary_pgn` and `alternative_pgns` (with relative posterior probabilities and automatic `[SetUp "1"]`/`[FEN "..."]` tags when `FEN_starting` is non-initial).
- [ ] **5.4 Stage 3 — Memetic Quality-Diversity Layer (`path-solver/src/qd_solver.rs`)**
  - [ ] Wire activation when `enable_qd_diversity = true` or when Stage 2 stalls on wide unanchored gaps (`> 16` plies).
  - [ ] Implement **Path-Anchored Chromosomes** storing legal move sequences + intermediate `PositionKey96` arrays, seeded with `P = 100` invariant-filtered softmax/policy rollouts.
  - [ ] Implement **Transposition-Point Crossover**: index all intermediate `PositionKey96` hashes across the population, pick parent pairs sharing any intermediate key `k`, and splice `P1[..k] + P2[k..]` (100% legal offspring).
  - [ ] Implement **Memetic Local Beam Repair Mutation**: select sub-interval `[t1, t2]` or suffix `[t1..end]` and run tightly bounded local Stage-2 beam (`B_local = 32`, max `6` plies) to repair or bridge legally to `pos_end`.
  - [ ] Implement **Decoupled 3-Axis Multi-Objective Fitness**:
    - `f1`: structural terminal error vs. `pos_end` (`f1 == 0` mandatory for valid PGN output).
    - `f2`: oracle optimality (negative cumulative expected-score drop `sum(delta_E)` via cached oracle).
    - `f3`: behavioral fidelity (Regan–Haworth / Maia / historical NLL).
  - [ ] Implement **NSGA-II** (nondominated Pareto sorting + crowding distance over `f2` vs. `f3` / brevity) and **MAP-Elites** archive grid partitioned by `(opening_plan_hash, intrinsic_ACPL_bin, ply_length)`.
- [ ] **5.5 Milestone 5 Verification & Exit Criteria**
  - [ ] Verify automated `MoveOrderNuance` detection against canonical opening transpositions (e.g., Colle, QGD, Nimzo/QID interchangeable move orders).
  - [ ] Verify certainty scoring behaves monotonically across exact forced lines (`HIGH`), transpositional openings (`MEDIUM`), and wide ambiguous gaps (`LOW`/`AMBIGUOUS`), and does not unfairly penalize paths whose `FEN_starting` and `FEN_ending` inherently differ in evaluation.
  - [ ] Verify Stage 3 QD solver surfaces structurally distinct valid (`f1 = 0`) PGN narratives (e.g., GM precision vs. practical club error-and-recovery lines) on wide gaps.

---

## Milestone 6: API Gateway, Holdout Benchmarks, Observability & Phase 2 Hooks (`crates/api-server` & `benchmarks/`)

- [ ] **6.1 Stateless HTTP/JSON (and Optional gRPC) API (`api-server`)**
  - [ ] Implement `POST /v1/infer-path`:
    - Validate request schema (`fen_starting`, `fen_ending`, optional intermediate waypoints, `options`: `max_plies`, `top_k`, `skill_profile`, `use_historical_bridge`, `enable_qd_diversity`, `strictness`).
    - Orchestrate Stages 0–4 and return response schema (`status`: `SOLVED_HISTORICAL | SOLVED_SYNTHESIZED | SOLVED_HYBRID | IMPOSSIBLE_INVARIANT_VIOLATION | SEARCH_BUDGET_EXCEEDED`, `primary_pgn`, `alternative_pgns`, `meta_analysis`).
  - [ ] Implement `POST /v1/search-fen`:
    - Direct historical search over Lumbra's Gigabase OTB with Roaring filters (`Elo`, `Pre1970_Master`, `OTB`, `Classical`, `Rapid`, `Result`, `Decade`, `Annotated`), `include_reversed_colors`, `strictness`, and progressive structural fallback.
  - [ ] Implement `POST /v1/eval-position`:
    - Sub-millisecond lookup against the 418.7M Lichess Evaluation Cache with optional live Stockfish 19 fallback and WDL/Expected-Score conversion.
  - [ ] Implement `GET /v1/health`:
    - Report RocksDB status, pinned metadata RAM usage, Stockfish 19 worker pool availability, and loaded dataset versions/checksums.
- [ ] **6.2 Operational Guardrails, Config Profiles & Observability**
  - [ ] Implement request validation, per-request compute/latency budgets, concurrency limits, and Stockfish pool backpressure.
  - [ ] Add structured JSON logging and metrics instrumentation (p50/p95/p99 latency per stage, Lichess cache hit rate, live Stockfish nodes/calls, Roaring filter latency, replay verification time).
  - [ ] Finalize deployment configs (`config/workbench_b2.toml`, `config/web_api_b1.toml`, `config/skill_priors.toml`) and zero-downtime atomic directory-swap reload procedure for index updates.
- [ ] **6.3 Automated Stratified Holdout Benchmark Harness (`benchmarks/`)**
  - [ ] Run evaluation harness across the 10,000 withheld stratified OTB games from Lumbra's Gigabase across gap-length sweep `k = 4, 8, 12, 16, 20` plies `(FEN_t, FEN_{t+k})`.
  - [ ] Measure and record baseline reports for:
    - **Exact Sequence Match Rate** (Top-1 and Top-5).
    - **Transposition-Adjusted Match Rate** (ground-truth covered by predicted `move_order_nuances`).
    - **Certainty Calibration Error (ECE)** confirming monotonic ground-truth recovery accuracy across `HIGH > MEDIUM > LOW > AMBIGUOUS`.
    - **Latency & Resource Efficiency** (p50/p95/p99 latency, Lichess Eval Cache hit rate, live Stockfish 19 call/node counts, RAM/disk footprint).
- [ ] **6.4 Phase 2 Extensibility Interfaces (General Chess Understanding)**
  - [ ] Expose clean internal repository/service traits (requiring zero storage schema rewrites) for planned Phase 2 analytical workloads:
    - **Pawn-Structure Evolution Graphs** via `pawn_skeleton_64` / `pawn_index`.
    - **Critical-Moment Fragility Analysis** via Lichess Eval Cache + Stockfish 19 MultiPV move-spread entropy and `delta_E` cliffs.
    - **Repertoire & Opening Novelty Tracking** via O(1) `first_played_game_id` warm headers and Impact-Ordered postings.
    - **Player-Style / Stylometry Profiling** via player-filtered historical corpus + optional personalized Maia hooks.
- [ ] **6.5 Milestone 6 Verification & Exit Criteria**
  - [ ] Pass full end-to-end API integration test suite covering all 4 endpoints, all 5 `infer-path` status codes, invalid/malformed FEN error handling, and budget exhaustion handling.
  - [ ] Confirm holdout benchmark report passes accuracy, ECE calibration, zero-false-positive, latency, and RAM/disk targets on target hardware.

---

## Requirements Traceability Matrix

| Source Document | Key Capabilities & Constraints | Covered In |
| :--- | :--- | :--- |
| **1. Central Core Document** | Path-fiber lifting formulation, WDL Expected Score stability, 3 data assets (Lichess 418.7M, Lumbra `.si4`, Stockfish 19 + optional Maia), Planes A/B/C, `/v1/infer-path` API contract, unspecified params, M1–M6 roadmap | Phase 0, M1–M6 |
| **2. Compiled Research** | FIDE Art. 9.2 canonicalization, 96b/48b Zobrist collision math, `moves2` vs `.sg4`/entropy coding, Warm/Cold Ribbon RocksDB vs Material Sharding, Pre-1970 `Q(g)` + Impact-Ordered GameIDs, adaptive VByte/SIMD-BP128*/Roaring postings, AQRE/Regan–Haworth/Maia formulas, Stockfish MultiPV overhead, 4-axis certainty math | M1.2–1.5, M2.2–2.5, M3.1–3.5, M4.1–4.5, M5.1–5.4 |
| **3. Implementation Plan** | 8-crate Rust workspace, exact struct/file specs (`CanonicalPosition`, `PositionKey96`, `Move16`, `EvalRecord`, `BeamNode`), Profile B1 vs B2, 6-stage solver + `qd_solver.rs`, `meta-analyzer` formulas, 4 REST endpoints, 10k holdout benchmark, Phase 2 hooks | Phase 0.2, M1–M6 |
| **4. System Documentation** | Transparent canonicalization & assumption disclosure, plain-language certainty tiers (`HIGH`/`MEDIUM`/`LOW`/`AMBIGUOUS`), move-order diamond explanations, garbage-in rejection, honest wide-gap limits & waypoint guidance | M1.2, M4.3–4.4, M5.1–5.3, M6.1 |
| **Chess FEN Search System Architecture** | Zipfian singleton split, vertical color-reversal vs horizontal mirror castling guard, 10-step curation & subsumption, `HomePawnData`+`FinalMatSig` pruning, progressive 3-step structural fallback ladder, 6-step online query pipeline, Profiles 1/2/3 & blue/green atomic swap | M1.3–1.5, M2.1–2.5, M4.1, M6.2 |
| **Chess Path Inference Algorithms** | Multi-waypoint segment decomposition, bipartite pawn-capture matching, `h_struct` & `h_eval`, Top-K transposition beam + bidirectional intersection, Memetic Path-Anchored Chromosomes, Transposition-Point Crossover, Local Beam Repair, 3-axis NSGA-II / MAP-Elites | M1.1, M3.3–3.4, M4.3–4.5, M5.4 |
