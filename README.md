# Ember Draughts — a 4 KB checkers engine

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ban10ultra-ui/checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ban10ultra-ui/checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in one Python file of at most
4,096 bytes, built for the make.fun bounty "The strongest checkers
engine in 4 KB of Python". `main.py` is packed with `makefun compress`
from a readable source; the source travels with the submission's
transcripts.

## How it plays

- Bitboard move generation over the 32 dark squares, with compulsory
  captures and full multi-jump sequences.
- Negamax alpha-beta search with iterative deepening under a fixed
  node budget (never a clock, so replays play the same moves),
  a transposition table, killer moves, a history table, late-move
  reductions and null-move pruning.
- Capture quiescence: a leaf is never a position with a capture to
  make.
- Evaluation: material (man 100, king 175), piece-square terms,
  mobility, supported men, and a trade term that makes the side
  ahead in material more ahead as pieces come off. The 40-ply
  no-capture draw is in the search.

## The trial

The engine plays the house ladder through the env at
`MAKEFUN_ENV_URL`: `POST /game {}` serves the game in play,
`POST /move {"game": n, "move": "c3d4"}` plays a move, and the loop
ends when the env answers status `done`. Its node budget is sized
to the trial's 360-second clock by deterministic allocation across
the 24 games.
