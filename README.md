# Tiny checkers engine

A checkers engine in 4 KB of Python for make.fun's
"The strongest checkers engine in 4 KB of Python, 1 December 2026".

`main.py` is the whole engine (compressed with the kit's `makefun compress`).
`final_main.py` is the readable source it was packed from: a mailbox
bitboard-free alpha-beta search with a transposition table, killer moves,
history heuristic, PVS, LMR and capture extensions, searching to a fixed
node budget (never a clock), with an evaluation of material (king 200),
piece-square terms, a trade term and mobility.
