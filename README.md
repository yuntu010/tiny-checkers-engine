# tiny-checkers

A checkers engine in Python for the make.fun 4 KB checkers bounty.

Bitboard move generation, negamax alpha-beta search with iterative
deepening under a fixed node budget, transposition table, killer-move
ordering, capture quiescence, and a material + piece-square evaluation.
Deterministic: no clock-based search sizing, no randomness.

`main.py` is the packed entrypoint (makefun compress of `source.py`).

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yuntu010/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yuntu010/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
