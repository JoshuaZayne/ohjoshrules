---
name: project-rusttos-recorder-ownership
description: "RustTOS D1740 to D1742 (recorder check, one hourly workbook, wall texts, private values in .env): installed on the laptop only 2026-12-24; desktop install waits; laptop Level 2 held and its Gateway closed"
metadata:
  type: project
---

Branch `agent/recorder-ownership` (bc282a68, pushed, not merged). Installed on ZayneSurface11 2026-12-24 01:58 MST (D1741 one hourly xlsx from one sender with named tables, D1742 private values only in `.env`). DimaskusPC still runs the old programs, so the laptop's board says NOT KNOWN.
The laptop's `depth-focus` is held and its IB Gateway closed (owner approved), so it cannot take over until both are undone.

**Why:** two IB Gateways on one IBKR login knocked each other off on 2026-12-23; the owner said to install on the laptop first and never risk the computer that is recording.
**How to apply:** install on the desktop only with the owner's word, in the 15:00 to 16:00 MST break: the supervisor, recorder-board, depth-rotation and every program that sends texts, the laptop's `data/settings/recorder_peer_key.txt`, and `records_level2`, `ssh_alias` SurfacePro and `lan_address` in `computers.json`. Working SSH aliases: `SurfacePro` (to the laptop), `dimaskuspc` (to the desktop). Never run `cargo fmt --all` in RustTOS: it rewrites 1,666 files. See [[project-rusttos-level2-devices-roadmap]].

State since 2026-12-24 10:20 MST: see [[project-rusttos-todo-2026-12-24]].
