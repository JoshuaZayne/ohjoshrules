---
name: feedback-rusttos-the-chart-means-quantower-style
description: "RustTOS: when the owner says 'the chart' or 'restart so I can see it' he means the Quantower style redesign (agent/chart-redesign), not main's plain chart; Desktop bat opens it"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-04T15:45:00.330Z
---

On 2026-11-27 about 17:15 MST, after I rebuilt main's chart, installed it at `target\release\rusttos-chart.exe`
and started it to show a new feature, the owner said: "no no no the chart is not like the quant tower. i want a
bat file for the quant tower".

**Why:** the chart he looks at is the redesign (branch `agent/chart-redesign`, the desk laid out like his Quantower
screen), which is NOT on main. Main's chart is the old look. (My reading: he had expected the new feature to show
up inside the Quantower style chart.)

**How to apply:**
1. Before "rebuild and restart the chart so I can see it", say which chart a feature will appear in. If the work is
   on main only, tell him up front that the Quantower style chart will not show it until main is merged into
   `agent/chart-redesign` (on 2026-11-27 that merge conflicted in 27 files; the redesign forked from main on
   2026-11-24 and lacked rounds bb, bc, bd and be).
2. Launcher made that day: `C:\Users\ohjos\Desktop\RustTOS Quantower style chart.bat`. It starts the newest build in
   `C:\Users\ohjos\RustTOS_targets\chart-redesign\release\rusttos-chart.exe`, else the kept copy
   `F:\GitHub Repos\RustTOS\target\release\rusttos-chart_quantower_style.exe`, with the same `--market-data` and
   `--symbol 6E` as the normal shortcut. The older launcher `4 Charts\06 Open the REDESIGNED chart (preview).bat`
   opens the same program.
   On 2026-11-29 he added: "I want to be able to call / launch either quant tower chart or the single chart bat ...
   I want them both to work". Second launcher made that day: `C:\Users\ohjos\Desktop\RustTOS single chart.bat`
   (main's build, `target\release\rusttos-chart.exe`). Keep BOTH bats working after any chart install or merge;
   they share one settings folder, so one open at a time.
   2026-11-29 06:40 MST: main (81356ee8, rounds bb to be) was merged into the redesign at 60d0e8b4 (27 conflicts,
   72,599 tests passed, pushed); that build is installed at both places the Quantower bat looks, old build kept as
   `rusttos-chart_quantower_style_before_main_merged_2026-11-29_064040.exe`. Clashes kept, not renumbered:
   decisions D0492 to D0498 and architecture sections 31 to 36 and 66 each name two things.
   2026-11-30 00:46 MST: main merged in again up to round bh (ea64e291, lab phase B) at redesign commit e5cbb512
   (on top of another session's 1cf7cd25, P&L truth in the redesign; 72,851 tests passed, pushed). That build
   (SHA 0179881CB6FAD68D) is at both places the Quantower bat looks; rollbacks beside the normal chart:
   `rusttos-chart_quantower_style_pnl_build_before_round_bh_2026-11-30_004652.exe` (the 23:09 build another
   session had left in `RustTOS_targets\chart-redesign\release`) and
   `rusttos-chart_quantower_style_before_round_bh_2026-11-30_004652.exe`. Single chart: main ea64e291 build
   installed 2026-11-29 22:59 MST, rollback `rusttos-chart_before_round_bh_2026-11-29_225930.exe`. New clash kept:
   architecture section 77. Main's round bi (56009974) is in neither build. Other sessions build into
   `RustTOS_targets\chart-redesign`, so the exe there can change without me; check its SHA before replacing it.
   To close a chart from a script, post WM_CLOSE to the window titled 'RustTOS chart' (CloseMainWindow hits a sub
   window on the redesign).
   2026-12-04 08:40 MST: Quantower places now hold the build of redesign commit 52b77176 (SHA 90D6C67F28F0E1DF, the
   IBKR auto login fix ported from main 257aff5f / round bj; whole suite passed 2026-11-30); rollback
   `rusttos-chart_quantower_style_before_ibkr_auto_login_2026-12-04_084052.exe`. Owner's ask 2026-11-29: "for both
   quant and single chart I want it to be automatically connected to IBKR": the link already dialed at start; the
   fix makes a connected link count as logged in (Active Trader, header badge). Not built: automatic redial when
   Gateway is down at start or the link drops (decision D1033). On 2026-12-04 the redesign lacked main's rounds bi
   to bn (47 commits).
   2026-12-06 20:07 MST: Quantower places now hold the build of redesign commit 4601c1e0 (SHA E52A793E0516F467,
   the watch for IB Gateway ported from main branch commit 05b16fdb; whole suite 72,863 passed, 0 failed); rollback
   `rusttos-chart_quantower_style_before_gateway_watch_2026-12-06_200714.exe`. Owner's ask that day: "make sure
   that the quant tower has buttons to get live data, but that there is code that will pick up with ib gate is open
   and start getting the correct data". Built: while the link is down the chart looks at the ports every 15 seconds
   and makes Connect's dial when one answers; Disconnect stands it down; ONLY the main window dials (each chart
   window has its own link on client id 8918, so the desk's three windows used to make three dials and two were
   refused at every start). The recorder's 5 minute wait also ends within 10 seconds of the port answering, in
   code only: the running recorder is the old program until the owner allows a rebuild and restart.
   NEVER run chart tests with plain `cargo test -p rusttos-chart`: go through
   `RustTOS_agentsin
usttos-gpu-lock-6.exe --lock-dir ...\.gpu_test_lock -- cargo test ...` (I ran 508
   unguarded that day while the owner's chart had been open; his chart's log ended at 16:32:56 with no clean exit,
   cause unknown). And run ONE heavy build at a time: several sessions building at once ran the machine out of
   commit memory (page file fixed at 16 GB) at 17:06 to 17:21 MST.
   2026-12-06 22:14 MST: single chart place holds the build of main 87d6ffd6 (round bq, SHA D835ABB4901E522C);
   rollback `rusttos-chart_before_round_bq_2026-12-06_221412.exe`. `datainusttos-levels.exe` is round bq's
   (rollback `targeteleaseusttos-levels_before_round_bq_2026-12-06_215831.exe`). Another session proved that
   day that closing the chart's black console window ends the chart with no last log line, and made
   `rusttos-chart-window.exe` (single chart bat uses it); the Quantower bat still opens the old way.
3. The redesign opens as about twelve OS windows (desk bar, depth, tape, charts); to check it on screen, capture
   each window of the process, not only the main window handle.

Related: [[project-rusttos-chart-redesign]], [[project_rusttos]].
