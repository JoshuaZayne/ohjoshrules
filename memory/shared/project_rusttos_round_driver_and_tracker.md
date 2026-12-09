---
name: project_rusttos_round_driver_and_tracker
description: "RustTOS: session ohjos-1c drives merges to main (since 2026-11-11); complaints tracker, Plan 2, and where later complaints are logged"
metadata:
  node_type: memory
  type: project
  originSessionId: f01a6874-9ac4-4d6d-ad67-62fd9e55879b
  modified: 2026-12-09T08:41:31.068Z
---

On 2026-11-11 about 01:32 MST the user said in session ohjos-1c: "I stopped everything so you can control how all the merges, branches, agents finish and tie everything to your plan. I want you driving this build ... manage how they get merged on to main". The coordinator ohjos-aa stopped writing the round at 01:34 MST and handed over (file `F:\GitHub Repos\RustTOS_agents\HANDOFF_round_k_2026-11-11_011059.md`).

The user also asked (about 02:05 MST) that every complaint be documented and tied to the plan step that owns it. Tracker: `F:\GitHub Repos\RustTOS_agents\USER_COMPLAINTS_TRACKER_2026-11-11_020723.md` (21 complaints, steps A to P, each with what "addressed in full" means). It should move into the repo as `docs/todo/2026-11-11_020723_user_complaints_tracker.md` with the first branch after round k.

**Why:** the user wants one driver and wants no complaint lost between steps.

**How to apply:**
1. Before starting any step of the plan, open the tracker and work to its "addressed in full" lines; update statuses with evidence.
2. Standing rules still hold while driving: main moves only after the full round on the exact commit; merge messages from commit-report; refresh the status page after main moves ([[feedback_status_page_after_merges]]).
3. Tools built that night: `rusttos_round` (round planner, in repo-tools) and `rusttos-feed-watchdog` (alerts crate); both were merged into round k (agent/final-merge-3), not yet on main when this was written.
4. User feedback that night: "stop guessing", said about a broker capability claim. Test against the broker before stating what it serves (the IBKR API stock data test: code 10089, an extra API subscription is needed; delayed data is available).
5. Schwab keys gotcha confirmed again: `Brokers_merge\.env` holds placeholders, the real app key and secret are in `.env.secrets` ([[project-brokers-schwab-suite]]).

**Update 2026-11-13:**
1. The tracker now lives in the repo: `docs/todo/2026-11-11_020723_user_complaints_tracker.md` (complaints 1 to 38). Complaints 39 to 49 and every later ask are recorded with their causes in the agents log `F:\GitHub Repos\RustTOS_agents\AGENT_LOG_2026-11-07_235708.md` and still need moving into the tracker file through a round.
2. The forward plan is Plan 2 (a gap analysis against TradingView, thinkorswim, E*TRADE, Webull and tastytrade, 87 rows, 8 phases): repo `docs/todo/2026-11-13_014831_plan_2_gap_analysis_five_platforms.md`. The steps A to P plans remain in `RustTOS_agents\plans`.
3. Rounds are named by letters (k through av by 2026-11-13) with tags `main-<date>-<letters>`; a round is workspace clippy, `check-all`, then `sharded-test --workspace --big` through the graphics card guard, about 20 to 25 minutes.
4. State at the 2026-11-13 restart and what to do next: [[project-rusttos-handoff-2026-11-13]].

**Update 2026-12-03:** ohjos-1c is no longer running. Round bn was run by hand by session ohjos-83 at the owner's
direct ask ("run a round to merge and install the reminders"), one branch only, because `rusttos_round --run` takes
every ready branch and has no option to limit it. Pattern: merge `--no-ff` with a commit-report message, then check,
clippy, repository rules, check-all and the sharded test through `rusttos-gpu-lock-6.exe --lane big`. Then fast forward
main in `F:\GitHub Repos\RustTOS` (main is checked out there), add an annotated tag and push atomically. Records go in
`rounds/main-<date>-<letters>_<stamp>Z/` and `merge_audit.jsonl`, and the install receipt in `C:\Users\ohjos\Machine`.
Hand installs of a supervisor service use the hold and release request files in `data/runtime/supervisor/requests`.
The `rusttos-install` pipeline refuses any commit that has no ledger entry from the round program. Round bm
(`RustTOS_agents/round-bm`, opened 2026-12-02 23:27 with no live owner, 3 test failures) was left untouched.

**Update 2026-12-04:** round bm was restarted from main and landed (tag main-2026-12-04-bm), then round bo landed six
branches (tag main-2026-12-04-bo, main a0627e3c). LESSON: the sharded test's own build on all cores crashed rustc
twice in rusttos-chart test programs; run `cargo test -j 6 --no-run --workspace` first, then the sharded test. After a
branch like telegram-formats (every send must use `framed_send!`) is merged, sends written later on other branches
fail `no_send_leaves_this_crate_without_its_frame`; frame them and add rows to SEND_SITES and docs/telegram_messages.md.
Still open: verify-pnl pair, levels-freshness, armed-orders, ironbeam-link, chart-redesign (37 branches inside it).

**Update 2026-12-06:** round bp landed (tag main-2026-12-06-bp); round bo installed by hand (receipt
`C:\Users\ohjos\Machine\install_round_bo_2026-12-06_165030.txt`). Feed watchdog, gateway clock, alert watch and the IBKR
recorder are NOT supervisor programs: they start from the HKCU Run list, so restart them with their exact Run command via
Win32_Process Create. The IBKR recorder refuses to start while Windows AC sleep is on (set to 30 min by the "AMD Ryzen
Balanced" plan); `RUSTTOS_ALLOW_SLEEP=1` overrides. Under 100% CPU the old supervisor started second copies of its
programs (326 client id clashes). Keep heavy builds off while installing. Full record:
`docs/worklog/2026-12-08_110420_session_rounds_bm_bo_bp_install_watchdogs.md` on branch agent/session-log-2026-12-08.

**Update 2026-12-09:** round bw landed agent/watchdogs (tag main-2026-12-09-bw, main 01222f3c) and
`rusttos-watchdogs` was installed as supervisor entry "watchdogs" (receipt
`C:\Users\ohjos\Machine\install_round_bw_watchdogs_2026-12-09_013057.txt`). Lessons: the supervisor's live table is
`data\config\supervisor.json` and it reloads on change (save a dated copy first; `json.dumps(indent=2)` plus a newline
keeps its layout); F: over 85 percent full, so round worktrees and build folders go on C:; the alerts crate's frame
test counts every `.send(` (even an mpsc channel) as a phone send, so name such a function in `UNFRAMED_ALLOWED`;
Git Bash `sed` strips CRLF from .bat files, copy launchers with byte-exact Python. Round worklogs ride on their own
branch (agent/round-bw-worklog) to a later round.

Related: [[project_rusttos]].
