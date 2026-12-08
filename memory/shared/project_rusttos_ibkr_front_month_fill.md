---
name: project-rusttos-ibkr-front-month-fill
description: "IBKR front month fill (owner 2026-12-06): run folder, release tag, what is merged, what is held by the F: 85 percent rule, the detached chain, open owner decisions"
metadata:
  node_type: memory
  type: project
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-12-08T16:25:43.945Z
---

Owner, 2026-12-06 about 21:50 MST: "yes fill the front month files, from history. make sure that any data gotten is
never lost and stored, and backed up to the data repo".

**Where:** run folder `C:\Users\ohjos\ibkr_front_fill_2026-12-06_220502` (scripts\, raw\ibkr_backfill\<stamp>\,
work\, phase2\, release\). Raw downloads go to the private repo JoshuaZayne/RustTOS-data-backup, release tag
`ibkr-front-month-fill-2026-12-06` (pack_release.py, make_readme.py, upload_release.py --add; 60 assets at
2026-12-08 09:24 MST). pack_release.py hashes and zips a snapshot copy of the record files since 2026-12-08 09:12
MST, because a stage still downloading grows its logs during a pack. Progress: `python -I scripts\progress.py <run folder>`. `work\raw_backups_before_merge.txt`
says which raw folders are already in the release and must not be packed again at merge time.

**State 2026-12-08 09:30 MST:**
1. Batches 1 to 7 merged into RustTOS's live IBKR history files (about 810,000 rows, every old row unchanged,
   dated backups and SHA-256 in phase2\batchN).
2. Stage D finished 2026-12-08 08:46 MST. Its 15 minute (folders 2026-12-07_094436, _111808), 5 minute
   (2026-12-07_174411, _185108) and 1 minute (2026-12-08_024618, _033007, _064203; 3,487,693 rows) downloads are
   backed up to the release, NOT merged. Time check of 08:48 MST: every covered 5, 15, 30 minute, 1 hour and 4 hour
   bar matched its 1 minute bars (no FAIL).
3. Stage R (the detached chain's last stage, started 08:46 MST, limit 3 h) re-pulls 2026-05-19 and 2026-09-01, lost
   to the plan_chunks holiday bug (see [[project-rusttos-deep-history]]); its folders get backed up the same way.
   The chain pauses itself 14:15 to 16:45 MST and for any other IBKR history program.
4. Merges are HELD because F: is over 85 percent full ([[feedback-builder-parallelism-and-resources]]); they run
   when F: is under 85 percent or the owner says go.

**Open owner decisions:** F: space (the unmerged ironbeam-link build folder, or merging above 85 percent); 309
merged daily bars whose high or low is the settlement outside the traded range (found once the 1 minute sessions
came in; 322 in all with 11 already in the live file before the fill and 2 left out; list
work\daily_ohl_mismatch_all_2026-12-08_085340.csv; recommended keep, since the archive's own older IBKR daily bars
look the same); whether to fill the next cycle months too (not started). The earlier "77 merged" count was wrong by
3 (74 merged, 4 already there); corrected in work\raw_backups_before_merge.txt.

**Why:** the owner wants every downloaded byte kept and backed up before it touches live data.
**How to apply:** back up each finished run's raw folders to the release first; merge only fill-only, with backups
and the old-rows check; never pack a stamp twice; stop the chain only with the command in the run's records.
