# Tiny Checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/stellamakefun/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/stellamakefun/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A compact checkers engine for the make.fun tiny-checkers bounty. `main.py`
(3,593 bytes, Python 3.13, standard library only) plays through the
competition env: alpha-beta search with iterative deepening under a fixed
60,000-node budget, a transposition table, killer/history move ordering,
late-move reductions and quiescence search. Evaluation is material (man 100,
king 130) plus piece-square terms and an endgame trade term; the 40-ply
no-capture rule is treated as a draw. Fully deterministic: no clock, no
randomness, no network.
