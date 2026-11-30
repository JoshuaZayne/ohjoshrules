---
name: project-rusttos-level2-devices-roadmap
description: "RustTOS Level 2 across devices: on 2026-11-24 the LAPTOP recorded depth and uploaded every 2 min while the desktop Gateway was down; roadmap for Gateway up catch up and device sync"
metadata:
  node_type: memory
  type: project
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-11-29T20:57:13.026Z
---

Measured 2026-11-24 01:27 MST: after the desktop's Windows restart its IB Gateway stayed logged out (passkey second factor, so no cold auto login), while the laptop ZayneSurface11 was recording Level 2 (6AZ26, 6EZ26, 6JZ26), ticks and bars and uploading to JoshuaZayne/RustTOS-data-backup release `intraday-<UTC day>` every 2 minutes. Nothing on the desktop pulls those uploads automatically.

**Why:** one IBKR login gives 3 depth books across all computers together, so two recorders on the same username fight. The owner asked how to start Level 2 the instant the Gateway is up, catch the data repo up, and keep every device in sync.

**How to apply:**
1. Check who is recording with `Desktop\RustTOS commands\7 ...\13 Which computer is recording` (reads the repo's intraday uploads).
2. The plan, with measured facts and TODO steps (A Gateway up, B catch up, C device sync, proposed frequencies): `F:\GitHub Repos\CodeMapping_Brain\content\roadmaps\2026-11-24_012823_rusttos-gateway-up-level2-and-device-sync.md`. Open owner decisions: which ONE computer records Level 2; which IBKR login each computer uses.
3. Do not log the desktop's Gateway in without asking while the laptop is recording: the same username may end the laptop's session.

**State after the Gateway came back, 2026-11-29 04:44 MST (desktop):** the either computer code is deployed and worked: the desktop took the three books (6AZ26, 6EZ26, 6JZ26) 4 seconds after the Gateway answered. That day 58 sealed device days were pulled into `data\backups\pulled\devices` (0 problems), 379,546 one minute IBKR bars were backfilled for 19 front month contracts, and the roadmap got a dated section with 7 open items. The ones to remember:
1. The catch up's hole backfill is broken in effect: it burns its 60 requests on the first hole of the work list (59 of 60 "no data" that day). Until fixed, fill by date range: `rusttos-ibkr-backfill --symbols /6EZ26,... --from D --to D --bar 1_min --basis trades --port 4001 --root data/ibkr_backfill/<name>`, then `rusttos-import-ibkr-backfill --data data --from <folder>` (plan), then `--run`.
2. Level 2 lost for good (IBKR sells no depth history): all of 2026-11-18, and 6JZ26 on 2026-11-25 to 27 because the laptop held 6AH27 as its third book.
3. The IBKR account ends 813 (two zero sub accounts 459, 497); 060, 620, 765 and the rest are SCHWAB accounts. IBKR balance history exists only from 2026-11-29; real statements need the owner to set up a Flex query (`IBKR_FLEX_TOKEN`, `IBKR_FLEX_QUERY_ID`).
4. `rusttos-backup pull-device-days --plan` is slow once days are present (about 12 minutes for 58 days); `data_tools.py compare-repo` in `9 Data` answers in seconds.

**Later the same morning (2026-11-29 06:20 to 07:10 MST), on the owner's words:**
1. "make the 3rd book 6j", then "when there are 15 days or less I need the depth capture to go to the next settlement month, so we should be on H now for currencies". Done live at 06:24 MST: the desktop job table's depth-focus and depth-watch name `6AH27,6EH27,6JH27` OUTRIGHT (old table kept as `config/supervisor_before_2026-11-29_062348_depth_books_to_H27.json`). My reading of the rule: CALENDAR days, at or under 15 (December stops 2026-12-14, which is 15 days after 11-29).
2. The rule as code, plus the catch up fix (newest holes first, give up after three empty weeks, used budget is exit 0, and the catch up now IMPORTS what it downloads, which it never did): branch `agent/depth-roll-catch-up`, commit 6d85a1e2, pushed, worktree `F:\GitHub Repos\RustTOS_agents\depth-roll-catch-up`, decisions D1130 to D1132. NOT merged, NOT installed. After it is installed, put the job table back to roots `6A,6E,6J` so the roll happens by itself in March.
3. "yes make a scheduled job for that": `account-capture-ibkr` (15:25 local, needs the Gateway) and `account-capture-schwab` (15:27 local) are in the desktop job table and installed.
4. The LAPTOP still holds `6A,6E,6AH27`: it did not answer over SSH (06:21 MST). Change its job table when it is reachable.
5. How to change a running service's arguments safely: write hold request files into `data/runtime/supervisor/requests` (JSON `action`, `entry`, `from`, `written_utc`; name `<UTC stamp>_<pid>_<action>_<entry>.json`, written under another name then renamed), wait for the same name in `answers`, edit `data/config/supervisor.json` after keeping a dated copy, then release. `data_tools.py depth-books` in `9 Data` does exactly this.
6. `rusttos-install` gotchas: the rounds ledger is ledger.jsonl in the folder rounds under the RustTOS_agents folder, so pass `--ledger-dir "F:/GitHub Repos/RustTOS_agents"`; it REFUSES a commit with no green round there (main at 81356ee8 had none on 2026-11-29). For programs whose source did not change, the clean worktree `RustTOS_agents\install-2026-11-26` at 4413b0fe (round bd, green) with `--target-dir C:/Users/ohjos/RustTOS_targets/install-2026-11-26` and `--data "F:/GitHub Repos/RustTOS/data"` works. Entries must be in the job table first; name them by entry name.

**Afternoon of 2026-11-29 (13:35 to 14:00 MST), on the owner's answers ("1. yes ... 3. I want each month out to 15, 4 build it. 5 fix it"):**
1. IBKR's trade by trade focus is on March too: `settings/ibkr_focus.json` names `/6EH27` OUTRIGHT since 13:39:52 MST (recorder confirmed 13:39:57). The rule as code is commit c7ff92b0 on the same branch `agent/depth-roll-catch-up` (decision D1133: a root focus is resolved 16 calendar days ahead), pushed, NOT merged, NOT installed; `rusttos-ibkr-recorder` now joins the five programs to install. After the install the focus file can name `/6E` again. The chart's Focus button rewrites that file with a root, which puts the old recorder back on December until then.
2. Every tier of `settings/stream_priority.json` has `months_out` 15 (crude, index, treasuries were 6).
3. IBKR Flex statements and the credential rotation are launchers now, see [[reference-rusttos-desktop-commands-folder]] and [[project-security-incident-fake-webex-rat-2026-11-25]]; the Flex query and every provider side change are still the owner's to do.
4. Gotcha kept for next time: `repo-tools check-all` has a data folder join ratchet (`check-data-joins`) that the repository rules test does not run; a literal `.join("ibkr_backfill")` counts. Run check-all before committing.

**Night of 2026-11-29 (22:45 to 23:25 MST), on the owner's "continue working on next todos"; branch `agent/depth-roll-catch-up` now has six commits of its own (6d85a1e2, c7ff92b0, 071b6bed, 8a04ed81, 28561f69, b73aef12) plus two merges of main (head 5df263b1, level with round bi as of 2026-11-30 00:33 MST), pushed, NOT merged to main, NOT installed:**
1. GitHub holds at most 1000 files in ONE release (HTTP 422 "file_count limited to 1000 assets per release"). The hourly lake backup filled `lake-2026-11` (999 files) and its GitHub copy failed from 2026-11-29 21:20 MST; the C: mirror kept verifying. Fix in code: commit 8a04ed81 (D1135), a month goes on in `lake-YYYY-MM-part2`. Until `rusttos-backup` is installed the fault is live for the rest of each month once it fills. Do NOT run the branch program by hand before the install (files in a part are invisible to the installed program).
2. Same limit, before it is met: the two minute uploads and Level 2 claims (`intraday-<UTC day>`, 714 to 720 files a full weekday) go on in `-part2` (commit 28561f69, D1137); Desktop `which_computer_is_recording.ps1` reads parts too.
3. `pull-device-days --plan` is 11 to 20 seconds now (071b6bed) and a release that does not answer is tried three times then passed over (8a04ed81, D1136).
4. Where to look first when asked "what is broken": the feed watchdog's own summary line, newest line of `F:\GitHub Repos\RustTOS\logsusttos_feed_watchdog_<date>.log` (cut the line, it is long), and `data/reports/backup_latest.json` for the lake backup. The installed programs are in `F:\GitHub Repos\RustTOS\datain`, NOT `targetelease` (that one is stale and does not know `pull-device-days`); run them from the RustTOS folder so logs do not land in the home folder.
5. The Schwab login expired 2026-11-29 11:29 MST (exactly 7 days after the browser login) and was still down at 23:23 MST; only the owner can renew it. Symptom in `data/recorder_status.json`: "reconnecting", "network: expected value at line 1 column 1".

6. b73aef12 (D1138): the Desk Board's Data repo sheet shows which computer uploads and flags a release near GitHub's 1000 files. Gotcha found: `rusttos_core::desk_board::data_repo::run_with_timeout` read no output until the program ended, so any answer larger than the pipe was "stopped after N s"; fixed there, but the INSTALLED desk board, Level 2 look and restore drill still have the old helper until the install.
7. Handing a branch to the round driver: `rusttos_agent log NAME milestone "..." --commit HEAD` with `RUSTTOS_AGENTS_FOLDER=F:/GitHub Repos/RustTOS_agents` (the tool is built in the session's cargo output folder, `debug/rusttos_agent.exe`); merge main into the branch first (`git merge-tree --write-tree HEAD origin/main` exit 1 means conflicts) and write the merge message with `repo-tools commit-report --merge origin/main --into BRANCH`. Append only documents: main's block first, then the branch's. Windows Python cannot open `/tmp/...`; use the scratchpad path.

Related: [[project_rusttos]], [[reference-ibkr-logins-and-subscriptions]], [[reference-rusttos-desktop-commands-folder]], [[reference-git-bash-slash-arguments]].
