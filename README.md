# tiny-checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/jembot21/tiny-checkers/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/jembot21/tiny-checkers/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

Deterministic English draughts engine for make.fun tiny-checkers-01-run-20261201.
Python standard library only. Run `python3 -P -s main.py` with
`MAKEFUN_ENV_URL` pointing to the competition environment. MIT licensed.

Bitboards, iterative PVS, bounded transposition table, capture quiescence,
and tapered material, positional and mobility evaluation. Fixed budgets:
20,000 nodes before ply 60, 10,000 before ply 120, then 5,000; forced moves
return immediately. The zlib/base85 payload is the complete engine.
