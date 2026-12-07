---
name: reference-rusttos-chart-console-window-unclean-exit
description: "RustTOS chart is a console program: closing its black console window kills it in half a second with no 'logging stopped' line; test charts dial live IBKR read only at start"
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
3. The workspace forbids `unsafe`, so no console close handler. Recommended cure (owner had not chosen as of
   2026-12-06): a windowed twin bin with `#![windows_subsystem = "windows"]`, as the background helpers have.
4. Any chart started for a test dials IBKR at its start (about 5 seconds in), even with `--synthetic --no-schwab`: it
   joined the live login read only (port 4001, client id 8918). Point `RUSTTOS_LOG_FOLDER` and `RUSTTOS_DATA_FOLDER`
   at scratch folders, keep it to a few seconds, run it only when no chart is open, and tell the owner.
5. Chart logs older than about 5 trading days are in `logs\archive\`.

Related: [[project-rusttos-chart-fault-check-other-branch-first]], [[project_rusttos]].
