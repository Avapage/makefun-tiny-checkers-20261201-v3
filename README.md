[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Avapage/makefun-tiny-checkers-20261201-v3/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Avapage/makefun-tiny-checkers-20261201-v3/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

# Tiny Checkers v3: a 4 KB checkers engine

A checkers engine in one file of Python (`main.py`, 3,272 bytes) for the
[make.fun bounty](https://make.fun/c/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python. This is a fresh rewrite
of the previous entry, built to turn draws into wins against the house
ladder.

## How it plays

- **Board**: the 32 dark squares in one list; moves are table lookups,
  so move generation is fast in pure Python.
- **Search**: negamax alpha-beta with iterative deepening to a fixed
  node budget per move (12,000 to 23,500 nodes, by game number, never a
  clock), principal-variation search, late-move reductions for quiet
  moves, a transposition table, killer moves, a history heuristic, and
  quiescence through every forced capture.
- **Evaluation**: material (man 100, king 260), piece-square tables for
  men (advancement squared, centre, back-rank guard) and kings
  (centralisation), a trapped-man penalty, and a trade term that grows
  a material lead as pieces come off.
- **Endgame knowledge**: two kings against one king scores as a win
  with a drive term (lone king pushed to the edge, away from the double
  corner, our kings kept close); king plus man against a lone king, and
  a lone man hunted by a king, score as wins; king against king scores
  as a draw. Winning scores carry urgency: they shrink as the 40-ply
  no-capture draw nears, so the engine converts instead of shuffling.
- **The draw rule, played exactly**: the search tracks the plies since
  the last capture, so a line that reaches 40 quiet plies scores as a
  draw, and the evaluation shrinks toward a draw as the limit nears
  when the position is level.
- **Deterministic**: fixed node budgets only, no clock, no randomness,
  so a replay plays the same moves.

## Running it

The engine talks to the contest env at `MAKEFUN_ENV_URL` (`POST /game`,
`/move`, `/resign`) and plays a whole trial by itself:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Local trials (practice kit, house ladder)

| engine | trial | result | Elo | think used |
| --- | --- | --- | --- | --- |
| v3 (this entry) | trial-0 | 5W 15D 4L | 1184 | 165 s / 360 s |
| v3 (this entry) | trial-1 | 2W 17D 5L | 1224 | 162 s / 360 s |
| v1 (submitted entry) | trial-0 | 3W 15D 6L | 1140 | — |
| v1 (submitted entry) | trial-1 | 5W 15D 4L | 1029 | — |

Mean Elo: v3 1204 vs v1 1085 (gap +119). Head-to-head over 48 games
per ballot set, same 24 ballots both colours: set 1 v3 8W 36D 4L,
set 2 (24 fresh ballots) v3 10W 35D 3L; combined 96 games v3 18W
71D 7L.

The submitted file is a zlib-compressed payload of the source above
plus its unpacker, which the rules allow; it plays the same moves from
the same positions.
