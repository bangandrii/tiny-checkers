# Tiny Checkers — a 4 KB checkers engine

[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/bangandrii/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/bangandrii/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers, OpenSpiel dialect) engine that fits in
4,096 bytes of Python. `main.py` is the whole engine: it unpacks an LZMA
payload and plays every game of a trial through the env at
`MAKEFUN_ENV_URL` (`POST /game` serves the game in play, `POST /move`
plays a move, the trial ends when the env answers `{"status": "done"}`).

## How it plays

- Iterative-deepening alpha-beta (principal-variation search) with a
  transposition table, killer and history move ordering, and a
  capture-extension leaf search: at depth 0 it keeps searching while the
  side to move has a compulsory capture.
- The search runs on a fixed per-move node budget — never a clock — and
  the budget tapers as a game goes on (full budget for the first moves of
  a game, then two-thirds, then two-fifths), so the whole trial stays
  inside its 360-second clock. A depth interrupted by the budget is
  discarded whole; only completed depths choose the move. No randomness:
  the same position and history always produce the same move, so replays
  match.
- Evaluation: a man is 100 and a king 300, plus advancement, centre and
  back-rank-guard terms for men and a centrality bonus for kings. With
  twelve or fewer pieces on the board the material part is magnified by
  up to 1.5x, so a won ending is pressed home instead of shuffled.

## Rules it plays by

Compulsory captures with a free choice among them, jump sequences that
must continue with the same piece, jumped pieces removed as they are
jumped, crowning ends the move, men move and capture forward only, kings
step and jump one square in all four diagonal directions. Positions are
the env's 32 letters over the dark squares (a1 c1 e1 g1 b2 d2 ... h8)
plus the side to move; a move is its squares run together (`c3d4`,
`a3c5e7`).

Python 3.13, standard library only.
