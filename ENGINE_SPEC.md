# Chess 8 — Engine & Software Specification

Technical reference for developers, engine authors, and platform integrators building Chess 8 support (e.g., via Fairy-Stockfish).

## 1. Initial Board & FEN
Standard FEN is extended to represent the empty back ranks before setup begins:

    8/pppppppp/8/8/8/8/PPPPPPPP/8 w - - 0 1

## 2. Phase 0: Placement Mechanics (16 Ply)
- Treat placements as legal "drop" moves from an offboard reserve (1Q, 2R, 2N, 2B, 1K) onto an empty square on the player's back rank (Rank 1 for White, Rank 8 for Black).
- Enforce alternating turns (16 ply total).
- Enforce the opposite-color bishop constraint during placement.
- Suggested notation for placements:
  - White places King on e1: K@e1 (or Ke1)
  - Black places Rook on a8: R@a8 (or Ra8)
- After 16 placements, transition to standard chess move generation on **move 9**.

## 3. Post-Placement Castling Logic
In X-FEN / internal state, castling availability depends on the king's starting square and corner rook eligibility:
- d1/e1 (or d8/e8): eligible for both sides (king moves 2 squares, rook crosses).
- c1/f1 (or c8/f8): eligible for the adjacent corner side only (king moves 1 square, rook crosses).
- a1/b1/g1/h1 (or a8/b8/g8/h8): no castling rights.

## 4. Fairy-Stockfish variants.ini Pattern (Conceptual)

    [chess8]
    variantTemplate = chess
    startFen = 8/pppppppp/8/8/8/8/PPPPPPPP/8 w - - 0 1
    piecePlacementPhase = true
    placementRanks = 1, 8
    pieceCount = 8
    bishopColorConstraint = true
    castlingType = standard_or_flexible

## 5. Self-Play & Research Goals
Once a beta engine is running, priority experiments include:
- Measuring king-placement timing distribution (Brave vs. Bluff vs. Delay vs. K9).
- Evaluating whether White's first-move advantage disappears or reverses during setup.
- Identifying emergent rook/bishop/king structural archetypes across thousands of self-play games.
