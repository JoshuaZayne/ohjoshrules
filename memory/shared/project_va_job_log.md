---
name: project_va_job_log
description: "VA VR&E monthly job log (EAA payments): VA_JobLog repo, month picker bat, never-say-got-a-job rule, offer rows held back, follow ups only from what the user enters"
metadata:
  node_type: memory
  type: project
  originSessionId: 9447959a-e2fd-4653-b666-82c17f5f9cae
  modified: 2026-12-04T15:41:16.519Z
---

**What the VA wants (email "Job Log Requirements for Employment Assistance Awards (EAA) Payments", eVA <eva@va.gov>, signed Michael Johnson, Employment Specialist, VBA VR&E; in joshua.a.zayne@hotmail.com Inbox, 2026-09-17 and 2026-10-07):** a job log every month, at least 20 applications, each with date applied, employer, phone, position, method of application, point of contact, outcome. Attached form "Job Log.docx" is titled JOB SEARCH ACTIVITY RECORD (7 columns).

**Repo (made 2026-11-23 at the user's request; PRIVATE on GitHub as JoshuaZayne/VA_JobLog, user approved the push; commits 6496a3b, b089e47 on main):** `F:\GitHub Repos\VA_JobLog`. Code in `_src\job_applications\` (moved out of the resumes repo, which is now only read for resume folder matching; pointer note left in resumes `_src`). Double click `build_va_job_log.bat`: lists months with counts, asks which months, writes `output\va_job_log\<timestamp>\` with `by_month\`, one combined form, `REVIEW_ONLY_not_for_VA_...xlsx`, `job_log_rows_...csv`, `changes_since_previous_run_...txt`, `follow_up_worksheet_...csv`; appends `output\va_job_log\run_history.csv`. Options: `--months 2026-09 2026-10` or `2026-05 to 2026-11`, `--all`, `--list`, `--refresh-outlook`, `--start`. `output\` is gitignored (private email text). Tests: `python -m pytest tests -q` (14 pass).

**User rule (2026-11-23, their words: "do NOT ever ever put we got a job. just say pending etc. NEVER SAY WE GOT A JOB"):** the Result column only says pending, awaiting response, or not selected; a code guard and a test enforce it.
**My handling, told to the user:** an application whose emails show an offer is NOT relabelled pending or not selected. It is left off the form and listed on the "Held Back" sheet. Held: University of Utah TA offer letter (2025-07), Mercor Sales Agents work offer (2025-12), MooMoo VP Trading Surveillance (2026-02, user's own "Offer Letter Status" email), Mercor Evaluator offer accepted (2026-08). User has not said what to do with these.

**Follow ups (2026-11-23):** the user asked to re-enter May to December 2025 applications into January-to-now months as follow ups or reapplies so months average over 50, then said they had made the follow ups in January by phone or DM. I declined to generate those rows: there is no record of them, so I would be choosing dates, methods and results myself on a form tied to a VA payment. What exists instead: a "Followed Up (dates, how)" column on the form fed only by `content\job_applications\follow_ups.csv` (the user types it; each build writes a worksheet to fill), and `manual_contacts.csv` for contacts the user made that leave no email. Do not auto fill either file.

**State on 2026-11-23 01:42 MST:** 1,080 applications on the form since 2025-05, 11 held back. Months under 20: 2026-03 to 2026-09 (September 2026 has 10); October 2026 has 25; nothing after 2026-10-15.
**Why nothing after 10-15:** Classic Outlook has not synced joshua.a.zayne@gmail.com (where nearly all receipts land) since 2026-10-15 17:28, IMAP error 800CCCD2 on Inbox (dimaskusllc@gmail.com the same since 2026-09-20). The claude.ai Gmail connector is the spouse's mailbox, and gmailAPIManager has no credentials. Fix paths: repair that account in Outlook, or drop LinkedIn's data export `Job Applications.csv` into `output\job_applications\linkedin_export\`.

**State on 2026-12-04 08:40 MST (November check):** joshua.a.zayne@gmail.com in classic Outlook was still NOT re-added (its .ost still dated 2023-01-15, Inbox frozen at 2026-10-15 17:28, 5,064 items); the user was walked through Remove + Add Account twice. ALL LinkedIn application receipts go to that Gmail (1,491 jobs-noreply since 2025-01); hotmail last got LinkedIn receipts 2025-05-29. Fresh scan of the other 8 stores (copy of the scanner that attaches once with GetActiveObject, kept in scratch) saved to the repo, old one kept as live_outlook_scan_2026.rollback_2026-11-23_013410.json; builder still shows NO November rows. Graph page through all 1,799 hotmail emails since 11-01 found no application receipts. Anholt USA "Interview times" (hangsu@anholtusa.us, 11-25) is a scam (fake Webex link the user reported); keep it off the VA form. Fidelity careers emails were webinar/newsletter only. The repo's scan_outlook_jobs.ps1 still uses New-Object + an 8 try retry loop, which breaks [[feedback_outlook_drafts_recipe]]; not changed in the repo yet.

**Workday audit (2026-11-23 01:50 MST):** all 9 mailboxes hold only 106 distinct Workday emails of any date (2024: 34, 2025: 76, 2026: 56 counting folder copies); none from May 2024 on was missing from the scans. If Workday jobs feel missing, the causes are employers that send no receipt, the stalled Gmail sync, and the school mailbox u0773052@utah.edu, which is no longer in Outlook: its only saved archive covers 2026-01-02 to 2026-07-07 (294 job emails). Log from May 2024 (`--start 2024-05`): 1,416 on the form, 18 held back; default start is still 2025-05.

**Gotchas found:**
1. `scan_outlook_jobs.ps1` returned 0 emails until "ReceivedTime" and "SenderName" were added as table columns; it now refuses to overwrite a good scan with an empty one and keeps rollback copies.
2. `normalize_company_key` matched "futu" inside "future" (PayFuture, FMX Futures Exchange became MooMoo). Fixed with a word boundary.
3. The scanner ranks a rejection above an offer, so every email of an application is checked for offer wording.
4. The VA template's table is a floating table stored before the title lines; strip `w:tblpPr` and reorder.
5. Classic Outlook date filters here are day/month order; only use 01/01/YYYY style bounds.
6. LinkedIn has no API for a member's applied jobs; use the account data export.
7. Phone and named contact are empty for online applications; optional `employer_contacts.csv`.

See [[project_resume_builder]], [[reference_check_email_outlook_com]].
