---
name: reference-taskstop-leaves-children
description: "On this Windows desktop, TaskStop on a background Bash task ends the shell but NOT a script it started or that script's cargo children; end them by process id and verify before starting again"
metadata:
  type: reference
---

Seen 2026-12-07 02:00 MST (RustTOS round bs): a background Bash task running `bash round_checks.sh ...` was stopped
with TaskStop seconds after starting and started again. The first script and its cargo processes kept running, so
two copies of the round checks ran side by side in one worktree and one cargo output folder for about 8 minutes.

**How to apply:** after TaskStop on a task that runs a script or a build, list processes by command line
(`Get-CimInstance Win32_Process`, match the script name and the worktree's cargo output folder, never a bare
`cargo.exe`: other sessions build too), `Stop-Process` those ids, and confirm none is left before restarting. Also:
give a long background command its real time limit the first time, so it never needs stopping.

Related: [[feedback-no-unbounded-waits-stoppable-code]], [[feedback-one-worktree-per-session]].
