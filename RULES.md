# Chess 8 — Canonical Rules

## Setup
- Pawns start on their normal squares (rank 2 for White, rank 7 for Black).
- Players alternate turns placing one back-rank piece at a time (1Q, 2R, 2B, 2N, 1K).
- **Bishops must be placed on opposite-colored squares.**
- After 8 placement turns each (16 ply total), the game begins. First normal move is **move 9**.

## King Placement
- The king may be placed on any back-rank square during setup.
- To preserve castling rights, it must start on `c1`, `d1`, `e1`, or `f1` (mirrored for Black).
- If the king starts on `a1`, `b1`, `g1`, or `h1` (mirrored for Black), castling is not permitted.

## Castling (General Rules)
Allowed only if: king and corner rook (`a1`/`h1` or `a8`/`h8`) have not moved, path between them is clear, and the king is not in, through, or into check.

## How Castling Works (Black mirrored)
- **King on `d1` or `e1`:** May castle either side; king moves **2 squares**, rook crosses over (*Queenside:* K → `c1`, R → `d1` | *Kingside:* K → `g1`, R → `f1`).
- **King on `f1`:** Kingside only; king moves **1 square** (K → `g1`, R → `f1`).
- **King on `c1`:** Queenside only; king moves **1 square** (K → `b1`, R → `c1`).
- **King on `a1`, `b1`, `g1`, or `h1`:** No castling permitted.

## Victory Conditions
Standard chess rules apply from move 9 onward.
