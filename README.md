# tiny-checkers-makefun-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/JutsuKaiseN/tiny-checkers-makefun-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/JutsuKaiseN/tiny-checkers-makefun-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4KB Python checkers engine (alpha-beta search) for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC. `main.py` is the whole engine (compressed with the kit's `makefun compress`). `engine_min.py` is the readable source it was packed from: a mailbox alpha-beta search with a transposition table, killer moves, history heuristic, PVS, LMR and capture extensions, searching to a fixed node budget (never a clock), with an evaluation of material (king 200), piece-square terms, a trade term and mobility. Local trial-0: 4W 15D 5L, Elo about 1150-1222.

## Run it

```sh
python3 main.py
```

(The trial environment serves games at MAKEFUN_ENV_URL; the engine plays through it.)

---

<sub>Entered on [make.fun](https://make.fun/?ref=b04qsm9k&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
