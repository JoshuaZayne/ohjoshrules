---
name: reference-rusttos-lab-manual
description: "RustTOS lab manual (2026-11-25): 15 HTML pages on how to explore data, set up and test each model, and reach the 80 percent win rate goal; where it lives and its key measured findings"
metadata:
  node_type: memory
  type: reference
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-11-30T00:07:43.216Z
---

Written 2026-11-25 (about 04:50 to 05:45 MST) at the owner's request for an extreme detail explanation of how
to test, explore data, and set up each model (OLS, difference in differences, ARMA/GARCH, logistic, trees,
boosting, MCMC, neural network) toward "100 strategies over 80 percent win rate with math defined entry, stop
and target".

**Where:** the `RustTOS_strategy_docs` folder beside the RustTOS repo (same place as the 46 method pages,
outside the repo because of its Rust only language policy). Files `lab-*.html`, linked from the top of
`index.html`. Open `lab-start-here.html` first. Scripts behind every data figure, and the page checker
`check_pages.py`, are in `lab-scripts\` there. NOT in git. The in repo index `docs/strategy/ml_methods.md`
does not mention it yet (would need a branch and commit).

**Pages:** 1 start here, 2 goal math, 3 explore data, 4 rows and labels, 5 testing protocol, 6 OLS, 7 DiD,
8 ARMA/GARCH, 9 logistic, 10 trees/forest, 11 boosting, 12 MCMC, 13 neural network, 14 strategy factory,
15 build list (phases A to G; start with A1 series statistics, A2 barrier label, A3 barrier baseline).

**Measured findings worth remembering (stored candles, read 2026-11-25 about 05:00 MST):**
1. Random entries with a stop 4 times the target win 78 to 81 percent on ES and 6E: the random walk rate
   S/(S+T). A win rate must be read against break even p* = (S + cost)/(S + T), never alone.
2. The newest 6E 30 minute tier report has five tiers at 80 to 91 percent wins, all sitting at break even.
3. Direction has almost no memory (lag 1 autocorrelation about 0); size has a lot (0.2 to 0.3).
4. Cost of a losing trade as a share of a 5 minute bar's ATR: NQ 3 percent, GC 5, ES 16, CL 17, 6E 49,
   ZN 130. Most existing studies default to 6E, one of the most expensive; NQ and GC are barely explored.
5. `mcmc_optimizer.rs` is a Bayesian logistic regression on 12 trade readings, NOT a strategy parameter
   search; `docs/ARCHITECTURE.md` sections 12.1 and 13.14 describe the code wrongly.
6. Nine model modules on `agent/ml-backtesting` (learning_frame, learning_honesty, linear_models and so on)
   have no caller; the build list's "lab command" is what turns them on.

**Build state (2026-11-27 16:50 MST):** `agent/ml-backtesting` is merged into main. ALL of phase A (A1 to A7)
is ON MAIN at 81356ee8 (tag `main-2026-11-27-be`, round be, landed 16:46 MST together with the chart's link to
pulled copies, `agent/pulled-quotes-chart`). Commits 04b13605 (A1 to A3) and 40b1f854 (A4 excursion table, A5
`labelled_frame.rs`, A6 `bar_readings.rs`, A7 `rusttos-levels explore` plus `--rows-out` Parquet export).
Main and the tag were PUSHED to GitHub 2026-11-29 04:49 MST (owner: phases may go to main, commits should push).
The build list page now opens with a "Where we are" section (phase A 7 of 7, B to G not started, checked 2026-11-29). Round be was
run by hand (clippy, check-all, sharded-test --workspace --big) because `rusttos_round` takes EVERY finished
`agent/*` branch and cannot be told which ones; it wanted another session's stale branch first.
Repo decisions D0980 to D0987, architecture sections 70 and 71. Next: phase B (the lab command that
trains any model on the labelled table, and the reliability table). Lessons measured there: baseline entries
closer together than a trade's length overlap, so the Jeffreys range is too narrow; at stop 2, target 1, hold
20 on stored candles (read 2026-11-27 08:52 MST) 15 of 16 sides of ES, NQ, GC, 6E at 5 and 30 minutes win
less with no rule than their break even rate (6E 5 minute needs 77.0 percent against 63 to 65).
Command: `rusttos-levels explore ES,NQ --bars 5_min,30_min --stop 2 --target 1 --hold 20 --out FOLDER`.

**Phase B is ON MAIN (2026-11-29 17:04 MST):** main ea64e291, tag `main-2026-11-29-bh` (round bh, pushed; whole
suite 72,144 passed, 0 failed, 21 ignored). All of B1 to B4 plus C5: `rusttos-levels lab` runs six models
(`--models yardstick,linear,logistic,neighbours,forest,booster`; default is still the first three), research
ledger (`--ledger FOLDER`), count of tries reaching the Strategy dashboard and symbol ranking. Decisions D1020 to
D1032, architecture sections 74 to 80. Still open: Plan card passes 1 try, `research_ledger` not in the data
layout list, naive Bayes / support vectors / network not in the lab. Second run with all six models (files in
`C:\Users\ohjos\Machine\lab_runs\2026-11-29_154125`): logistic equals linear, small trees find less, NQ sells
still the only line of interest. Next: C1 (a model's chance traded against a barrier plan). The installed
charts were NOT rebuilt from this main. First real run, read only:
`rusttos-levels lab NQ,GC --bars 15_min --plan 2.5:1:20 --side both --hold-back 0.25`, files in
`C:\Users\ohjos\Machine\lab_runs\2026-11-29_074100`. Result: no rule loses on all four sides (62.6 to 69.3
percent against 71.8 to 71.9 break even); linear model mean area 0.54, small lift; only useful trade line is
linear on NQ sells, 109 of 144 (75.7 percent, range 68.2 to 82.1). The held back stretch (from 2026-09-22 09:15
UTC) is UNUSED: keep it for one `--final --held-from 2026-09-22T09:15` run on a candidate chosen beforehand.
Stored candles have holes (NQ 2026-06-17 to 2026-08-27, GC 2026-06-19 to 2026-07-24; inferred, not traced).

**Phase C started 2026-12-06; C1 is ON MAIN (round bq, main 87d6ffd6, tag `main-2026-12-06-bq`, pushed 21:39 MST; from branch `agent/lab-c1-atr-count` commit 65f2410b):** C1 done: the
general simulator keeps a signal's own stop and target (`Signal::ladder`), and `rusttos_chart::barrier_exits`
(`barrier_exit`, `barrier_signals`, `barrier_rules`, `same_ending`) builds them from a `BarrierPlan`; tests prove the
simulator equals the barrier label trade for trade. Next: C2 (`BarrierStrategy` implementing `TradeSource`). Same
commit: the ATR trailing stop's counts (age since the flip, quiet since price last reached the stop, touches that
held; `trail_count`, `trail_count_columns` in `atr_trailing_stop.rs`), printed by `rusttos-levels` under the AEMA
table; NOT in the chart's chips yet. Measured first (script `lab-scriptstr_trail_count.py`, output
`atr_trail_count_output_2026-12-06_174355.txt`): a reach of the stop holds about half the time whatever the counts
are; flips and touches have no expected return apart from zero; one untested lead (flips ending a long side do
worse on 5 minute, 4 hour and daily candles). Decisions D1452 and D1453, architecture section 119. Another
session's `agent/backtest-timeframes` (2026-12-06) adds weekly and monthly candles to `rusttos-backtest`.

Code facts in the pages are from `agent/ml-backtesting` at dc821fe3; recheck against the code before relying
on them. Related: [[project_rusttos]], [[feedback_verifiable_claims]].
