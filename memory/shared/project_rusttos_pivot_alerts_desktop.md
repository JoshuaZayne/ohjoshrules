---
name: project-rusttos-pivot-alerts-desktop
description: "RustTOS Quant Pivot Telegram alerts: ran only on the laptop until 2026-12-09, now a desktop supervisor job on the Level 2 capture month; hourly Level 2 summary sent by the depth watch"
metadata:
  node_type: memory
  type: project
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-09T23:04:06.865Z
---

Owner, 2026-12-09 about 13:35 MST: "doesnt seem like my quant pivot message are working, why? via telegram, also
every hour can we get a message giving a summary of the level 2 data we captured?"

**Cause found:** `rusttos-pivot-alerts` only ever ran under the LAPTOP's supervisor (ZayneSurface11; worklog
2026-11-26_063339). The desktop had no exe in `data/bin`, no supervisor job, no `data/alerts/pivot_hits`. The laptop
did not answer SSH on 2026-12-09 (both `SurfacePro` and `rlink-zaynesurface11` timed out on port 22). When pivot
texts stop, check which computer runs the program first.

**Changed (owner chose "Both, now"):**
1. Desktop supervisor job `pivot-alerts` added 2026-12-09 15:04 MST (`--home F:/GitHub Repos/RustTOS --port 4001`,
   client 8997); table copy `data/config/supervisor_before_2026-12-09_150434_pivot_alerts.json`. If the laptop's
   copy comes back, both computers text the same hit: ask the owner which one keeps it.
2. Branch `agent/depth-hour-summary` fa8f744d (D1540, D1541, sections 134, 135): the depth watch sends a Level 2
   summary a minute after each UTC clock hour (`depth_hour_summary.rs`, on `depth_stats::depth_hour_stats`;
   `--no-hour-summary` turns it off); the pivot alerts watch `depth_capture_month` (March 2027 from 2026-11-29), not
   the expiring front month.
3. `rusttos-install` refuses a commit with no green round in `RustTOS_agents/rounds/ledger.jsonl` (pass
   `--ledger-dir "F:/GitHub Repos/RustTOS_agents"` and `--target-dir` on C:; it builds with all cores, no -j). Round bx
   (by hand, 4 jobs, ledger lines written by hand like round bw) LANDED main 68b51568, tag `main-2026-12-09-bx`,
   15:52 MST (72,515 planned, 72,493 passed, 0 failed). Both programs INSTALLED 15:56 MST through rusttos-install
   (backups in `data/bin/backup/*_68b5156827a3_before_2026-12-09_155304.exe`). Verified: first Pivot text 16:00:11
   MST (6MH27 1 min L12), first hourly summary 16:01:04 MST.

Related: [[project_rusttos]], [[project-rusttos-level2-devices-roadmap]], [[project-rusttos-deep-history]].
