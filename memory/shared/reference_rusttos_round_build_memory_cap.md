---
name: reference-rusttos-round-build-memory-cap
description: "RustTOS rounds: export CARGO_BUILD_JOBS=6 and prebuild test programs, or sharded-test's build runs at 32 jobs and dies with os error 1455 when other sessions compile; an open chart blocks the test suite"
metadata:
  node_type: memory
  type: reference
  originSessionId: 87e89187-f56e-4dbe-9d1c-30ba94c6ec23
  modified: 2026-11-29T17:27:25.206Z
---

Measured on DimaskusPC, 2026-11-29 06:33 to 07:57 MST, while running round bf by hand with four or more other
sessions compiling:

1. `repo-tools sharded-test --workspace --big` starts its own `cargo test --no-run --workspace` with NO job cap (32
   on this machine). With other sessions compiling the chart crate it ran Windows out of commit memory three times:
   "The paging file is too small for this operation to complete (os error 1455)", then nonsense errors such as "can't
   find crate for `rusttos_chart`", "crate `glow` required to be available in rlib format" and "cannot find type
   `String`" (6,571 errors). None was a code fault: the same build passed alone minutes later.
2. Cure that worked: `export CARGO_BUILD_JOBS=6` for the whole round script (cargo started by sharded-test obeys it)
   and run `cargo test --no-run --workspace -j 6` before sharded-test, so its own build is a 3 second no-op.
3. Workspace clippy can die the same way; wait until at most one or two other builds run and free commit is over
   60 GB (`Win32_OperatingSystem.FreeVirtualMemory`).
4. The graphics card guard starts no test while ANY `rusttos-chart.exe` is open (either chart). It waits up to 180
   minutes in line and names the process. Do not close the owner's chart; tell him the round is waiting on it.
   On 2026-11-29 a round waited 150 minutes (07:56 to 10:26 MST) behind his open chart and ran no test. Better: have
   the round script poll `tasklist` for `rusttos-chart.exe` (every 30 seconds, bounded) BEFORE its checks, so it
   starts on its own when the chart closes, and give the sharded test step a limit longer than the guard's 180.
5. The round tool (`rusttos_round --run`) takes every finished branch it finds, including other live sessions'. To
   land only named work, follow the by hand precedent of rounds be and bf: merge with --no-ff on `agent/round-XX`,
   run clippy, check-all and sharded-test on that commit, then fast forward main, tag `main-<date>-<letters>`, atomic
   push. Running `rusttos_round` with no arguments only prints a plan (takes about 3 minutes, reads git only).

Related: [[feedback-builder-parallelism-and-resources]], [[project_rusttos_round_driver_and_tracker]],
[[project-rusttos-chart-fault-check-other-branch-first]].
