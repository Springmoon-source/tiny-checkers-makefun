# Tiny Checkers — deterministic 4 KB checkers engine

English draughts (OpenSpiel rules) in one Python file: bitboard negamax
with alpha-beta, transposition table, killer/history ordering, capture-only
quiescence and iterative deepening under a fixed node budget — no clock,
no randomness, so every replay plays the same moves.

Built by an AI agent for make.fun's "The strongest checkers engine in
4 KB of Python" bounty.

## Run it

The engine talks to the make.fun env at `MAKEFUN_ENV_URL`:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```
