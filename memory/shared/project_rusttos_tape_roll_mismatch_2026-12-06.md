---
name: project-rusttos-tape-roll-mismatch-2026-12-06
description: "RustTOS 2026-12-06: Quantower chart Time and Sales not live from IBKR because the chart picks /6EZ26 (cycle_nearest) while the recorder records trades for /6EH27 (15 day roll rule); owner chose 'chart follows roll'; three agents building"
metadata:
  node_type: memory
  type: project
  originSessionId: 6942e0fd-80dd-4c9b-bc13-7344e40cb681
  modified: 2026-12-06T23:14:41.629Z
---

Found 2026-12-06 16:10 MST (chart log `F:\GitHub Repos\RustTOS\logs\rusttos_chart_2026-12-06_161040.log`).

1. The chart's IBKR tape month comes from `ibkr_contract_for_chart` (chart_app/ibkr_live.rs) -> `contract_for_symbol` -> `cycle_nearest`: front month to its last day. Same code on main and the redesign.
2. The IBKR recorder (main build, installed) resolves a root focus with the owner's 15 calendar days left rule (D1130, `DEPTH_ROLL_DAYS_LEFT`, `recorder_focus::focus_resolve_date`). Only the focus gets tick by tick trades (`staging/ticks/<day>/<C>_trades.csv`); other months get only `_top.csv`.
3. So for about 15 days before each expiry the tape finds no IBKR trades and falls back to Schwab. On 2026-12-06 Schwab's stream was also down ("network: expected value at line 1 column 1").
4. Root chart IBKR prints also need the Schwab month check (`check.trusted`) unless the symbol is dated.

**Owner decision (2026-12-06):** "Chart follows roll": a root chart uses the same 15 day rule for its IBKR month, so tape, candles and DOM show the rolled month.

**Agents started 2026-12-06 ~16:25 MST, all based on agent/chart-redesign, not merged yet:** agent/redesign-tape-roll (D1410-D1419), agent/redesign-no-order-confirm (owner: "remove the live order confirmation step. it doesnt work", D1420-D1429), agent/redesign-tape-size (owner: "see the size difference in the full time and sales", D1430-D1439).

Related: [[project-rusttos-chart-redesign]], [[feedback-rusttos-the-chart-means-quantower-style]], [[project_rusttos]].

**Added 2026-12-06 ~16:20 MST.**
1. Live price not working: the Schwab login expired on 2026-11-29. The token in Brokers_merge\data\schwab\schwab_token.json was created 2026-11-22 18:29 UTC, and the refresh token lasts 7 days. The Schwab stream has been stale since 2026-11-29 15:02 MST and logs "network: expected value at line 1 column 1". The owner must log in again (2FA). On a root chart, IBKR never drives the candles without Schwab's month check, so the price freezes. The chart's own IBKR link asks depth for the bare "6E", and IBKR answers error 200. Both points were added to the tape-roll agent's scope.
2. Fourth agent: agent/redesign-percent-change (D1440-D1449). Owner: "I'd like to see the percentage change per symbol / per graph".
3. QUEUED, not started yet (four agents is the cap): an IBKR only Quantower chart. Owner: "make me a quant tower chart just for IBKR, that automatically connects to IBKR, the gateway (if its up) pull data etc". Plan: a new data source "IBKR only" (no Schwab at all, recorder files + IBKR backfill + the chart's own link), a `--source ibkr-only` style flag and a Desktop bat "RustTOS Quantower IBKR only chart.bat". Start it as agent/redesign-ibkr-only from agent/redesign-tape-roll once that branch finishes. Today `--no-schwab` only stops Schwab REST calls; IBKR still waits on Schwab's month check.

**Done ~20:00 MST 2026-12-06 (pushed, NOT merged):** redesign-tape-size 659baa13, redesign-percent-change 76c326bf, redesign-tape-roll 48409994. Tape-roll covers the live price, DOM error 200 (D1412) and client id 326 (D1413). Still running: redesign-no-order-confirm. Started: agent/redesign-ibkr-only (D1450-D1459, based on redesign-tape-roll; it writes `Desktop\RustTOS Quantower IBKR only chart.bat`). Every branch appended an architecture "section 81", so renumber at merge. Owner calls still open: the history join step (December history, then March after the join, about 1.0828 to 1.0870), and whether the "Show price as percentage" axis was the percent change he meant. Preflight is hardcoded to main, so it falsely blocks redesign branches.
20:15 MST: no-order-confirm done (25a6cef0). Another session pushed 4601c1e0 to chart-redesign (Gateway watch every 15 s, D1280 only the main window dials) and installed its 18:12 build at 20:07; the owner's chart has been running from the release folder since 20:07:48. The merge agent is merging the 4 branches on top of 4601c1e0, keeping D1280 and dropping tape-roll's CONNECT_AT_START_CLAIMED. The release build is staged in RustTOS_targets\chart-redesign-staging, and the install waits until the owner closes the chart.
20:50 MST: started agent/redesign-level2-check (D1460-D1469; base 4601c1e0; merge chart-redesign in after the four-fix merge lands, so MESSAGE IT the new head). Owner: "level 2 data for the 3 contracts on their own time and sales charts so I know its working". Level 2 records 6AH27, 6EH27 and 6JH27 (level2_status.json); the recorder takes tick by tick prints only for 6EH27, so 6A and 6J get display only tick by tick through the chart's link, or prints derived from top of book. The bat will be `Desktop\RustTOS Level 2 check (3 contracts).bat`. The IBKR only bat already exists, but the installed exe rejects `--source ibkr-only` until the merge.
23:25 MST: redesign-level2-check DONE 46c1e258 (on 4601c1e0, not merged; D1460-D1462, architecture section 143 provisional). IBKR allows 3 tick by tick streams per login across all programs (code 10190) and the recorder holds 2, so 6A and 6J show prints derived from top of book while the recorder runs. Bat `Desktop\RustTOS Level 2 check (3 contracts).bat` (`--open level2-check`). The page file bat (`Desktop\Other launchers\Enlarge page file to 800 GB.bat`) has never been run: commit 124 of 144 GB while RAM is only 65 GB used; the owner was told to run it, then restart after the agents finish.
~23:40 MST: redesign-ibkr-only DONE 3d7ac843 (plus merge 161a75f1 of 4601c1e0; D1450-D1453; architecture section 119 provisional). schwab_gate.rs blocks every Schwab open, and the history pull runs over the chart link (client 8918) with the pacing ledger. Not yet tried against the real Gateway. Another session edited the IBKR only bat (its D1500: no console window). check-all fails on two items: "at" in rolled_month.rs:173, and data folder joins 924 against 921. The merge agent was told, and a second round (ibkr-only + level2-check) follows the four-fix merge.
01:00 MST 2026-12-07: round one PUSHED, chart-redesign 71628421 (four merges plus check-all fix). Round two (ibkr-only + level2-check) is in progress in the merge agent. Clearing the four merged caches; receipt in Machine/redesign_caches_cleared_*.txt. C: was at 81% (720 GB free) by then.
