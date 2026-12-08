---
name: project-rusttos-ibkr-front-month-fill
description: "IBKR front month fill (owner 2026-12-06): run folder, release tag, what is merged, what is held by the F: 85 percent rule, the detached chain, open owner decisions"
metadata:
  node_type: memory
  type: project
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-12-08T10:00:28.373Z
---

Owner, 2026-12-06 about 21:50 MST: "yes fill the front month files, from history. make sure that any data gotten is
never lost and stored, and backed up to the data repo".

**Where:** run folder `C:\Users\ohjos\ibkr_front_fill_2026-12-06_220502` (scripts\, raw\ibkr_backfill\<stamp>\,
work\, phase2\, release\). Raw downloads go to the private repo JoshuaZayne/RustTOS-data-backup, release tag
`ibkr-front-month-fill-2026-12-06` (pack_release.py, make_readme.py, upload_release.py --add; 54 assets at
2026-12-08 02:58 MST). Progress: `python -I scripts\progress.py <run folder>`. `work\raw_backups_before_merge.txt`
says which raw folders are already in the release and must not be packed again at merge time.

**State 2026-12-08 03:00 MST:**
1. Batches 1 to 7 merged into RustTOS's live IBKR history files (about 810,000 rows, every old row unchanged,
   dated backups and SHA-256 in phase2\batchN).
2. Stage D 15 minute (folders 2026-12-07_094436, _111808) and 5 minute (2026-12-07_174411, _185108) downloads backed
   up to the release, NOT merged; every covered 15 and 5 minute bar matched its 1 minute bars.
3. A detached chain (run_detached_chain.sh, started 2026-12-07 11:38 MST; limits: chain 30 h, stage D 24.5 h, stage R
   3 h, 3 hours blocked stops a stage) keeps downloading to C: only: stage D 1 minute (from 2026-12-08 02:46), then
   stage R (re-pulls 2026-05-19 and 2026-09-01, lost to the plan_chunks holiday bug, see
   [[project-rusttos-deep-history]]). It pauses itself 14:15 to 16:45 MST and for any other IBKR history program.
4. Merges are HELD because F: is over 85 percent full ([[feedback-builder-parallelism-and-resources]]); they run
   when F: is under 85 percent or the owner says go.

**Open owner decisions:** F: space (the unmerged ironbeam-link build folder, or merging above 85 percent); 77
merged daily bars whose high or low is the settlement outside the traded range (6AZ26 41, 6JZ26 19, 6EZ26 17;
recommended keep); whether to fill the next cycle months too (not started).

**Why:** the owner wants every downloaded byte kept and backed up before it touches live data.
**How to apply:** back up each finished run's raw folders to the release first; merge only fill-only, with backups
and the old-rows check; never pack a stamp twice; stop the chain only with the command in the run's records.
