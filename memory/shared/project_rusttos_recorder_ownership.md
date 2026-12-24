---
name: project-rusttos-recorder-ownership
description: "RustTOS D1740 recorder check (LAN then SSH, MAC in texts, live board): installed on the laptop only 2026-12-23; desktop install waits; laptop Level 2 held and its Gateway closed"
metadata:
  type: project
---

Branch `agent/recorder-ownership` (f5d006b7, pushed, not merged). Installed on ZayneSurface11 2026-12-23 23:12 MST. DimaskusPC still runs the old programs, so the laptop's board says NOT KNOWN.
The laptop's `depth-focus` is held and its IB Gateway closed (owner approved), so it cannot take over until both are undone.

**Why:** two IB Gateways on one IBKR login knocked each other off on 2026-12-23; the owner said to install on the laptop first and never risk the computer that is recording.
**How to apply:** install on the desktop only with the owner's word, in the 15:00 to 16:00 MST break: three programs, the laptop's `data/settings/recorder_peer_key.txt`, and `records_level2`, `ssh_alias` SurfacePro and `lan_address` in `computers.json`. Working SSH aliases: `SurfacePro` (to the laptop), `dimaskuspc` (to the desktop). Never run `cargo fmt --all` in RustTOS: it rewrites 1,666 files. See [[project-rusttos-level2-devices-roadmap]].
