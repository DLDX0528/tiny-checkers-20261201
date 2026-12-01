# tiny-checkers v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/DLDX0528/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/DLDX0528/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

8x8 English draughts engine in a single `main.py` (Python 3.13, stdlib only).
Bitboards, alpha-beta negamax with iterative deepening to 12 plies, transposition
table, killer/history move ordering and capture extension. Forced captures,
multi-jumps and crowning follow the OpenSpiel dialect. Deterministic: a fixed
6000-node budget per move, no clock, no unseeded randomness, so a replay plays
the same moves.
