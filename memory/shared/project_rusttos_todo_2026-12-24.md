---
name: project-rusttos-todo-2026-12-24
description: "RustTOS TODO list written before a restart of the desktop on 2026-12-24: desktop install of the hourly workbook (approved), F: space list (needs a yes per item), unmerged branches, open questions"
metadata:
  type: project
---

# RustTOS to do list, 2026-12-24 09:53 MST

Read this first after the restart of DimaskusPC. Times are MST (UTC minus 7). Update or delete items as they are done.
Facts were read on the two computers on 2026-12-24 between 01:50 and 09:54 MST; check again before acting on them.

**Why:** the owner asked for a detailed list because the computer is about to restart.
**How to apply:** work from the top. Related: [[project-rusttos-recorder-ownership]], [[feedback_no_data_deletion]].

## 0. START HERE after the restart (written 2026-12-24 about 10:20 MST)

1. State: `agent/recorder-ownership` at `ba22fdc9`, pushed. It has main (`dc22f072`) merged in and MAC and IPv6 checks per computer
   (D1743, owner asked 2026-12-24). It is WORK IN PROGRESS: DO NOT INSTALL until item 2 is done.
2. [ ] Last test run, six crates: 12,723 passed, 3 failed, cut off by the restart. Fix or explain:
   `data_folder_joins::tests::the_real_repository_holds_its_recorded_count`, `windows_only_calls_stay_in_the_platform_module`,
   `chart_variants_do_not_drift_further_apart` (this one compares origin/main with agent/chart-redesign and failed before).
   Whether the first two come from main or from this branch is not known yet. Output: `mt.txt` in the folder of item 5.1.
3. [ ] Then rerun the six crates' tests, clippy and `repo-tools check-all` (not run on the merged code), and commit.
4. [ ] The release build in `C:/Users/ohjos/RustTOS_targets/recorder-ownership/release` was made at about 10:16 MST from this code;
   build again after any fix. Then section 2 (desktop), then the same programs on ZayneSurface11 (it has `bc282a68`, without D1743).
5. [ ] Before the install, compare again with main and with what is in `data/bin`: another session installs there too (09:18 MST today).
6. [x] `.env` of both computers: `RUSTTOS_COMPUTER_MACS` and `RUSTTOS_COMPUTER_IPV6` added, dated copies beside them.
7. [ ] Ollama: the owner sets the model location to `C:\OllamaModels` in the Ollama app's Settings (the app's own setting wins over
   `OLLAMA_MODELS`). All 44 files were copied and verified. When its 5 models show from C:, the OWNER deletes `F:\OllamaModels`
   (33 GB); a guard refuses that deletion here. The two build folders are deleted: F: has 132 GB free.
8. [ ] ZayneSurface11 as standby: wait for the owner's word that its IB Gateway takes over.

## 1. The restart of DimaskusPC

1. [ ] Best after the FX close. Today is an early close: 12:45 Central (11:45 MST) by most third party calendars; one says 13:45 Central.
   CME's own table was not seen. The market then stays closed until Sunday 2026-12-27 17:00 Central (16:00 MST).
2. [ ] A restart while the market is open leaves a hole in Level 2 that cannot be filled later. ZayneSurface11 does not take over:
   its `depth-focus` is held and its IB Gateway is closed, on purpose.
3. [ ] After the restart: sign in to Windows (the recorder, order alerts, alert watch and supervisor start at sign in), then start
   IB Gateway and log in by hand (its autologin watchdog task is disabled).
4. [ ] Check: `data/runtime/supervisor_status.json` has a fresh heartbeat; with the market open, the newest rows in
   `data/ibkr/staging/depth/<session day>/` for 6AH27, 6EH27 and 6JH27 are seconds old.

## 2. Install the hourly workbook on DimaskusPC (owner said YES on 2026-12-24)

Approved for the break of 2026-12-24, 15:00 to 16:00 MST. With the early close the market should be shut by then; do it only when
no new Level 2 rows are arriving. If that day is missed, ask again before using another time.

1. [ ] Branch `agent/recorder-ownership`, commit: see section 0 (D1740 to D1743), pushed, worktree
   `C:\Users\ohjos\RustTOS_agents\recorder-ownership`. Build release there with
   `CARGO_TARGET_DIR=C:/Users/ohjos/RustTOS_targets/recorder-ownership`. See section 0 for the release build.
2. [ ] Before swapping, find which commit each installed program came from: some were built from other branches
   (`agent/armed-orders` for example), and a build from this branch must not take features away.
3. [ ] Programs to swap in `F:\GitHub Repos\RustTOS\data\bin`: supervisor, recorder-board (new), ibkr-depth-rotation, depth-watch,
   pivot-alerts, order-alerts-quiet, alert-watch-background, close-catch-up, feed-watchdog-background, gateway-catch-up,
   gateway-clock-background, watchdogs, and any other that sends Telegram texts. Back up every old file first
   (`data/bin/backup/<time>_hourly-workbook`). Hold, copy, release, one program at a time.
   `lap_install2.ps1` in the folder of item 5.1 is the laptop's script: a model, not to be run as it is.
4. [ ] `data/config/computers.json` already has `records_level2`, `lan_address` and `ssh_alias`. Check the values, add
   `"hour-report": "DimaskusPC"` to `only_one_computer`. Extend, never overwrite.
5. [ ] `.env` already has `RUSTTOS_PRIVATE_ADDRESSES` and `RUSTTOS_RECORDER_KEY`. Never print them.
6. [ ] After it: the laptop's peer check sees DimaskusPC, one xlsx an hour comes from one sender, the laptop's mailbox
   (`data/alerts/hour_outbox`) is collected, no doubled texts, and Level 2 rows arrive at the Sunday open.
7. [ ] Write a worklog, update `docs/NOW.md`.

ZayneSurface11 has had these programs since 2026-12-24 01:58 MST.

## 3. Space on F: (97 percent full, 33 GB free of 953; C: has 1,204 GB free)

Lines 1, 2 and 4 were approved on 2026-12-24 and started about 10:00 MST. If F: still has them, the work was cut off: go on with it.
The models go to `C:\OllamaModels`; delete the F: copy only after every file is checked and `OLLAMA_MODELS` (user) points to C:.

1. [ ] `F:\RustTOS_work\target`: 93 GB, build output, newest 2026-12-21. Can be made again by a build. Best first step.
2. [ ] `F:\OllamaModels`: 33 GB, local AI models, newest 2026-10-11. Move to C: and point `OLLAMA_MODELS` there. Ollama starts at sign in.
3. [ ] `F:\GitHub Repos\RustTOS\target`: 12 GB, build output; another session may be using it, ask first.
4. [ ] `F:\RustTOS_trade_target`: 6.2 GB, build output of the trade command, newest 2026-12-23.
5. [ ] Not measured: `Video_Edits`, `PhotoLibrary`, `Media_Archive_2019`, `Archives`, `Data_F`, `iCloudDrive` and the rest of F:.
6. At about 09:52 MST no running program, sign in entry or scheduled task named the folders of lines 1 and 4.
   Ollama and line 3 were not checked that way. Never touch `F:\GitHub Repos\RustTOS\data` for space.

## 4. Branches pushed and not merged

1. [ ] `agent/recorder-ownership` (404cac59): merge after the desktop install works; then refresh the status page. The main
   checkout holds another session's uncommitted work in some of the same files (`rusttos-alerts` and `repo-tools` `lib.rs`).
2. [ ] `agent/ibkr-trade-command`: NOT READY. Direct tests owed for `verify_spec`, `exit_ticket_for`, `run_limit_with_stop`,
   `run_market_then_exits` (the last two place orders); then a decision entry. Never run against the live Gateway to test it.
3. [ ] `agent/generated-tests-that-pass` (e816c3da): 48 files, 444 tests, all pass, check-all passes. Merge when wanted.
   Its worktree is `C:\Users\ohjos\RustTOS_agents\generated-tests`.
4. [ ] The test `chart_variants_do_not_drift_further_apart` fails for origin/main against origin/agent/chart-redesign: port the
   changes or raise the recorded counts with a decision (`docs/chart_variants.md`).

## 5. Other things

1. The preview workbook, the laptop scripts and the screening of the generated tests are in
   `C:\Users\ohjos\RustTOS_agents\hourly_workbook_2026-12-24`.
2. [ ] DANGER: never run `cargo test` in `F:\RustTOS_work\test-suite`: 62 generated tests in 50 files remove the whole Temp folder.
   456 files are still uncommitted there. Fix the generator (`F:\RustTOS_work\testgen`) before it runs again; ask before deleting them.
3. [ ] `F:\GitHub Repos\RustTOS` (main) had 27 uncommitted files of another session (worklog `2026-12-24_015032_record-library`).
   That session should commit them; do not commit or discard them from here.
4. [ ] IB Gateway on DimaskusPC listens on every network card (0.0.0.0:4001): the owner should check its trusted IP list.
5. [ ] Old commits on GitHub still hold the real network addresses; only the current files were cleaned.
6. [ ] Build output of this work on C: (`RustTOS_targets/test-suite-check`, 21 GB) can go once the tests are merged.

## 6. Questions the owner has not answered

1. [x] ZayneSurface11 becomes the standby: YES (owner, 2026-12-24). WAIT for the owner to say when IB Gateway takes over on the laptop;
   only then release its `depth-focus`. Two Gateways on one IBKR login knocked each other off on 2026-12-23, so check for that.
2. [x] Section 3: the owner said yes to deleting lines 1 and 4 and moving line 2 to C: (2026-12-24). Line 3 has no yes.

## 7. Done on 2026-12-24

1. [x] `quant-tower-counts` and `F:\RustTOS_work\aema` leftovers discarded after the owner's yes; the files matched GitHub.
2. [x] Laptop install; trade command and working generated tests saved on their branches.
