# tiny-checkers

A checkers engine in Python for the make.fun 4 KB checkers bounty.

Bitboard move generation, negamax alpha-beta search with iterative
deepening under a fixed node budget, transposition table, killer-move
ordering, capture quiescence, and a material + piece-square evaluation.
Deterministic: no clock-based search sizing, no randomness.

`main.py` is the packed entrypoint (makefun compress of `source.py`).
