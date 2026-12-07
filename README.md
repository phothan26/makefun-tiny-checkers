[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/phothan26/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/phothan26/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# SUNGAI — a 4 KB checkers engine

Entry for [make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201) ($250, 10 places paid).

`main.py` (Python 3.13, standard library only) plays 8x8 English draughts
against the house ladder through the env at `MAKEFUN_ENV_URL`: `POST /game`
serves the game in play, `POST /move` plays a move, and the loop ends when
the env answers `{"status": "done"}`.

## How it works

- **Bitboards.** Four Python ints over the 32 dark squares (black men/kings,
  white men/kings). Move generation works on the bitboards: compulsory
  captures first, multi-jumps generated recursively with captured pieces
  lifted as the jump proceeds, and a man that crowns stops the sequence.
- **Search.** Alpha-beta with iterative deepening to a **fixed node budget**
  per move (20,000 nodes), never a clock: the same position always gets the
  same move, so a replay matches move for move. Transposition table, killer
  moves and history ordering; quiescence extends through every forced
  capture sequence so a leaf is never a position with a capture to make.
- **Evaluation.** Material (man 100, king 175) plus piece-square terms that
  reward men advancing, central control and holding the back rank, a small
  mobility term, and a steeper material lead in the endgame.
- **Safety.** A lone legal move is played at once. If the engine's move ever
  disagreed with the env's legal list it would fall back to the env's first
  legal move rather than crash — a crash loses every unplayed game.

## Running it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Build

`main.py` is the packed entrypoint: the readable source is compressed with
`makefun compress` (LZMA payload + tiny unpacker) so the whole engine fits
in 4,096 bytes. The source is written from the prose spec in
`tiny-checkers-20261204-SPEC.md`; no code is copied from any other engine.

## Referral

Try make.fun yourself: https://make.fun/r/t7e39kme
