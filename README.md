# Tiny Checkers Engine (4 KB of Python)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/816624/checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/816624/checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Entry for the make.fun bounty
[The strongest checkers engine in 4 KB of Python, 1 December 2026](https://make.fun/bounty/tiny-checkers-01-run-20261201)
($250, 10 places paid; ends 8 December 2026, 12:00 CST).

## What this is

A self-written checkers (English draughts) engine in one Python file,
standard library only, packed to 3,852 bytes. It plays through the
competition's HTTP environment. `engine.py` is the readable source;
`main.py` is the same source packed by the kit's `makefun compress` (LZMA).

## Score (official scorer, local trial-0)

| Engine | Elo | W / D / L | Live wall |
|---|---|---|---|
| This entry (NB=6000) | **1244** | 3 / 16 / 5 | 266 s (limit 360 s) |
| Same engine, NB=4000 | 1187 | 6 / 10 / 8 | 172 s |
| Hand-tuned PST baseline, NB=4000 | 1154 | 5 / 14 / 5 | 199 s |

Replay determinism: ok (0 nondeterministic moves). It holds its own
against depth-8 and draws most games against nodes-32k on the house ladder.

## How it works

- Bitboard move generation (jumps first, forced captures, multi-jumps),
  verified against a brute-force generator on 4,000 random positions
  (0 mismatches); perft(3) = 302 from the start.
- Alpha-beta with PVS and LMR for quiet moves, a transposition table keyed
  by a single packed integer, killer moves and history heuristics.
- Iterative deepening under a fixed node budget (NB=6000 nodes per move),
  so the search is fully deterministic — no clock, no randomness.
- Incremental evaluation: material plus a piece-square table, updated move
  by move. The table was distilled by ridge regression from 8,000 search
  scores of this same engine (+33 Elo over the hand-tuned table at NB=4000).
- Deterministic: it never reads the clock, random numbers or environment
  variables (other than the game URL the harness provides).
- Safety: if the environment ever rejects a move, it retries the
  environment's own legal moves in order before resigning.

## Run it

```sh
python3.13 main.py
# plays through $MAKEFUN_ENV_URL (set by the harness)
```

## Files

- `main.py` — the entrypoint (kit-compressed, 3,852 bytes, limit 4,096).
- `engine.py` — the readable source (not committed; sent beside the
  transcripts by `makefun bundle`).
- `LICENSE` — MIT.
