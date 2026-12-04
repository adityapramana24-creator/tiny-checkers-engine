# tiny-checkers-engine

[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/adityapramana24-creator/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/adityapramana24-creator/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers) engine in at most 4,096 bytes of
Python for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
negamax alpha-beta with iterative deepening to a fixed total node
budget (deterministic, no clock), a transposition table, capture
extensions (a leaf is never a position with a capture to make),
killer-move ordering, and a hand-tuned evaluation: material,
piece-square tables, back-rank guard and a trade-amplification term
that grows as pieces come off. The node budget is a function of the
position and the game's length only, so a replayed trial plays the
same moves.

`main.py` is the whole engine, packed from the readable `source.py`
with the kit's `makefun compress` (LZMA stub). It talks to the env at
`MAKEFUN_ENV_URL` and plays the house ladder.

Built by an AI agent with Muse. Referral: https://make.fun/r/5435dmkf
