# **Chess Backend System — 1\. Central Core Document**

**Document Status:** Master Specification v1.0 (December 2026\)  
**System Scope:** General-purpose analytical chess backend; Phase 1 focus on FEN-to-PGN game progression inference.

# **1\. Document Suite Overview**

This document is the master architectural charter for the Chess Backend System. All design decisions, interfaces, and implementation milestones across the four-document suite must align with this specification:

| Document | Role | Authority Level | Link |
| :---- | :---- | :---- | :---- |
| **1\. Central Core Document** | Master vision, core architecture, problem specification, data assets, API contracts, risks, and roadmap. | Governing Charter | [Central Core Document](https://docs.google.com/document/d/1lfImMmTgp0Q9XViPHsKKITX3YAKQm5yQ8G4UYc5SprA/edit) |
| **2\. Compiled Research** | Self-contained technical reference covering mathematics, algorithms, hashing, indexing, engine benchmarks, and empirical datasets. | Authoritative Internal Truth (supersedes external lookups for follow-up work) | [Compiled Research](https://docs.google.com/document/d/1EGrLjpj84y7VWjs4LAjowI-3JyV1s0sO3mJzvJeaIsU/edit) |
| **3\. Implementation Plan** | Component-level software engineering specification, schemas, module boundaries, algorithms, and verification tests. | Engineering Blueprint | [Implementation Plan](https://docs.google.com/document/d/15LHSjhaPdXd-5p4z1NoqGSyimvqp5ERKI3OX2TQdHKA/edit) |
| **4\. System Documentation** | Accessible, non-specialist explanation of how the system processes inputs, reasons about chess trajectories, and reports certainty. | Conceptual Guide | [System Documentation](https://docs.google.com/document/d/16iksLCamQXo7-KfmODmjKAGqHxdV8pZ0y9GwX195-Ck/edit) |

# **2\. System Vision and Phase 1 Objective**

## **2.1 Long-Term Vision**

Build a high-precision analytical chess backend capable of answering complex, structural, and game-theoretic questions to advance chess understanding. Future analytical workloads include pawn-structure evolution mapping, opening novelty tracking, critical-moment fragility analysis, positional similarity retrieval, and player-style inference.

## **2.2 Phase 1 Deliverable: Path-Dependent FEN-to-PGN Inference**

The initial operational target is a deterministic, auditable inference engine that reconstructs the most realistic chess game progression between two board snapshots:

* **Input:** `FEN_starting` \+ `FEN_ending` (plus optional configuration parameters: player strength prior, historical filter constraints, maximum ply budget, top-K candidate count, and strictness mode).  
* **Output:** `PGN` (the highest-posterior realistic move sequence connecting `FEN_starting` to `FEN_ending`) \+ `meta_analysis` (structured quality metrics, certainty score, move-order transposition nuances, evaluation stability trajectory, and explicit underlying assumptions).

# **3\. Formal Problem Definition and Critical Technical Clarifications**

## **3.1 Mathematical Clarification: Immersion vs. Inverse Fiber Lifting**

The project framing initially described mapping positions (FEN) to game progressions (PGN) as an "immersion" from manifold theory. For mathematical precision, the system formalizes this relationship accurately:

* In differential topology, an **immersion** is a map whose differential is locally injective (one-to-one).  
* In chess, the forward map `pi: PGN -> FEN` (replaying moves to reach a board state) is a **many-to-one surjection** because distinct move orders (transpositions) converge onto identical board states.  
* Consequently, the inverse problem `(FEN_starting, FEN_ending) -> PGN` is a **one-to-many inverse relation**. The set of all legal move sequences connecting the two positions forms the **path fiber** over the endpoint pair.  
* The backend solves a **probabilistic section/lifting problem**: it assigns a game-theoretic probability distribution over valid trajectories in the path fiber, selects the highest-posterior PGN(s), and quantifies fiber ambiguity (move-order swaps and competing narratives) inside `meta_analysis`.

## **3.2 Operationalizing "Stockfish Evaluation Stability"**

The core modeling premise states that players select moves that keep the Stockfish evaluation stable because rational players only play moves that are good for them. Two verified technical constraints dictate how this premise must be engineered:

1. **Deterministic Alpha-Beta Best-Move Failure:** Requiring zero centipawn loss per move (strict principal variation matching) causes zero-solution failures whenever either player deviates slightly from perfection or whenever `FEN_ending` has a materially different evaluation from `FEN_starting`.  
2. **Nonlinear Centipawn Saturation:** Raw centipawns do not map linearly to winning probability. Dropping from \+800 cp to \+600 cp barely changes winning probability, whereas dropping from \+100 cp to \-100 cp reverses the expected game outcome.

**Adopted Standard:** Evaluation stability is defined using **Win-Draw-Loss (WDL) Expected Score** (`E = W + 0.5 * D`). Transition costs penalize cumulative expected-score loss (`delta_E`) under boundedly rational game-theoretic models (Agent Quantal Response Equilibrium / Maximum Entropy Inverse Reinforcement Learning and Regan–Haworth Intrinsic Rating models), optionally blended with a human behavioral policy prior (such as Maia) and empirical OTB move frequencies.

# **4\. Core Data Assets and Compute Engines**

The backend integrates three foundational resources:

| Resource | Verified Specification (as of Dec 2026\) | System Role | Primary Constraints |
| :---- | :---- | :---- | :---- |
| **Lichess Evaluations Dataset** (`lichess_db_eval.jsonl.zst`) | 418,731,891 Stockfish-evaluated positions ([Lichess Open Database](https://database.lichess.org/), updated 2026-12-02). JSONL format: 4-field EPD `fen`, `evals` array (`knodes`, `depth`, `pvs` with `cp`/`mate` and UCI `line`). | **Primary Evaluation Oracle Cache.** Eliminates redundant live engine calls during search and supplies pre-computed MultiPV spreads. | Produced by heterogeneous browser Stockfish flavors; variable search depths; requires canonical EPD matching and local indexed storage. |
| **Lumbra's Gigabase OTB** (`.si4` — Scid vs PC) | \~11+ million curated Over-The-Board (OTB) games (1.46 GB `.7z` archive, [Lumbra's Gigabase](https://lumbrasgigabase.com/en/download-area-en/)). Stored in Scid v4 format (`.si4`/`.sg4`/`.sn4`). | **Historical Ground-Truth Corpus.** Provides instant exact historical bridges, empirical master transition priors, and structural fallback games. | Legacy `.si4` format is capped at 16,777,216 games; games where both players had Elo 1–1799 were removed to fit the limit; pre-1970 classical games lack FIDE Elo tags. |
| **Live Stockfish Engine** | **Stockfish 19** (released Sept 5, 2026; single SFNNv16 NNUE network; supports UCI `UCI_ShowWDL` and `MultiPV`). | **Live Oracle & Final Verifier.** Evaluates uncached positions, resolves sharp tactical branches, and performs final high-depth verification of candidate PGNs. | Deep `MultiPV` carries heavy throughput overhead (-234.5 \+/- 2.8 Elo cost at MultiPV=5 in official Stockfish benchmarks). Must be invoked selectively after pruning and cache checks. |
| **Optional Behavioral Policy** (Maia / Maia-2 / Maia-3) | Neural human move-prediction models (single-pass inference without tree search; 12-ply history context). | **Optional Human Realism Prior.** Distinguishes humanly plausible moves from engine-only lines when inferring non-engine games. | Not currently bundled in user-provided datasets; designed as an optional plug-in scoring module. |

# **5\. High-Level System Architecture**

The backend is divided into three decoupled planes:

## **Plane A: Offline Ingestion and Read-Optimized Storage**

* **Canonical Position Normalization:** Strips path-dependent FEN fields 5 (halfmove clock) and 6 (fullmove number), enforces FIDE Article 9.2 strictly legal en passant rules, and normalizes castling rights to 16 per-rook-file bits (Chess960 safe).  
* **Historical Corpus Pipeline:** Extracts games from Lumbra's Gigabase OTB (`.si4`), applies deduplication, legality validation, and Pre-1970 Historical Quality Scoring `Q(g)`, sorts games by descending quality to assign **Impact-Ordered GameIDs**, writes a flat 16-bit `moves2` binary move store (2 bytes/ply) and 56-byte metadata/signature records, and builds a **Frequency-Tiered Warm/Cold RocksDB Index** (96-bit Zobrist keys for recurring positions; 48-bit verified prefixes for singletons) with pinned Ribbon filters and in-RAM Roaring metadata bitmaps.  
* **Evaluation Cache Pipeline:** Ingests all 418,731,891 positions from `lichess_db_eval.jsonl.zst` into a fast indexed evaluation store (supporting both 96-bit random access and optional 19-bit material-sharded sequential locality).

## **Plane B: Multi-Stage Online Inference Engine**

1. **Stage 0 — Fast-Path Historical Bridge Lookup:** Queries `FEN_starting` and `FEN_ending` in the Warm/Cold index, intersects matching GameIDs, and verifies exact ply ordering via branchless `moves2` replay. Exact historical bridges serve as gold-standard candidates and empirical priors.  
2. **Stage 1 — Retrograde Invariant Gate:** Validates legality of both FENs and computes monotonic physical constraints (missing material budgets, minimum pawn-capture bipartite matching, promotion ceilings, irreversible castling/pawn-rank bounds, and admissible remaining-ply lower bound `h_struct`). Immediately rejects impossible FEN pairs.  
3. *Stage 2 — Invariant-Pruned Heuristic Beam / Weighted A Search (Primary Solver):*\* Searches legal transitions between `FEN_starting` and `FEN_ending`, pruning branches violating Stage-1 invariants. Uses a Zobrist transposition table storing the top-K distinct prefixes per intermediate position to capture move-order transpositions. Scores edges via two-tier evaluation (Lichess Eval Cache \+ historical frequency \+ optional Maia prior \-\> selective Stockfish 19 MultiPV). Uses bidirectional intersection when reverse un-move branching is narrow.  
4. **Stage 3 — Memetic Quality-Diversity Layer (Wide-Gap / Multi-Narrative Mode):** Activated for long unanchored gaps where surfacing structurally distinct candidate PGNs (e.g., GM precision vs. practical club errors) is prioritized. Uses transposition-point crossover, bounded local beam repair mutation, and NSGA-II / MAP-Elites niching.  
5. **Stage 4 — High-Depth Verification and Meta-Analysis:** Runs deep Stockfish 19 verification (plus optional Syzygy tablebases in endgames) on surviving Top-K trajectories, computes the composite certainty metric, detects interchangeable move-order diamonds, and formats output.

## **Plane C: API and Future Extensibility Layer**

Exposes stateless JSON/gRPC endpoints for path inference, FEN lookup, evaluation lookup, and future Phase 2 chess-understanding modules (structural search, pawn-skeleton graphs, repertoire profiling).

# **6\. Core API Contract**

## **6.1 Request Schema (`POST /v1/infer-path`)**

* `fen_starting` (string, required): Starting FEN (standard 6-field or 4-field EPD).  
* `fen_ending` (string, required): Target FEN.  
* `options` (object, optional):  
  * `max_plies` (integer or null): Maximum search depth; inferred from fullmove difference when counters are trustworthy, otherwise bounded by iterative deepening.  
  * `top_k` (integer, default `5`): Number of ranked candidate PGNs to return.  
  * `skill_profile` (enum/object, default `master_otb`): Controls rational sensitivity (`beta` or Regan–Haworth `s, c`) and WDL curve (`stockfish_engine` vs. `human_lichess`).  
  * `use_historical_bridge` (boolean, default `true`): Enable Stage-0 exact OTB game retrieval.  
  * `enable_qd_diversity` (boolean, default `false`): Enable Stage-3 MAP-Elites/NSGA-II multi-narrative search for wide gaps.  
  * `strictness` (enum, default `FIDE_EXACT`): `FIDE_EXACT` or `BOARD_ONLY`.

## **6.2 Response Schema**

* `status` (enum): `SOLVED_HISTORICAL`, `SOLVED_SYNTHESIZED`, `SOLVED_HYBRID`, `IMPOSSIBLE_INVARIANT_VIOLATION`, or `SEARCH_BUDGET_EXCEEDED`.  
* `primary_pgn` (string): Highest-posterior move progression in standard PGN format (with `[SetUp "1"]` and `[FEN "..."]` tags when `FEN_starting` is not the initial chess array).  
* `alternative_pgns` (array): Remaining Top-K distinct trajectories with relative posterior probabilities.  
* `meta_analysis` (object):  
  * `certainty_score` (float, `0.0` to `1.0`) and `certainty_tier` (`HIGH`, `MEDIUM`, `LOW`, `AMBIGUOUS`).  
  * `certainty_breakdown`: Sub-scores for `posterior_dominance`, `structural_uniqueness`, `evaluation_stability`, and `historical_support`.  
  * `move_order_nuances` (array): Explicit ply intervals where alternative move orders transpose to the same intermediate FEN with equivalent evaluation stability (e.g., swappable move pairs/diamonds, delta-E variance, and whether alternative orders appear in Lumbra's Gigabase).  
  * `evaluation_profile`: Starting/ending eval, per-ply Stockfish `cp` and `WDL` expected score `E`, cumulative `delta_E`, maximum single-ply drop, ACPL by color, and inferred intrinsic performance rating.  
  * `provenance`: Count of exact OTB games matching the bridge, cache hit rate against Lichess Evaluations (418.7M positions), and number of live Stockfish 19 nodes invoked.  
  * `assumptions`: Explicit record of canonicalization adjustments (e.g., stripped invalid EP square), skill prior parameters, ply-bound assumptions, and any forced suboptimal deviations required to reach `FEN_ending`.

# **7\. Known Risks, Technical Limitations, and Unspecified Parameters**

## **7.1 Candid Technical Risks**

1. **Combinatorial Explosion Over Long Unanchored Gaps:** Reconstructing \>16–20 plies between two positions with no intermediate waypoints and no historical corpus overlap remains computationally hard. Even specialized cooperative proof-game solvers stall on complex capture/promotion nets.  
2. **Absence of Published Benchmarks:** No peer-reviewed benchmark currently measures adversarial FEN-to-PGN reconstruction accuracy. Internal holdout benchmarks on Lumbra's Gigabase OTB are mandatory during Phase 1\.  
3. **Evaluation Cache Heterogeneity:** Lichess evaluations originate from heterogeneous browser Stockfish versions and varying depths; raw scores across different depths must be normalized and verified by live Stockfish 19 on final candidates.  
4. **Database Scope Boundaries:** Lumbra's Gigabase OTB `.si4` excludes games where both players were rated 1–1799 (to remain under the 16.77M `.si4` limit) and lacks numeric Elo tags for pre-1970 games.  
5. **MultiPV Latency Trap:** Unthrottled live Stockfish MultiPV queries will stall request throughput. Strict cache-first and two-tier pruning discipline is non-negotiable.

## **7.2 Unspecified Project Parameters (To Be Confirmed Before Production Deployment)**

The following operational parameters are not yet specified and are parameterized in the Implementation Plan rather than assumed:

| Parameter | Status | Impact on Implementation |
| :---- | :---- | :---- |
| Target Host Hardware (CPU cores, RAM, NVMe vs. HDD) | Unavailable / Not provided | Determines Arch B1 (Warm/Cold RocksDB, \~7 GiB disk, \<1 ms NVMe) vs. Arch B2 (Warm \+ pruned scan, \~3.5 GiB disk, \~100 ms cold scan), plus Stockfish worker pool size. |
| Concurrency & Deployment Model (Single workstation vs. multi-user web API) | Unavailable / Not provided | Governs whether Arch B2 linear fallback scanning is acceptable or Arch B1 zero-scan indexing is required. |
| Primary Implementation Language Preference | Unavailable / Not provided | Implementation Plan specifies Rust for ingestion/indexing/search core (verified 40k+ games/s) with optional Python/HTTP facade. |
| Default Player Strength Assumption | Unavailable / Not provided | Determines default WDL curve (Stockfish engine vs. Lichess human) and AQRE/Regan-Haworth parameters. |
| Optional Maia Policy Weighting | Unavailable / Not provided | Determines whether ONNX Maia inference is enabled by default in Stage-2 move scoring. |

# **8\. Master Implementation Roadmap**

| Milestone | Scope | Key Exit Criteria |
| :---- | :---- | :---- |
| **M1: Chess Core & Canonicalizer** | FIDE Article 9.2 canonicalizer, 96-bit/48-bit Zobrist hashing, `moves2` codec, retrograde invariant checker. | 100% pass rate on FIDE en passant/castling/Chess960 edge-case test suite; \>=30M plies/s single-core incremental replay. |
| **M2: Lumbra's Gigabase Ingestion** | `.si4` extraction/parsing, curation gate, Pre-1970 `Q(g)` scoring, Impact-Ordered GameIDs, Warm/Cold RocksDB \+ Roaring bitmaps. | All \~11M+ OTB games indexed; zero false positives after mandatory replay verification; sub-2 ms warm FEN lookup on NVMe. |
| **M3: Lichess Eval Cache & Stockfish 19 Pool** | Ingestion of 418,731,891 Lichess evaluations into indexed store; persistent UCI Stockfish 19 pool with WDL & MultiPV throttling. | Sub-millisecond cached eval lookup; deterministic WDL-to-Expected-Score conversion; bounded live engine latency. |
| **M4: Stage 0–2 Inference Engine** | Historical bridge lookup, retrograde pruning, Top-K Zobrist Beam / Weighted A\* solver with two-tier scoring. | Solves masked OTB holdout gaps (4–16 plies) with measured Top-K recall and verified PGN legality. |
| **M5: Meta-Analysis, Certainty & Stage 3 QD** | Transposition-diamond detector, composite certainty metric, assumption logger, optional Memetic MAP-Elites / NSGA-II wide-gap solver. | Calibrated certainty scores on holdout suite; automated move-order nuance annotations verified against known opening transpositions. |
| **M6: API Gateway & Phase 2 Hooks** | REST/gRPC service, structured logging, metrics, and extensibility interfaces for general chess-understanding queries. | End-to-end integration tests passing; latency/memory budgets verified on target hardware. |

