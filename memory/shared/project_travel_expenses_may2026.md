---
name: project_travel_expenses_may2026
description: "Travel_expenses repo (F:\GitHub Repos\Travel_expenses, private GitHub): May 2026 trip done; per trip folders under trips/ since 2026-12-09"
metadata: 
  node_type: memory
  type: project
  originSessionId: 1b737734-5063-4aa8-9b83-fa47a43e091d
---

**Summary moved from the memory index (2026-11-08):** Travel expense report for the May 10-22 2026 Jersey City NJ trip; repo Travel_expenses, Delta+Sonesta amounts still pending

Travel expense report for the **May 10 to 22, 2026** Jersey City NJ trip. Repo: `~/repos/Travel_expenses`. Builder: `scripts/build_report.py`. Output: `output/Travel_Expense_Report_<timestamp>.xlsx` (tabs: All Expenses, Daily Summary, Category Summary). Roadmap: `~/repos/CodeMapping_Brain/content/roadmaps/2026-05-28_205800_travel-expenses-may-trip.md`.

Source PDFs (17 Uber Eats food receipts) live in `iCloudDrive/Documents/MooMoo_/TRAVEL TRIP RECEIPTS 10-22 MAY 2026`, copied into `receipts_pdf/`. Meals = $783.37. 3 Uber rides from Gmail = $115.29 Ground Transport. Confirmed total = $898.66.

**COMPLETE.** GRAND TOTAL $6,539.45 = Meals $783.37 (17 Uber Eats PDFs) + Ground Transport $115.29 (3 Uber rides) + Airfare $1,222.80 (Delta round-trip SLC<->EWR $1,132.80 net + 2x checked bag $45) + Lodging $4,417.99 (Sonesta Simply Suites Jersey City, 12 nights: $1,352.85 + $3,065.14). Amex booking EJQSYH charged $1,156.80 then credited -$24.00 = $1,132.80 net (matches Delta receipt). Delta SkyMiles #9162239488; Sonesta Travel Pass #145824262; Sonesta confs 31948SG129260 + 31948SG129918, itin 5157B37726830; ticket # 7439150311. Final 6-tab Excel: All Expenses (+From/To/Email Sent), Daily Summary, Category Summary, Email Receipts, Attachments & Photos, Trip Info & Members. All receipts saved to email_receipts/ as HTML+PDF; Amex e-ticket PDFs in email_receipts/attachments/.

**KEY LESSON (reusable):** the Delta/Sonesta mail lived in Microsoft accounts (joshua.a.zayne@hotmail.com, ojoshrules@hotmail.com) used via "New Outlook for Windows", which exposes NO MAPI/COM and keeps NO local cache, so `New-Object -ComObject Outlook.Application` only saw the classic-Outlook profile (utah.edu). Signed-in MS accounts are listed at HKCU:\Software\Microsoft\IdentityCRL\UserExtendedProperties. Fix: add the account to CLASSIC Outlook (File > Add Account); then COM reads it. Use date-restricted keyword search, not item-by-item over thousands of messages. Related: [[feedback_icloud_caution]], [[feedback_no_dashes]], [[feedback_file_timestamps]].

**UPDATE 2026-12-09:** repo now cloned at `F:\GitHub Repos\Travel_expenses` (was not on disk; GitHub JoshuaZayne/Travel_expenses). New config driven builder `scripts/build_trip_report.py trips/<folder>` reads `trips/<folder>/trip.json`; shared Uber Eats parsers moved to `scripts/receipt_parsing.py` (May still $6,539.45). Trip 2: `trips/2026-11-29_to_2026-12-03_New_York_Jersey_City` = $3,691.57 (Delta UJBNJR $1,444.80, Sonesta KPRAXO $1,797.99, 2 Uber rides $185.36, 6 meals $263.42). Left UNCOMMITTED pending the user's OK. Employer expense system is Rippling (receipts@rippling.com rejected joshua.a.zayne@hotmail.com as an unknown sender). The user saves Uber receipts as PDFs in Downloads with names like dinner29NOV2026.pdf. Amex Travel booking emails (trip confirmations, sales receipts) go to joshua.a.zayne@hotmail.com.

**UPDATE 2026-12-09 later:** added `Make_Trip_Expense_Report.bat` (asks dates, place) running `scripts/find_trip_receipts.py` (Downloads/Desktop + Hotmail via Graph, OCR via Tesseract with rotation tries, copies into trips/<folder>/receipts/<category>, never duplicates) then `build_trip_report.py`. Six categories fixed by the user: Airfare, Bag Fees, Hotel, Uber Rides, Food (Breakfast/Lunch/Dinner/Dessert per day), Misc Work Expense. User wants the repo independent of every other repo: own sign-in at %LOCALAPPDATA%\Travel_expenses\graph_refresh_token.dat, scripts/graph_token.ps1. NY trip now $3,326.75: hotel = night of Nov 29 on Amex KPRAXO (user said only Sunday was charged there; $449.50 is 1/4 of $1,797.99, to confirm on statement) + Sonesta folio 105341 $892.17 for Nov 30 to Dec 2 (photo). User emails receipt photos from joshua.a.zayne@hotmail.com to joshua.a.zayne@gmail.com. OCR misreads split checks and subtotals, so photo entries are checked by eye. Still uncommitted pending the user's OK.
