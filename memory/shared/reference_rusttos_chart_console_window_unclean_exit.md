---
name: reference-rusttos-chart-console-window-unclean-exit
description: "RustTOS chart is a console program: closing its black console window kills it with no 'logging stopped' line; Desktop files now open it through rusttos-chart-window (keep that); test charts dial live IBKR read only at start"
metadata:
  node_type: memory
  type: reference
  originSessionId: 87e89187-f56e-4dbe-9d1c-30ba94c6ec23
  modified: 2026-12-07T03:49:44.493Z
---

Found and proven 2026-12-06 (worklog `docs/worklog/2026-12-06_204752_chart-console-close.md`, roadmap item "Chart
ends without its last log line when its console window is closed", commit `33896e40` on
`agent/ibkr-summary-live-proof`):

1. `rusttos-chart.exe` (main's and the Quantower style one) is Windows subsystem 3 (console). The Desktop bats start
   it with `start "RustTOS" ...`, so it gets a black console window. Closing that window ends the process in about
   0.6 seconds: none of the four closing log lines ("asked to close", "closing normally", "chart window closed",
   "logging stopped"), run marker left, and the next start logs ERROR "the earlier run ended without a clean exit".
2. So a chart log that just stops, with no Windows Application Error (event 1000) for `rusttos-chart.exe`, is most
   likely this (or Task Manager), not a crash. Check event 1000 and whether the owner was typing to sessions within a
   minute before calling it a crash. Windows keeps no record of who ended a process.
3. Cure built 2026-12-06 (owner confirmed he had closed the black window, and said yes to a fix): a small starter,
   `rusttos-chart-window` (`crates/rusttos-core/src/bin/rusttos_chart_window.rs`, decision D1500, commit `c942ec57`
   on `agent/chart-window-launcher`, not on main when written). It starts the unchanged `rusttos-chart.exe` with
   CREATE_NO_WINDOW, so the running process keeps its name (the GPU guard and scripts match `rusttos-chart.exe`; a
   second chart program under another name was rejected for that reason). Installed in the main checkout's
   `target/release`; the three Desktop bats (`call :open_chart`, `--chart-program "%PROGRAM%"`) and the three
   Desktop shortcuts open the chart through it. Anyone rewriting those bats must keep the `:open_chart` routine. A
   chart started any other way (a session's `Start-Process`, a terminal) still has the killable console window.
4. Any chart started for a test dials IBKR at its start (about 5 seconds in), even with `--synthetic --no-schwab`: it
   joined the live login read only (port 4001, client id 8918). Point `RUSTTOS_LOG_FOLDER` and `RUSTTOS_DATA_FOLDER`
   at scratch folders, keep it to a few seconds, run it only when no chart is open, and tell the owner.
5. Chart logs older than about 5 trading days are in `logs\archive\`.

Related: [[project-rusttos-chart-fault-check-other-branch-first]], [[project_rusttos]].
