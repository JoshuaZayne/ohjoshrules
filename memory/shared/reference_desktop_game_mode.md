---
name: reference-desktop-game-mode
description: "Desktop game mode script (2026-12-06): while a Steam game runs, the game gets High priority and RustTOS builds, tests and backtests drop to BelowNormal; where it lives and what was measured"
metadata:
  node_type: memory
  type: reference
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-07T01:24:16.670Z
---

Made 2026-12-06 about 18:20 MST after the owner asked: "when steam is running can we add some sort of memory
allocation for it and CPU? and force steam to use the GPU more? ... i'd like to know what is using both and how much".

**Where:** `C:\Users\ohjos\Machine\game_mode\game_mode.ps1` (`-Once`, `-Watch -Hours 12`, `-Restore`; log
`game_mode_log_<date>.txt` beside it; stop a watcher by creating `game_mode_STOP.txt` there). A game is a program
whose file is under `\steamapps\common\` and holds over 300 MB. Heavy work is rustc, cargo, link, clippy-driver,
repo-tools, rusttos-backtest and the research programs, and cargo test programs (name ends in a dash and 16 hex
digits). Never touched: the chart, recorders, supervisor, watchers, IB Gateway.

**Measured that evening (Threadripper 1950X 16 cores / 32 threads, 128 GB, Radeon RX 7900 XTX 24 GB):** before, the
processor was at 100 percent with about 25 threads on other sessions' backtests and chart tests and ShadowOfWar on
1.3 threads and 19 percent of the card's 3D engine; after, the game had 5.4 threads and 35 percent. Windows cannot
reserve memory for one program; priority is the tool.

**Open asks to the owner that day (not done without a yes):** start the watcher at logon; turn off Game DVR
background recording (its service used 45 to 60 percent of the card's video encoder while he played); raise the
page file (fixed at 16 GB, commit limit 144 GB: builds ran out of memory with 77 GB of RAM free).

**Gotcha:** `Get-Process | Where-Object { $_.Path ... }` stalls for minutes on this machine when it is busy; use one
`Get-CimInstance Win32_Process` query for file paths.

Related: [[feedback-builder-parallelism-and-resources]], [[project_rusttos]].
