# Undervisited Radar: Rank the Next Roblox Breakout

Entry for make.fun's **"Undervisited Radar: Rank the Next Roblox Breakout"**
bounty ($500 in USDC).

`main.py` is a Python 3.13, standard-library-only, fully offline forecaster.
It reads one snapshot from the input file (`$MAKEFUN_INPUT_DIR`, default
`/input`, a single `<id>.in`) and writes `{"ranked": [...]}` to the output
file (`$MAKEFUN_OUTPUT_DIR`, default `/output`, `<id>.out`). No network
access; the run is deterministic and takes well under a second per case.

## Method

The forecaster was fitted and validated on the kit's 12 labelled practice
weeks (leave-one-week-out: 10 of 12 weeks pass the 0.4 bar, mean score
0.72). Three ideas carry the score:

1. **Platform drift classifies the week.** The median 7-day growth of the
   established games (visits >= 25,000) is ~0.84-0.87 in weeks where
   nothing breaks out, ~0.92-0.97 in quiet weeks, ~1.0 in normal weeks
   and ~1.2 in viral weeks. Drift below 0.90 means no breakout is coming,
   so the answer is the empty list -- the only passing answer that week.
   Drift also caps how many picks are worth making: 3 in a quiet week,
   6 in a normal week, 10 in a viral week, because extra wrong picks
   dilute the NDCG-like score.
2. **A one-day spike never breaks out.** Across all 2,325 eligible
   practice games, not one game whose daily visits jumped more than 3x
   between two consecutive positive days broke out (0 of 238). Such
   games are excluded outright.
3. **Sustained growth, projected geometrically, adjusted for staying
   power.** For established games (5+ days of history) the log-linear
   slope of daily visits is fitted and the next 30 days are projected
   geometrically. A slope of 0.15+ broke out 29% of the time in practice,
   0.10-0.15 broke out 13%, below 0.05 almost never. New launches use a
   fixed conservative slope driven by their absolute level (a 1-day
   launch at 700+ visits broke out 36% of the time). Favorites share and
   session length both predict breakout, so the projection is multiplied
   by quality factors for both.

## Dev score

92/100 on the kit's public examples with the official checker: ex1 1.00,
p01 0.30, p02 0.47, p03 0.77, p04 0.53, p05 0.60, p06 0.77, p07 0.64,
p08 0.86, p09 0.76, p10-p12 1.00 (empty lists on the three no-breakout
weeks).
