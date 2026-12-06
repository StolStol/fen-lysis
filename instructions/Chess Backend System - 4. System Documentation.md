# **Chess Backend System — 4\. System Documentation**

**Related Documents:** [1\. Central Core Document](https://docs.google.com/document/d/1lfImMmTgp0Q9XViPHsKKITX3YAKQm5yQ8G4UYc5SprA/edit) \| [2\. Compiled Research](https://docs.google.com/document/d/1EGrLjpj84y7VWjs4LAjowI-3JyV1s0sO3mJzvJeaIsU/edit) \| [3\. Implementation Plan](https://docs.google.com/document/d/15LHSjhaPdXd-5p4z1NoqGSyimvqp5ERKI3OX2TQdHKA/edit)  
\|---\|

# **1\. What This System Does**

This backend is an analytical engine designed to answer deep, delicate questions about chess. While its long-term goal is to support general chess understanding—such as comparing pawn structures, finding historical model games, and spotting critical turning points—its first core job solves a specific puzzle:**Given two snapshots of a chessboard—a starting position (`FEN_starting`) and an ending position (`FEN_ending`)—what is the most realistic chess game (`PGN`) that connects them, and how sure can we be about that answer?**

A single chessboard snapshot (a **FEN**) tells you where every piece stands right now, whose turn it is, and whether castling is still allowed. It does **not** tell you how the pieces got there. In chess, many different move sequences can land on the exact same board position. The backend acts like a chess detective: it combines real tournament history, pre-computed engine knowledge, and a live world-class chess engine to reconstruct the most realistic path and clearly report any remaining doubt.

# **2\. The Three Brains Inside the System**

To solve this problem quickly and accurately, the backend combines three specialized components:

## **1\. The Historical Library (Lumbra's Gigabase OTB)**

The system starts with over 11 million real over-the-board (OTB) tournament games from Lumbra's Gigabase. Instead of reading raw text files slowly during every search, the system converts these games into a fast, compact binary library beforehand.

* **Smart Ranking:** Games are ranked by historical quality before storage, so high-level classical games appear at the very top of search results.  
* **Respecting Chess History:** Because official FIDE Elo ratings only began in 1970, the system does not blindly filter out games without a numeric rating. Classical games by legends such as Morphy, Capablanca, Alekhine, and Tal are recognized and ranked alongside modern grandmasters.

## **2\. The Pre-Computed Memory Bank (Lichess Evaluations)**

Analyzing millions of candidate moves from scratch with a chess engine is slow. The backend therefore indexes the **Lichess Evaluations dataset**, containing **418,731,891 chess positions** already evaluated by Stockfish. When the system inspects a common or semi-common board state, it can pull its evaluation in less than a millisecond instead of waiting for a live engine calculation.

## **3\. The Live Grandmaster Engine (Stockfish 19\)**

Whenever the search encounters a rare, uncached, or tactically sharp position—and whenever it performs a final quality check on the winning game progression—it consults a live pool of Stockfish 19 engines. Stockfish evaluates not just a raw score, but realistic Win, Draw, and Loss (WDL) probabilities.

# **3\. Step-by-Step: What Happens Behind the Scenes?**

When you send `FEN_starting` and `FEN_ending` to the backend, the system follows six clear steps:

## **Step 1: Cleaning Up the Board Snapshots**

Chess websites and board editors often format FEN strings slightly differently. Before searching, the system standardizes both snapshots:

* It ignores the move-number counters (because two games can reach the exact same position on move 9 or move 11).  
* It removes impossible castling flags (for example, if a king has already moved).  
* It follows strict FIDE rules for **en passant**—keeping an en passant square only if an enemy pawn can legally capture there without exposing its own king to check.  
* Any cleanup it performs is recorded transparently in the final report.

## **Step 2: Checking Chess History First**

Before inventing moves, the system asks: *"Did real players already play from this starting position to this ending position?"*

* It looks up both positions in its fast index of Lumbra's Gigabase.  
* If one or more historical games contain both positions in the right order, the system replays those games in microseconds to verify an exact match.  
* Verified historical bridges become gold-standard answers immediately. Even if no single game connects both positions, historical move frequencies from the starting board guide the search toward natural human moves.

## **Step 3: Checking the Laws of Chess Physics**

Before exploring moves, a fast rule checker tests whether getting from `FEN_starting` to `FEN_ending` is physically possible:

* Pawns can never move backward and can never reappear once captured.  
* Extra queens or knights can only appear if enough pawns disappeared to promote.  
* If a pawn changed files (for example, moved from the d-file to the e-file), an enemy piece must have been available to capture.  
* Castling rights lost earlier can never be regained later.

If two snapshots violate these laws, the system immediately stops and explains why the transition is impossible rather than wasting time searching. During the search, these same rules act as guardrails, instantly trimming away dead-end moves that make the target board unreachable.

## **Step 4: Choosing Realistic Moves ("Evaluation Stability")**

The core idea of the system is that rational players try to win—they choose moves that keep their position strong and avoid throwing away winning chances.

However, the system handles this carefully for two important reasons:

1. **Real players are not 100% engine-perfect:** If the backend only allowed Stockfish's \#1 best move on every turn, it would fail to find any solution whenever a player made even a tiny inaccuracy. Instead, the system treats slight inaccuracies as possible (with smaller probability) and large blunders as very unlikely—unless a blunder is mathematically required to reach `FEN_ending`.  
2. **Winning probability matters more than raw pawn counts:** Dropping from \+8.00 pawns to \+6.00 pawns barely changes who is winning, whereas dropping from \+1.00 to \-1.00 flips the game completely. The system therefore measures stability using **Expected Score** (Win% \+ half of Draw%) rather than raw centipawns alone.

Using these rules, the primary search engine (**Beam Search**) walks forward move by move, keeping only the most realistic and structurally viable branches alive until it reaches `FEN_ending`. When the gap between positions is very wide, an optional exploratory solver (Quality-Diversity Search) can also splice valid move sequences together to uncover contrasting explanations—such as a razor-sharp grandmaster line versus a practical club-level sequence.

## **Step 5: Tracking Move-Order Swaps (Transpositions)**

In chess, you can often play two quiet moves in either order—for example, developing a knight before pushing a pawn, or pushing the pawn first and developing the knight second—and land on the exact same board.

Instead of throwing away duplicate board states during search, the backend keeps track of the best distinct paths reaching each intermediate board. This lets it automatically spot move-order diamonds: stretches of the game where swapping the move order produces the exact same board with virtually identical evaluation stability.

## **Step 6: Final Verification and Report Generation**

Once the top candidate PGNs reach `FEN_ending`, the system runs a clean, uniform check with live Stockfish 19 along the entire reconstructed game, calculates the certainty metrics, and packages the final response.

# **4\. Understanding the Output: PGN and Meta-Analysis**

Every successful request returns two main parts:

1. **The PGN (`primary_pgn` and optional `alternative_pgns`):** Standard chess notation you can paste into any chess viewer or study tool. If `FEN_starting` is not the normal opening board, standard `[SetUp "1"]` and `[FEN "..."]` tags are included automatically.  
2. **The Meta-Analysis (`meta_analysis`):** A transparent scorecard explaining *why* the system chose this PGN and *how much you should trust it*.

## **Reading the Certainty Metric**

The **Certainty Score** runs from `0.00` to `1.00` and is grouped into four tiers:

| Certainty Tier | Score Range | What It Means in Plain Terms |
| :---- | :---- | :---- |
| **HIGH** | 0.80 – 1.00 | One move sequence clearly dominates—often backed directly by real master games or forced tactical logic with minimal move-order ambiguity. |
| **MEDIUM** | 0.55 – 0.79 | A strong, realistic progression was found, but minor move-order swaps or slightly different plausible continuations exist. |
| **LOW** | 0.30 – 0.54 | Multiple distinct paths reach the ending board with similar plausibility, or the path required noticeable inaccuracies to bridge the gap. |
| **AMBIGUOUS** | 0.00 – 0.29 | The gap is wide or heavily underdetermined; treat the PGN as one plausible reconstruction among several competing stories. |

To prevent a single number from hiding important details, the meta-analysis breaks certainty into four transparent parts:

* **Dominance:** How much more likely the \#1 PGN is compared to runner-up paths.  
* **Structural Uniqueness:** Whether many interchangeable move orders reach the same milestones.  
* **Evaluation Stability:** How smoothly the Stockfish expected score held together along the path (without unnecessary blunders).  
* **Historical Grounding:** How much of the path appears in real OTB games from Lumbra's Gigabase.

## **Reading Move-Order Nuances and Assumptions**

* **Move-Order Nuances:** Lists exact move ranges where alternative orders are equally valid (for example: *"Moves 4–5: `4. Nf3 e6 5. c4` and `4. c4 e6 5. Nf3` transpose to the same position with \<1% expected-score difference; both occur frequently in master OTB play"*).  
* **Underlying Assumptions:** Clearly discloses the assumed playing strength (e.g., master-level vs. club-level), whether any FEN tags were cleaned up, how many positions came from the Lichess memory bank versus live Stockfish 19, and whether a suboptimal move was forced by the ending board.

# **5\. Honest Limits: What the System Can and Cannot Do**

* **Long Unanchored Gaps Are Hard:** Chess has roughly 10^120 possible game paths. Bridging a 3-to-12-move gap (or a gap anchored by historical master theory) is fast and highly reliable. Jumping directly from move 1 to an obscure move-30 middlegame with no intermediate snapshots can exceed search limits or yield low certainty. Providing intermediate waypoint FENs dramatically improves speed and accuracy.  
* **Multiple Answers Can Be Equally True:** When two move orders are genuinely interchangeable, no algorithm can know with 100% certainty which one was played without outside evidence. The system handles this honestly by reporting low uniqueness and annotating the alternative move orders.  
* **Database Boundaries:** Lumbra's Gigabase OTB `.si4` focuses on stronger over-the-board play (games where both players were rated 1–1799 were excluded due to format size limits). Amateur-only opening habits may therefore rely more heavily on live engine synthesis than historical lookup.  
* **Garbage-In Detection:** If a FEN was entered manually or scanned from a photo with a missing pawn or illegal check, the system's Step-3 rule checker will catch structural impossibilities rather than silently fabricating an illegal game.

# **6\. Quick Glossary**

* **FEN (Forsyth–Edwards Notation):** A single-line text code capturing one frozen snapshot of a chessboard.  
* **PGN (Portable Game Notation):** The standard text format for recording a sequence of chess moves and game headers.  
* **Transposition:** Reaching the exact same board position through two different move orders.  
* **WDL / Expected Score:** Converting a chess engine's score into Win, Draw, and Loss probabilities (`Expected Score = Win% + 0.5 x Draw%`) so move quality reflects real game outcomes.  
* **Retrograde Check:** Working backward from the ending board using chess rules (like pawn capture limits and castling rules) to rule out impossible paths early.  
* **Zobrist Fingerprint:** A fast mathematical ID number for a chessboard that lets the system detect identical positions in nanoseconds.  
* **Beam Search:** A smart search method that advances move by move while keeping only the top most promising candidate paths alive at each step.  
* **Quality-Diversity Search:** An exploratory search method that deliberately finds multiple *different* kinds of good solutions (for example, a grandmaster path and an amateur path) instead of collapsing onto just one.

