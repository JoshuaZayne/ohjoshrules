---
name: project-rusttos-pivot-alerts-desktop
description: "RustTOS Quant Pivot Telegram alerts: ran only on the laptop until 2026-12-09, now a desktop supervisor job on the Level 2 capture month; hourly Level 2 summary sent by the depth watch"
metadata:
  node_type: memory
  type: project
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-09T22:09:19.077Z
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
3. `rusttos-install` refuses a commit with no green round in `RustTOS_agents/rounds/ledger.jsonl`; round bx (by
   hand, 4 jobs) was started 15:08 MST to land it, then install from main.

Related: [[project_rusttos]], [[project-rusttos-level2-devices-roadmap]], [[project-rusttos-deep-history]].
