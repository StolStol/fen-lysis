# **Chess Backend System — 2\. Compiled Research (Authoritative Technical Reference)**

**Document Role:** Comprehensive Internal Source of Truth  
**Parent Charter:** [1\. Central Core Document](https://docs.google.com/document/d/1lfImMmTgp0Q9XViPHsKKITX3YAKQm5yQ8G4UYc5SprA/edit)  
**Scope:** All theoretical, mathematical, algorithmic, empirical, and systems-engineering knowledge required to design, implement, and validate the Chess Backend System. Follow-up engineering specifications and code implementations must treat the definitions, equations, benchmarks, and constraints in this document as authoritative baseline truth.

# **1\. Chess State-Space Geometry and Path Dependence**

## **1.1 State Space and Trajectory Cardinality**

* Legal reachable chess positions: approximately 10^43 to 4 x 10^44 states.  
* Distinct legal game trajectories (game-tree complexity): approximately 10^120 paths.  
* A 6-field Forsyth–Edwards Notation (FEN) string specifies: (1) piece placement, (2) active side to move, (3) castling availability, (4) en passant target square, (5) halfmove clock (plies since last pawn push or capture for the 50-move rule), and (6) fullmove number.  
* While a FEN is nearly a complete Markov state for forward move generation, it is lossy in the backward direction: it discards captured material identities, promotion histories, whether a piece on an original square is the starting piece or a promoted replacement (for example, a White rook on h1 that is actually the original a1 rook after the h1 rook was captured, invisibly invalidating kingside castling), and threefold-repetition history.

## **1.2 Structural and Behavioral Path Dependence**

* **Structural Path Dependence:** Chess is a directed graph of states partitioned by irreversible transitions: pawn advances, captures, promotions, and forfeitures of castling rights. An early pawn push or piece trade permanently excludes vast regions of state space unless exact compensating captures occur later.  
* **Behavioral Path Dependence:** Empirical neural move-matching research ([Maia KDD 2020](https://www.cs.toronto.edu/~ashton/pubs/maia-kdd2020.pdf)) demonstrated that providing the preceding 12 plies (6 moves per side) significantly improves human next-move prediction accuracy compared to static single-board inputs. Similarly, [Regan and Haworth](https://centaur.reading.ac.uk/19778/1/Intrinsic_Rating.pdf) established that turn-by-turn independence breaks down when consecutive moves form a planned tactical sequence or when an attractive but objectively inferior move consistently draws human players.  
* **One-to-Many Inverse Relation:** Mapping a FEN (or FEN pair) to PGN is inherently one-to-many due to opening transpositions, move-order inversions, and differing skill-level narratives (e.g., an accurate grandmaster line vs. mutual blunders netting the same final material balance). Inserting `[FEN "..."]` in a PGN setup tag resumes play from a snapshot but does not solve trajectory inference.

# **2\. Canonical Position Identity and Chess-Rule Edge Cases**

Incompatible FEN conventions across chess tools break transposition detection unless incoming FENs and ingested games share a single canonical equivalence relation.

## **2.1 Mandatory Stripping of Move Counters**

Fields 5 (halfmove clock) and 6 (fullmove number) are path-dependent metadata, not intrinsic position properties. Both fields must always be discarded when computing canonical position keys, retaining only the 4-field Extended Position Description (EPD) core.

## **2.2 En Passant, Castling, and Chess960 Canonicalization Matrix**

| Rule Dimension | Standard FEN (Edwards) | X-FEN / Polyglot | FIDE Article 9.2 (Strict Legality) | Mandatory System Policy |
| :---- | :---- | :---- | :---- | :---- |
| **En Passant Square** | Set behind any 2-square pawn push (e.g., e3 after 1.e4), even with no adjacent enemy pawn. | Set only if an adjacent enemy pawn exists (pseudo-legal); ignores king pins. | Set only if at least one en passant capture is strictly legal (does not expose own king to check via rank, file, or diagonal pin). | **Enforce FIDE Article 9.2 strict legality** for primary keys. Offer optional `BOARD_ONLY` mode ignoring EP and castling. |
| **Standard Castling Rights** | `KQkq` or `-`; often stale in hand-edited FENs. | Cleared irreversibly when king or respective rook moves or is captured. | Identical to X-FEN; temporary obstruction or check through castling squares does not forfeit rights. | **Sanitize on parse** (strip flags if king/rook absent from valid squares) before hashing. |
| **Chess960 Castling** | Ambiguous if two rooks stand on the same side of the king. | `KQkq` for outermost rooks; file letters `A-H`/`a-h` for inner rooks. | Shredder-FEN uses explicit rook file letters (`HAha` for standard chess). | Represent castling internally as a **16-bit per-rook-file mask**: `bit = color * 8 + rook_file` (standard chess: bits 0, 7, 8, 15). |
| **Variant Detection** | Trusts `[Variant "..."]` header tag. | Uses `[SetUp "1"]` \+ `[FEN "..."]`. | N/A | **Infer Chess960 from starting FEN**, never trust `[Variant "Standard"]` alone (2025 Freestyle broadcasts mislabeled Chess960 games as Standard). |

## **2.3 Board Symmetry Rules**

* **Vertical Color-Reversal Symmetry (Valid):** Chess rules are strictly invariant under vertical rank flip (`rank 1 <-> rank 8`) paired with color inversion (`White <-> Black`, case swap on pieces and castling rights, EP rank `3 <-> 6`). Supporting color-reversed queries requires zero extra index storage; issue a second lookup with the flipped canonical FEN.  
* **Horizontal File Mirroring (Invalid with Castling):** Because the king starts on the e-file (not board center), kingside and queenside castling are geometrically asymmetric. Horizontal mirroring must be disabled whenever castling rights exist and restricted solely to castling-free endgame or motif searches.

# **3\. Game-Theoretic Modeling of Rational Play and Evaluation Stability**

## **3.1 Centipawn Saturation vs. WDL and Expected Score**

Raw centipawn (cp) differences distort trajectory scoring because winning chances saturate nonlinearly. Modern Stockfish maps evaluation `v` into Win (`W`), Draw (`D`), and Loss (`L`) probabilities using a logistic model parameterized by game progression `m` (historically ply-based through Stockfish 16.1, now material-based in newer releases; see [Stockfish WDL Model](https://github.com/official-stockfish/WDL_model)):

* `W(v, m) = 1 / (1 + exp(-(v - a(m)) / b(m)))`  
* `L(v, m) = 1 / (1 + exp(-(-v - a(m)) / b(m)))`  
* `D(v, m) = 1 - W(v, m) - L(v, m)`  
* **Expected Score:** `E(v, m) = W(v, m) + 0.5 * D(v, m)`

Engine WDL curves differ sharply from human play. Stockfish's engine-fit curve assigns \~75% expected score near \+100 cp, whereas the Lichess human expected-score formula (calibrated around \~2300-rated human games) requires \+300 cp to reach 75.11%:

* **Lichess Human Formula:** `Win% = 50 + 50 * (2 / (1 + exp(-0.00368208 * cp)) - 1)` (independent Stack Exchange regression on older data found slopes 0.0033–0.0035).

| Oracle Eval (cp) | Stockfish 14.1 (ply=20) W/D/L (Exp. Score) | Stockfish 14.1 (ply=60) W/D/L (Exp. Score) | Stockfish 14.1 (ply=120) W/D/L (Exp. Score) | Lichess Human Expected Score |
| :---- | :---- | :---- | :---- | :---- |
| 0 | 9.3% / 81.4% / 9.3% (50.0%) | 5.9% / 88.2% / 5.9% (50.0%) | 3.4% / 93.2% / 3.4% (50.0%) | 50.00% |
| \+50 | 19.7% / 76.2% / 4.1% (57.8%) | 17.5% / 80.7% / 1.8% (57.8%) | 10.0% / 88.9% / 1.1% (54.4%) | 54.59% |
| \+100 | 37.2% / 61.1% / 1.7% (67.7%) | 41.7% / 57.7% / 0.6% (70.6%) | 25.9% / 73.8% / 0.4% (62.8%) | 59.10% |
| \+167 | 65.7% / 33.8% / 0.5% (82.6%) | 78.5% / 21.4% / 0.1% (89.2%) | 61.9% / 38.0% / 0.1% (80.9%) | 64.91% |
| \+300 | 95.2% / 4.8% / 0.1% (97.6%) | 98.9% / 1.1% / 0.0% (99.5%) | 97.2% / 2.8% / 0.0% (98.6%) | 75.11% |

**WDL Caveats:** Stockfish WDL is a statistical mapping from scalar evaluation, not a tactical proof verifier. It can misclassify drawn fortresses or emit non-zero loss rates in theoretical draws with insufficient mating material. Scoring transitions by `delta_E` (and inspecting full W/D/L spread when separating quiet draws from sharp double-edged lines) compresses \+400 vs. \+800 cp artifacts (81% vs. 95% on Lichess scale).

## **3.2 Probabilistic Transition Models (Converting Spreads to Path Likelihoods)**

Given oracle evaluation losses L(s, a) \= V\*(s) \- Q(s, a) \>= 0 for each legal move a at state s, three complementary mathematical models govern trajectory probabilities:

### **1\. AQRE and Maximum Entropy Inverse Reinforcement Learning (MaxEnt IRL)**

* Under McKelvey and Palfrey's Agent Quantal Response Equilibrium (AQRE) and [Ziebart et al. (2008)](https://www.cs.cmu.edu/~bziebart/publications/maximum-entropy-inverse-reinforcement-learning.pdf), complete trajectory probability is globally normalized:  
  `P(tau) = exp(-beta * sum_t L(s_t, a_t)) / Z`  
* Here `L(s_t, a_t)` is the active player's loss in expected score (`delta_E`) or scaled centipawns, and `beta` is rationality sensitivity.  
* **Verified Numeric Example:** On candidate move evaluations `[+30, +5, -50, -170]` cp (losses `[0, 25, 80, 200]` cp):  
  * At `beta = 0.02`: probabilities \= `[54.74%, 33.20%, 11.05%, 1.00%]`.  
  * At `beta = 0.10`: probabilities \= `[92.39%, 7.58%, 0.03%, 0.00%]`.

### **2\. Regan–Haworth Intrinsic Rating Model**

* Replaces single temperature `beta` with two parameters: **sensitivity `s`** (scales pawn-unit differences `delta_i`) and **consistency `c`** (controls tail decay rate of poor moves), with a proportional scaling correction at high absolute evaluations.  
* **Shares Formulation:** `p_i proportional to 1 / (1 + (delta_i / s)^c)` (or inverse-exponential equivalent).  
* **Verified Numeric Example:** On pawn-loss spread `[0.00, 0.25, 0.80, 2.00]` with `s = 0.15, c = 1.5`: move probabilities \= `[64.15%, 26.76%, 7.13%, 1.97%]`.  
* Bidirectional utility: estimates `(s, c)` from a reconstructed game or generates realistic move likelihoods from target `(s, c)`.

### **3\. Human Behavioral Policy Priors (Maia / Maia-2 / Maia-3)**

* Pure oracle-loss models assume humans rank candidate moves in the same order as engines, which fails empirically.  
* [Maia (KDD 2020\)](https://www.cs.toronto.edu/~ashton/pubs/maia-kdd2020.pdf) outperformed Stockfish and Leela on human move prediction across 1100–1900 ratings (\>52% peak accuracy; \>=46% cross-rating; \+5 percentage points over Stockfish/Leela even above 1900). Adding 10 rollouts of tree search degraded human prediction accuracy.  
* **Case Study (Morphy, Paris 1858):** Stockfish 17 (depth 20\) preferred `13...Nxd7 (-5.57)`, whereas Maia3 assigned 92.26%–96.34% probability to the human move `13...Rxd7` across 1000–2200 settings ([Chessdrive Analysis](https://chessdrive.io/blog/maia-chess)).  
* **Player Stylometry:** Microsoft Research personalized Maia models achieved 94% player identification over 30-game sets and 98% over 100 games across 400 players.  
* **Blending Formula:** Combined edge negative log-likelihood:  
  `cost(s, a) = w_oracle * NLL_oracle(s, a) + w_hist * NLL_historical(s, a) + w_behav * NLL_behavioral(s, a)`  
  For super-GM/engine games, set `w_behav -> 0` (Stockfish–Leela move similarity in TCEC is \~75%–80%).

## **3.3 Stockfish 19 and MultiPV Computational Cost**

* **Current Engine Baseline:** [Stockfish 19](https://stockfishchess.org/blog/2026/stockfish-19/) (shipped September 5, 2026\) uses a unified SFNNv16 NNUE architecture (+44 Elo over Stockfish 18\) and supports `UCI_ShowWDL` and `MultiPV`.  
* **Verified MultiPV Overhead ([Stockfish Useful Data](https://official-stockfish.github.io/docs/stockfish-wiki/Useful-data.html)):**  
  * Time-controlled playing strength loss vs. `MultiPV=1`:  
    * `MultiPV=2`: `-97.2 +/- 2.1 Elo`  
    * `MultiPV=3`: `-156.7 +/- 2.8 Elo`  
    * `MultiPV=5`: `-234.5 +/- 2.8 Elo`  
  * Fixed-depth Elo gain (`MultiPV=2..5` at 580s+5.8s): `+45.7 +/- 3.1` to `+63.7 +/- 3.6 Elo` due to wider node expansion.  
  * Depth scaling across depths 14–17: `+66.82 +/- 7.79 Elo` (d15 vs d14), `+54.29 +/- 7.35 Elo` (d16 vs d15), `+58.21 +/- 7.24 Elo` (d17 vs d16).  
* **Architectural Rule:** Never invoke deep live `MultiPV` on raw unpruned legal moves. Always check the Lichess 418.7M evaluation cache first, prune structurally via retrograde invariants, pre-rank with historical/behavioral/shallow filters, and reserve deep live `MultiPV` strictly for surviving high-priority nodes and final verification.

# **4\. Path Inference Algorithms (FEN-to-PGN Reconstruction)**

## **4.1 Paradigm Comparison**

| Inference Paradigm | Objective Function | Player Rationality Model | Multi-PGN Handling | Primary Limitation |
| :---- | :---- | :---- | :---- | :---- |
| **Cooperative Proof Game Solvers** (Natch, Euclide, Popeye, Jacobi) | Minimize ply count or satisfy fixed length | Cooperative helpgame (both sides conspire) | Seeks unique (dual-free) solutions | Produces strategically absurd, anti-competitive maneuvers |
| **Deterministic Oracle Best-Response** | Exact PV match (0 loss) | Perfect superhuman rationality | Tied optimal transpositions only | Zero recall if either player made any suboptimal move |
| *Invariant-Pruned Heuristic Search (Beam / Weighted A)*\* | Maximize posterior trajectory likelihood under oracle \+ skill priors | Boundedly rational adversarial win-seeking | Strong via Top-K beam \+ transposition prefix retention | Exponential branching on long unanchored gaps; premature pruning on deceptive tactics |
| **Memetic Quality-Diversity GA (Transposition-GA \+ NSGA-II / MAP-Elites)** | Pareto / grid illumination of structurally diverse high-likelihood PGNs | Boundedly rational across multiple skill/style tiers | Exceptional (prevents collapse to single line) | High compute cost; requires cached oracle tables and fast beam repair |

### **Reasons for Classical Algorithm Exclusion**

* **Exact Viterbi:** Defines the theoretical MAP path over a history-windowed graph, but exact state enumeration is intractable on chess. Beam Search is its bounded-width approximation.  
* **Proof-Number Search (PNS / DFPN):** Solves AND/OR game trees for forced win/loss truth values, which is the wrong abstraction for finding a plausible joint cooperative-in-reachability, competitive-in-intent trajectory.  
* **Standard Genetic Algorithms:** Fail due to extreme epistasis (single-point crossover or random move mutation breaks downstream legality), needle-in-a-haystack exact terminal matching, and prohibitive oracle evaluations (e.g., 100 individuals x 500 generations x 30 plies \= 1,500,000 ply evaluations without caching).

## **4.2 Primary Production Solver: Invariant-Pruned Heuristic Search (6-Stage Pipeline)**

For any ordered segment `(FEN_start -> FEN_end)`:

* **Stage 1: Retrograde Legality & Bipartite Invariant Extraction**  
  Validate legality; compute missing-material budgets by color; solve constrained bipartite matching for minimum pawn captures needed to explain shifted pawn files; compute promotion ceilings (accounting for blocked pawns); compute irreversible castling and en passant bounds. Reject structurally impossible pairs immediately.  
* **Stage 2: Admissible Structural Lower Bound (`h_struct`)**  
  Compute minimum remaining plies from shortest-path piece displacements, mandatory promotions, and king/rook movements needed to forfeit/preserve castling rights. Whenever remaining ply budget `R` is bounded, prune any child where `h_struct > R`, where an irreversible pawn push passes its target rank, or where a capture destroys material still required in `FEN_end`.  
* **Stage 3: Two-Tier Transition Scoring (`g`\-cost)**  
  Check Lichess Eval Cache and historical frequency; apply fast single-pass filter (historical/Maia/shallow alpha-beta); invoke selective Stockfish 19 MultiPV only on top-ranked or tactically sharp candidates. Score transitions by negative log-likelihood under AQRE/Regan–Haworth \+ behavioral/historical priors. This suppresses bizarre cooperative themes (Ceriani-Frolkin sacrificed promotions, Pronkin impostors) unless forced by Stage-1 invariants.  
* **Stage 4: Game-Theoretic Cost-to-Go (`h_eval`)**  
  Add an evaluation-gap heuristic proportional to unexplained discrepancy between current expected score `E(s)` and target expected score `E(FEN_end)`. Reaching a significantly shifted evaluation in few remaining plies implies unavoidable cumulative `delta_E` errors.  
* **Stage 5: Zobrist-Deduplicated Beam & Bidirectional Search**  
  Maintain a bounded beam (or Weighted A\* frontier) backed by a Zobrist transposition table storing the top-K distinct path prefixes per intermediate position hash so legitimate move-order transpositions are preserved rather than overwritten. When backward un-move branching from `FEN_end` is constrained (low capture/promotion ambiguity), run a retrograde frontier backward to intersect the forward beam.  
* **Stage 6: Multi-PGN Stitching & High-Depth Verification**  
  Collect all trajectories hitting `FEN_end` within a log-likelihood margin of the top path, concatenate multi-waypoint segments if present, and execute high-depth Stockfish 19 (+ Syzygy tablebases when \<=7 pieces) verification.

## **4.3 Secondary Exploratory Solver: Memetic Quality-Diversity GA**

Used for wide unanchored gaps when surfacing multiple qualitatively different PGN stories outweighs single-path speed:

* **Path-Anchored Chromosomes:** Legal move sequences paired with intermediate Zobrist hashes, seeded by invariant-filtered softmax/policy rollouts.  
* **Transposition-Point Crossover:** Scans parents `P1, P2` for any shared intermediate Zobrist hash `h` and splices `P1[..h] + P2[h..]`, guaranteeing 100% legal offspring while recombining strategic plans.  
* **Memetic Local Beam Repair Mutation:** Selects a sub-interval `[i, j]` or suffix toward `FEN_end` and invokes tightly bounded heuristic beam search to repair or re-bridge legally.  
* **Decoupled 3-Axis Multi-Objective Fitness:**  
  * `f1` (Structural Terminal Error): Mismatched piece counts, pawn structure defects, castling/EP discrepancies relative to `FEN_end` (`f1 = 0` mandatory for valid PGN output).  
  * `f2` (Oracle Optimality): Negative cumulative expected-score loss `sum(delta_E)` from cached oracle queries.  
  * `f3` (Behavioral Fidelity): Trajectory log-likelihood under calibrated Regan–Haworth / Maia / historical OTB profiles.  
* **Diversity Preservation:** NSGA-II extracts the Pareto frontier trading off engine accuracy (`f2`) vs. human plausibility (`f3`) or brevity. MAP-Elites illuminates a structured descriptor grid (e.g., axes: opening/plan family, inferred intrinsic ACPL rating bin, and ply length), keeping the best valid PGN per cell.

# **5\. Historical Database Architecture and Evaluation Caching**

## **5.1 Zipfian Singleton Explosion and Corpus Regimes**

* Chess opening popularity follows a power law whose exponent grows linearly with depth; pooled opening weights obey Zipf's law with universal exponent \~2.05 (`R > 0.9992`, [arXiv:0704.2711](https://arxiv.org/abs/0704.2711)).  
* **Empirical Singleton Dominance:**  
  * Chessmont Kaggle dataset (21.5M games, 1.89B plies): 71.0% unique positions (1.34B FENs), 94.6% appear exactly once.  
  * Lichess 500M games (2019 report): 21.55B unique positions, 76% appear exactly once.  
  * 3M-game Lichess fit: distinct-position ratio decays logarithmically via `y = 0.7224 - 0.01765 * ln(x)`.  
* **Existing Project Datasets:**  
  * **Lumbra's Gigabase OTB (`.si4`):** \~11+ million OTB games (\~84 plies/game avg \-\> \~924M plies, \~656M unique positions, \~620M singletons). Uses Scid v4 files (`.si4` index, `.sg4` games, `.sn4` namebase), hard-capped at 16,777,216 games (games with both players Elo 1–1799 removed).  
  * **Lichess Evaluations (`lichess_db_eval.jsonl.zst`):** 418,731,891 evaluated positions (updated 2026-12-02). Each JSON line contains 4-field `fen` and `evals` array (`depth`, `knodes`, `pvs` with `cp`/`mate` and UCI `line`).

## **5.2 Dual-Width Zobrist Hashing and Exact Collision Mathematics**

* **Zobrist Structure:** XOR of 781 Polyglot random keys (768 piece-square \+ 4 standard \[or 16 Chess960\] castling \+ 8 en passant file \+ 1 side-to-move).  
* **Incremental Speedup:** Updating via 2–4 register XORs per ply reaches 33.6M plies/s single-core vs. 3.15M plies/s from-scratch recomputation (10.68x speedup, [gigachess-rs](https://github.com/itshak/gigachess-rs)).  
* **Theoretical Independence:** Simple tabulation (Zobrist) hashing is 3-wise independent (not 4-wise independent).  
* **Exact Collision Equations** for `N` unique positions into `b`\-bit space (`M = 2^b`):  
  * Expected colliding pairs: `E[collisions] = N * (N - 1) / (2 * 2^b)`  
  * Corpus-wide collision probability: `P_any ≈ 1 - exp(-N * (N - 1) / (2^(b + 1)))`  
  * 50% birthday threshold: `N_50 ≈ 1.1774 * 2^(b / 2)`  
  * Single-query false-positive probability: `P_fp = N / 2^b`  
* **Key Sizing Rules Derived From Thresholds:**  
  * **96-bit Warm PositionKey:** Concatenate standard 64-bit Polyglot Zobrist hash \+ independent 32-bit Zobrist hash (seeded via disjoint `splitmix64`). At 500B positions, `P_any = 1.58 x 10^-6` and `P_fp = 6.31 x 10^-18` (versus \~6,780 colliding pairs under 64-bit alone).  
  * **48-bit Verified Cold Prefix:** At 600M unique positions (10M master games), `P_fp = 2.13 x 10^-6` (\~639 corpus colliding pairs). At 500B positions, `P_fp = 1.77 x 10^-3` (avg 1.002 candidates fetched per lookup).  
  * **Mandatory Exact Bitboard Replay Verification:** Replay all returned Top-K candidates (e.g., K=20) from the binary move store. At \~30 ns/ply (`moves2`, \~2.5 microseconds per 84-ply game), verifying 20 games takes \~50 microseconds CPU, guaranteeing zero false positives.

## **5.3 Binary Move Storage Formats**

| Move Format | Storage Density | Bit Structure | Replay Speed | Chess960 Safe | 10M Games (840M Plies) | 1B Games (72B Plies) | Optimal Role |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Raw PGN SAN** | \~2–7 B/ply \+ headers | Variable ASCII text | Slow (SAN lexer \+ disambiguation) | Yes | 6.33 GiB raw / 1.58 GiB `.zst` | 577 GiB raw / 162 GiB `.zst` | Interchange/export only |
| **`moves2` (16-bit Fixed)** | **2.00 B/ply** (16 bits) | `from(6b) | to(6b) | promo(3-4b)`; king-\>rook castling | **Fastest** (\~30 ns/ply branchless; \~2.5 us/game) | Native | **1.56 GiB** | 134.1 GiB | **Primary store for Lumbra's Gigabase (\~11M games)** |
| **Scid `.sg4`/`.sg5`** | \~1.05 B/ply (\~8.4 bits) | 4b dynamic piece index \+ 4b offset (2B queen diag) | Fast (maintains 16-piece swap array) | Standard only | 841 MiB | 70.4 GiB | Legacy Scid desktop format |
| **Heuristic Move-Ordered Huffman / Arithmetic / ANS** | **0.46–0.55 B/ply** (3.7–4.5 bits) | Rank legal moves (promo/capture/PST) \-\> entropy-code index | Moderate (requires movegen per ply) | Yes | 441 MiB | **36.9 GiB** | Web-scale 1B+ game cold stores |

## **5.4 Frequency-Tiered Warm/Cold Index vs. Material Sharding**

### **Warm/Cold Split (Modeled on Lichess lila-openingexplorer v4)**

* **Warm Column Family (`positions`, freq \>= 2):** \~5%–12% of unique keys; keyed by 96-bit `PositionKey`. Stores continuation stats, inline Top-K notable games, and adaptive compressed posting list.  
* **Cold Column Family (`cold_positions`, freq \= 1):** Truncated 48-bit prefix \-\> 4-byte candidate GameID(s). Eliminates full 96-bit key and framing bloat for \~88%–95% of unique keys.  
* **Ribbon Filters (RocksDB):** \~7.0 bits/key vs. \~10.0 bits/key for Bloom filters (\~27%–30% RAM reduction at equivalent FPR; \~600 ns vs. \~500 ns lookup; 3x–4x higher offline build CPU amortized during SSTable creation). Pin index and filter blocks in RAM; disable `O_DIRECT` so OS page cache retains compressed zstd/lz4 SST blocks.

### **Material-Based Sharding (Modeled on DiscoChess Stockpile)**

* Partitions sorted zstd-compressed FEN SSTables by a 19-bit material signature (3 bits each for W/B Queens, Rooks, Minors \[B+N\], \+ 1 bit side to move).  
* Across 873,418 positions in 10,268 Carlsen games, material changed only once every 8.7 positions, producing a 93.42% LRU-100 shard cache hit rate (\~100 us cached lookup) vs. 2.00% for hash sharding.  
* **Skew Caveat:** Top 100 shards hold 98.6% of all data (largest shard 2.8 GB / 18M records on 342M positions).  
* **Hybrid Design Choice:** Use 96-bit/48-bit Warm/Cold RocksDB for the Historical Game Index (uniform random-access latency across arbitrary FENs). For the 418.7M Lichess Evaluations Cache, either material-sharded SSTables (excelling during sequential tree search where material rarely changes) or RocksDB with Ribbon filters (for uniform cold-start random lookups) is viable; the Implementation Plan supports RocksDB for uniform backend API predictability with optional material-sharded LRU caching for sequential search workers.

## **5.5 Historical Realism Scoring, Pre-1970 Rating Gap, and Impact-Ordered Postings**

* **Pre-1970 Elo Gap:** FIDE adopted the Elo rating system in 1970 (first list Dec 1970 / 1971). Filtering by `Elo >= 2400` deletes five centuries of classical master play (1475–1970) where Elo tags are missing or zero.  
* **Static Realism & Historical Quality Score `Q(g)` in \[0, 1000\]:**  
  `Q(g) = w1 * S_strength(g) + w2 * S_format(g) + w3 * S_completeness(g) + w4 * S_annotation(g)`  
  * `S_strength`: Mean/minimum FIDE Elo when present; falls back for pre-1971 games to curated historical master lexicon, landmark tournament whitelist (World Championships, Candidates, Olympiads), or retroactive historical estimates (Chessmetrics).  
  * `S_format`: Ranks OTB Classical \> OTB Rapid \> Correspondence \> Online Classical/Rapid \> Blitz; excludes/penalizes bullet (\<=2 min), engine matches, and `[SetUp "1"]` puzzle fragments.  
  * `S_completeness`: Down-weights premature draws (\<15 plies) and time-scramble flag-fests (`[%clk]` \< 15s).  
  * `S_annotation`: Bonus for human grandmaster commentary or analytical variations.  
* **Impact-Ordered GameID Assignment:** Sort the entire curated corpus by descending `Q(g)` before assigning sequential 32-bit GameIDs (`0 .. G-1`). Ascending posting lists then place highest-quality games physically first, enabling O(K) early termination without decompressing millions of opening postings. Store a 4-byte `first_played_game_id` in Warm headers for O(1) earliest historical precedent discovery.  
* **Adaptive Posting Compression (based on [UCSD 21-Algorithm Study](https://dbucsd.github.io/paperpdfs/2017_2.pdf)):**  
  * `f = 1`: Route to `cold_positions` (48-bit prefix \+ 4B GameID).  
  * `2 <= f <= 128`: Inline delta-encoded VByte (avoids block bit-unpacking overhead).  
  * `128 < f < 50,000`: SIMD-BP128\* or SIMDPforDelta\* (top-two sparse space efficiency; fastest under Zipfian skew).  
  * `f >= 50,000`: Roaring Bitmap (fastest dense set intersections across all 21 tested codecs).  
* **In-RAM Roaring Metadata Bitmaps:** At 10M games, 1 uncompressed bitset \= 1.19 MiB; 40 coarse filter bitmaps occupy \~10–20 MiB compressed (47.7 MiB upper bound). SIMD bitwise AND of two dense 10M bitmaps takes \~78 us; probing 100 sparse postings takes \~3 us.  
* **Progressive Structural Fallback Ladder (on Zero Exact Matches):**  
  1. `BOARD_ONLY` (relax castling and en passant).  
  2. Vertical Color-Reversal (`flip_color_fen`).  
  3. 16-Pawn Bitboard Skeleton Hash (optionally ignoring a/h flank pawns) and Scid-style `HomePawnData` (8B) \+ `FinalMatSig` (24b) signature pruning.

## **5.6 Quantitative Sizing & Architecture Benchmarks**

| Architecture | Tier 1: 10M Master Games (840M Plies, 600M Unique — matches Lumbra's Gigabase scale) | Tier 2: 1B Online Games (72B Plies, 46.8B Unique) |
| :---- | :---- | :---- |
| **Arch A: Full Inverted Index** (All plies 96-bit RocksDB \+ entropy moves) | Disk: **12.00 GiB** · Pinned RAM: **725.2 MiB** · NVMe Latency: **\<1 ms** | Disk: 951.8 GiB · Pinned RAM: 55.57 GiB · NVMe Latency: \<1 ms |
| **Arch B1: Warm/Cold Split** (96-bit Warm \+ 48-bit Cold \+ replay verify) | Disk: **6.80 GiB** (7.41 GiB w/ `moves2`) · Pinned RAM: **69.6 MiB** · NVMe Latency: **\<1 ms** | Disk: 575.3 GiB · Pinned RAM: 8.91 GiB · NVMe Latency: \<1 ms |
| **Arch B2: Warm Index \+ Pruned Scan** (96-bit Warm \+ 56B sigs \+ `moves2`) | Disk: **3.21 GiB** · Hot RAM: **574.0 MiB** · Latency: **\<1 ms (warm) / 97.0 ms (cold; 630 ms worst, 16 cores)** | Disk: 327.4 GiB · Hot RAM: 58.95 GiB · Latency: \<1 ms (warm) / 4,904 ms (cold) |
| **Arch C: Pure Accelerated Scan** (0B position idx \+ 56B sigs \+ `moves2`) | Disk: **2.09 GiB** · Ideal Cache: 2.09 GiB · Latency: 97 ms pruned / 2,100 ms unpruned | Disk: 186.3 GiB · Latency: 4,904 ms pruned / 90,000 ms unpruned |

### **Ingestion Throughput Benchmarks**

* Rust `shakmaty` streaming `.pgn.zst` (single-core Apple M1): 44,000–46,000 games/s (\~10 MB constant RAM; 11.6M games in 4.3 minutes) vs. `python-chess` (\~25 minutes and 4 GB RAM per 1M games).  
* Rust `gigachess-rs` byte-level SAN lexer: 3.03M plies/s single-core import; 213M plies/s (1.41M games/s) multi-threaded Rayon batch replay.

# **6\. Theoretical Framework for Certainty Metrics and Meta-Analysis**

Because FEN-to-PGN inference is underdetermined, returning a bare PGN without uncertainty quantification is scientifically misleading. The system defines Certainty across four orthogonal, mathematically auditable dimensions:

* **1\. Posterior Dominance (`C_dom`):**  
  Ratio of top trajectory posterior probability to total probability mass of all surviving Top-K trajectories:  
  `C_dom = P(tau_1) / sum_{k=1..K} P(tau_k)`  
  Drops sharply when multiple competing move orders or plans share nearly identical likelihood.  
* **2\. Structural Uniqueness (`C_uniq`):**  
  Derived from the transposition DAG built during Zobrist Beam Search. Counts interchangeable move-order diamonds (pairs/blocks of moves `(a, b)` vs. `(b, a)` that reach identical intermediate Zobrist states within an expected-score tolerance `epsilon_E`). High diamond density lowers `C_uniq` and populates explicit `move_order_nuances` annotations.  
* **3\. Evaluation Stability Index (`C_stab`):**  
  Function of cumulative expected-score drop `sum(delta_E)` and maximum single-ply drop `max(delta_E)` relative to the assumed skill tier. A path requiring an unexplained blunder (e.g., `delta_E > 0.25`) to reach `FEN_ending` flags low rational stability unless `FEN_ending` itself exhibits a forced evaluation shift from `FEN_starting`.  
* **4\. Empirical & Oracle Grounding (`C_ground`):**  
  Measures what fraction of trajectory edges are supported by exact historical master games in Lumbra's Gigabase OTB (`1.0` for verified exact historical bridges) and what fraction of evaluations come from deep (`depth >= 25`) Lichess cache or live Stockfish 19 verification versus shallow filters.

## **Composite Certainty Score**

Weighted geometric or bounded linear combination of `(C_dom, C_uniq, C_stab, C_ground)` mapped to `[0.0, 1.0]`, always accompanied by its raw sub-components and plain-language assumption tags so no single scalar conceals move-order ambiguity.