---
name: project-rusttos-touch-tables-and-receipt
description: "RustTOS 2026-12-10: hourly AEMA touch tables of the Level 2 books (depth watch, client 8990) and the 15:00 daily data receipt (rusttos-data-receipt job); what is live and what waits"
metadata:
  type: project
---

Owner 2026-12-10: hourly "taloried ACII table" of AEMA touches on 1,2,4,6,12,24 hr for each Level 2 book; and "every
day at 1500 ... summary of the full days data captured, and data sizes pushed to the data repo, and then a reciept".

1. Round by LANDED main edd50d44 (tag main-2026-12-10-by, 72,524 planned, 0 failed). INSTALLED 09:34 MST through
   rusttos-install: depth watch (sends a `<pre>` table message after the hourly summary, D1542) and
   rusttos-data-receipt (new supervisor job `data-receipt`, 15:00 every day, D1543; job table copy
   `data/config/supervisor_before_2026-12-10_093211_data_receipt.json`). First live tables 17:05:21 UTC.
2. Found live: reading the tables takes ~4 min 15 s for three books and held the summary back. Fix D1545 on branch
   agent/touch-table-after-summary 7e32e015 (pushed, NOT landed or installed as of 13:31 MST).
3. Receipt "data repo" = private GitHub backup repo in data/settings/backup_repo.txt; it vouches by the intraday
   upload ledger (moves only after GitHub lists the zip) plus GitHub's own release listing; receipt CSVs in
   data/reports/data_receipts/ (a trial file set aside in data/reports/data_receipts_trials/).
4. Computer dictionary: see [[feedback-rusttos-per-computer-dictionary]] (round bz, main 8047f24c).

Related: [[project-rusttos-pivot-alerts-desktop]], [[project_rusttos]].
