---
name: feedback-rusttos-per-computer-dictionary
description: "RustTOS: keep a dictionary of computer name to what code/programs that computer runs (owner 2026-12-10), so a program like pivot alerts never runs on two computers or on none"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-10T15:59:46.968Z
---

Owner, 2026-12-10 about 09:00 MST (while the hourly touch tables and the 15:00 data receipt were being built):
"remember to have a dictionary to know what code to use per computer".

**Why:** the Quant Pivot texts stopped because `rusttos-pivot-alerts` ran only on the laptop (ZayneSurface11) and
nobody could see that from the desktop (DimaskusPC); after it was added to the desktop, both computers could text the
same hit. Each computer has its own `data/config/supervisor.json` and nothing in the repo says which computer should
run what. Only `message_frame::this_computer()` (the host name) exists.

**How to apply:** when adding or moving a program, job or phone sender in RustTOS, put it in one per computer
dictionary (computer name to the programs, jobs and IBKR client ids it runs; desktop DimaskusPC, laptop ZayneSurface11,
Pi) and have code look itself up there instead of assuming. As of 2026-12-10 the dictionary is NOT built yet: the
form was put to the owner with the go live question for branch agent/hourly-touch-table. Related:
[[project-rusttos-pivot-alerts-desktop]], [[Cross-device path handling preference]] (the older Python device_paths.py
loop for paths), [[feedback-one-worktree-per-session]].
