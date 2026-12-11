---
name: project-cc-spend
description: "Yearly_and_monthly_spend_per_CC repo: AMEX and Fidelity spend analysis to Excel, how to run it (Python version, iCloud sync, income accounts), statement intake dropbox and parsed accounts"
metadata:
  node_type: memory
  type: project
---

Merged 2026-12-07 from 3 memories: project_cc_spend_analysis, project_spend_analysis_cc, project_spend_intake_and_accounts.

## project_cc_spend_analysis

Summary: Yearly_and_monthly_spend_per_CC repo — AMEX + Fidelity spend analysis to Excel, private GitHub
Origin session: 820f93ef-faa6-419f-8b21-1800a569b535

Repo `~/repos/Yearly_and_monthly_spend_per_CC` (PRIVATE GitHub:
github.com/JoshuaZayne/Yearly_and_monthly_spend_per_CC). Analyzes credit-card +
bank spend per year/month/card and exports an Excel workbook.

**Sources** (copied out of iCloud `~/iCloudDrive/Documents/Credit Card Annual` into
`source_documents/`): AMEX Charles Schwab Platinum monthly statements (2026 Jan-Jun)
+ `YearEndSummary_2025.pdf` (full-year 2025, authoritative); Fidelity Visa (...1012)
CSV exports `Credit Card - 1012_*.csv` (Date,Transaction,Name,Memo[MCC],Amount);
Fidelity bank `transactions.CSV` (Date,Desc,Amount). Credit reports ignored.

**Parsers** in `src/parsers/`: `amex_pdf` (handles BOTH statement layouts — older
graphical Jan-Apr w/ ⧫ markers + newer May+; extracts charges by sign+desc, reconciles
to stated totals), `amex_yearend` (2025 txn detail w/ charge-vs-credit by word x-position,
threshold x1~520; + official category table), `fidelity_cc_csv` (col auto-detect + MCC
from Memo), `fidelity_bank_csv`. Categorizer `src/categories.py` = keyword rules + MCC
fallback; is_subscription forced True only when category=="Subscriptions".
Entry point `build_report.py` -> `output/Spend_Analysis_<ts>.xlsx` (14 sheets incl
Credit Cards, AMEX 2025 official, Bank Accounts, By Category x Year, Category x Month,
By Card x Category, Top Merchants, Recurring, Subscriptions, Utilities, Food, Monthly,
All Transactions) + `output/Spend_Trends_<ts>.md` (post-build hook; also `generate_trends.py`).
Tables carry TOTAL rows/cols. Recurring purchases show Card(s)=AMEX/Fidelity/Both per
year & per month. 2025 AMEX from year-end, 2026 AMEX from monthly statements (filtered
to year==2026 to avoid Dec-2025 double-count). Grand CC spend $106,557.56.

`validate.py` = 71 numerical reconciliation checks (tol $0.01): grand spend ties across
all aggregations, TOTAL rows == column sums, category pivot==detail, AMEX per-statement
charges==stated, AMEX 2025 net==$19,036.35 official, bank net, subs total. build_report
prints a quick reconciliation line each run. Gotchas found via checks: Venmo card-funded
transfers ARE spend but payment-reversals/returned-payment-fees are NOT; generic "market"
rule shadowed "AMAZON MARKETPLACE" (added high-priority retail-brand rules before grocery).
Uncategorized spend ~1.9% ($2,021, 6 one-offs). New hobby categories: Powersports &
Offroad, Firearms & Shooting, Tools & Hardware, Recreation & Sports, etc.

**iCloud gotcha** [[feedback_icloud_caution]]: cloud-only placeholders COPY AS NULL
(all-zero) files and reads time out; must verify non-zero content before trusting a copy.
`refresh_from_icloud.py` re-pulls with that verification. 4 non-essential files never
hydrated (2 credit reports, 2 redundant) — see source_documents/_PENDING_REDOWNLOAD.md.
Roadmap: CodeMapping_Brain/content/roadmaps/2026-06-28_235815_yearly-monthly-cc-spend.md

## project_spend_analysis_cc

Summary: Running the Yearly_and_monthly_spend_per_CC repo — Python version gotcha, iCloud sync, and the two bank income accounts
Origin session: 6a2630be-b2cc-47a1-892a-0fa2a7eeee2c
Modified: 2026-09-21T15:17:54.027Z

Repo `Yearly_and_monthly_spend_per_CC` (cloned at `C:\Users\ohjos\repos\Yearly_and_monthly_spend_per_CC`) parses AMEX + Fidelity + Schwab statements into an Excel spend/income workbook.

**Layout changed (pulled 2026-09-21, origin/master 0c9b948):** root `validate.py` is gone; entry points are now under `scripts/` (`run_pipeline.py` / `run_pipeline.bat` master runner, plus `build/ intake/ sync/ validate/`), with `CLI_REFERENCE.md` documenting all CLIs. Local branch `review-fixes-2026-07-12` still holds one UNPUSHED commit `18ac3fa` (replace duplicated helpers with imports) not yet on master.

**Python gotcha:** the code uses 3.10+ syntax (`str | None`), but this machine's default `python` is 3.9. Run everything with **`py -3.13`** — pandas/openpyxl/pdfplumber are installed there. `build_report.py` builds the workbook + trends md; `validate.py` runs the reconciliation suite (should be all-pass).

**iCloud source docs** live at **`F:\iCloudDrive\Documents`** on the desktop (drive-letter mount). Note a stale, empty `C:\Users\ohjos\iCloudDrive\Documents` mount also exists — `sync_check_icloud.py` scores candidate mounts by folder content so it picks F: automatically. Relevant folders: `Credit Card Annual`, `Bank Statements` (Amex/Charles Schwab/Fidelity), `Mortgage Statement` (Freedom Mortgage, ~$2,079.94/mo P&I), `VA LES Statements` (VA GS-civilian pay stubs), `VA W2s`. Run `python sync_check_icloud.py [--copy]` to mirror new iCloud docs into `source_documents/` so the repo isn't iCloud-dependent.

**Income model:** two Bank accounts feed money-in analysis — Fidelity Cash/Bank (VA disability/education benefits, VACP/VAED TREAS) and Charles Schwab Checking …086 (VA civilian DFAS salary + allotments). `classify_inflow` splits deposits into true income vs transfers between the user's own accounts. See [[project_thinkscript_version_tracking]] for the commit-each-change habit — same applies here (private repo tracks source_documents + generated output).

**iCloud moved → local-mirror fallback (2026-07-04):** the live `F:\iCloudDrive\Documents` is now EMPTY (the [[project_icloud_reorg]] moved most of it to `.Trash`). `config.find_icloud_documents` was hardened with a try-block + fallback to the local reorg mirrors `~/iCloudReorg/stage_raw_mirror_*/Documents`, newest full mirror first (**v2** over v1; live-only v3 scores 0 subfolders and is skipped). So the pipeline runs entirely from local copies now — no iCloud needed. `sync_check_icloud.py --copy` pulls from whichever mirror the resolver picks.

**Coverage guard (2026-07-04):** `analyze.housing_gap_months(df)` = single source of truth for interior months missing the mortgage (~$2k/mo anchor fixed cost) → Fixed/Expenses understated = data gap, not low spend. Shaded red in notebook sections 018/050/080 and the Excel Income-vs-Expenses chart. Known unfilled gap: **Fidelity 7832 checking Dec 2023–Jun 2024** (statements not local; `transactions.CSV` starts 2024-07 — needs a fresh Fidelity export). One-command refresh: `launch_notebooks_fresh.cmd`.

**RESOLVED (2026-07-12):** the 101-duplicate `validate.py` failure is GONE — a fresh `py -3.13 build_report.py` rebuild collapsed it (dedup now clean; validate = **150 checks, 0 failed**). validate's duplicate gate was also rewritten to threshold on EXCESS rows (Σ Times-1), not group count.

**Duplicate-CSV gotcha:** `source_documents/accounts/Charles Schwab (5086)/` currently holds TWO overlapping exports (`Main_Checking_XXX086_..._20260703-043117.csv` AND `...-193519.csv`). Every 2026 Schwab deposit appears twice in RAW records ($124,286 doubled); `analyze.dedup_transactions` correctly collapses to one (~$62k money-in / $56.5k income). Harmless (dedup handles it) but redundant — delete the older CSV to declutter. NOTE: an earlier stale export claimed 2026 income ~$124k; the real deduped figure is ~$68k, and it's INCOMPLETE (Fidelity 7832 shows only ~$7k of 2026 disability — most VACP disability deposits aren't imported → captured income badly understates true income; a coverage gap, not a bug).

**Projection code corrected (2026-07-12), `src/analyze.py` PROJ_* block (~line 1897):** now models MFJ 2025 OBBBA — std deduction 31,500, child credit 2,200/dep, and a NEW `PROJ_HSA_FAMILY=8550` pre-tax+FICA-exempt line (was missing). VA disability set to **$4,646.32/mo** ($55,755.84/yr, tax-free). Result: TOTAL TAX $28,872.72, NET incl. disability $221,833.11 ($18,486.09/mo). `_proj_effective_tax_rate(streams=...)` is now stream-scoped so pre-FUTU months (FUTU starts 2026-03) aren't taxed at the FUTU-inclusive rate. Tax math + income-vs-transfer split + housing imputation now covered by tests (`tests/test_projection.py`, `test_summaries.py`; suite = 65 passing).

**INCOME GAP RESOLVED (2026-08-02):** the long-standing "2026 VA disability missing / captured income badly understates true income" problem was NOT a bug — the VA deposits **moved accounts**. VACP/VAED TREAS deposits land in Fidelity **7832 checking through Aug 2025**, then in Fidelity brokerage **Z40-457979 from Sept 2025 onward**, which had never been imported. Adding `fidelity_investment_pdf` recovered **2026 VA benefits $0 → $31,618.62** and 2025 $48,817 → $66,784; total income 2025 +$19,304 and 2026 +$32,355. Z40 also pays the MACU 2nd mortgage ($374.57/mo), T-Mobile, and **United of Omaha life insurance $29.03/mo** (that stream runs Sept 2023 → now and was previously miscategorized as "Other Outflow"; 25 old rows were corrected to Insurance). Note **Freedom Mortgage ($2,079.94) genuinely stops after 2025-10-30** in the ledger — it is covered via `_invoice_fill_expenses` from the mortgage statements, not missing. See [[project-cc-spend]] for the Fidelity organizer.

**2024 BLACKOUT RESOLVED (2026-08-03):** the report showed **$0 spend for all of 2024** and only 30/44 months of card coverage. Cause was NOT missing documents — the NavyFed ANNUAL SUMMARY statements were already in `source_documents` but parsed to 0 rows (see [[project-cc-spend]]). Card coverage is now **54/55 months** (only the data edge missing) and card spend $172,322 → $327,604. `recurring_income_gaps` was also rewritten: it now matches a stream by CATEGORY+amount (so an account move is not reported as lost income), uses a **count-based shortfall** instead of date-window matching (VA pays on the last BUSINESS day, so two payments can land in one calendar month and none in the next — the old logic called that a gap), ignores sub-$25 dividend dust, and labels each row "still arriving" vs "STOPPED". Output went from 17 rows (mostly false) to 5 real ones.

**HISTORY EXTENDED TO 2018 (2026-08-03):** ledger now **7,363 rows / 24 accounts / 2018-05-31..2026-07-02**, card coverage **78 of 79 months**. Four sources that were on disk but unread: the VA.gov payment CSV (+$199K of VA benefits, 2018-2021 previously $0), the NavyFed `annual/` subfolder (2020-2021 cards **1926** and **5888**, ~1,700 rows — the loader now `rglob`s and the parser accepts the older "Year-End Credit Card Summary" header where credits carry a LEADING minus instead of a CR suffix), AMEX National Bank savings, and Schwab's Apr-2024 statement. **Double-count trap:** merging Schwab's `Bank Statement_*_086.PDF` wholesale DOUBLED that account's income (they overlap the CSV and word descriptions differently) — they are now restricted to months with no data at all. validate = 204 checks, 0 failed.

**Other 2026-07-12 fixes:** `annual_summary`/`budget_summary` now IMPUTE the missing mortgage for interior housing-gap months (median housing × gap months) so net/savings aren't optimistic; category rules fixed (Target→Shopping not Groceries, bare "market" removed); NavyFed-CC parser now captures refunds/`CR` (signed), keeps its `ref`, and warns on zero-txn statements (loader handles signed amounts + cache `_v=2`); Fidelity-CC signs per-file via `meta["debit_is_positive"]`; new **`ICLOUD_REORG`** env override + Linux/Pi `ICLOUD_DOCS` note in `config.py`. Still UNCOMMITTED.

## project_spend_intake_and_accounts

Summary: document dropbox and how to add statements
Origin session: a9e289a4-d2cb-453d-8b06-5e7ae5ca6722
Modified: 2026-11-01T09:56:31.806Z

**Summary moved from the memory index (2026-11-08):** Document intake dropbox + the parsed-account/statement structure in the Yearly_and_monthly_spend_per_CC repo (how to add new statements and have the report build off them)

Repo: `C:\Users\ohjos\repos\Yearly_and_monthly_spend_per_CC` (private GitHub JoshuaZayne/…, default branch **master**, runs on **Python 3.13** only — the Windows Store install; conda base 3.14/3.9 lack pyarrow / are too old).

## Adding new documents — the intake dropbox
Drop ANY statement/CSV/PDF into `source_documents/_inbox/`, then:
```
py -3.13 -m spend_report.data_io.intake            # route it (add --dry-run to preview)
py -3.13 -m spend_report.orchestration.report_builder
```
`spend_report/data_io/intake.py` identifies each file by its **content** (not filename), renames it to the standard convention, and moves it to the right per-account folder. Parsers all glob their folders, so the next build automatically incorporates it — no config/accounts.json edits needed. Unrecognized files are left in the inbox and listed. The inbox is gitignored except README.txt.

**Fidelity downloads need their own router** (intake does NOT handle them):
```
py -3.13 -m spend_report.data_io.fidelity_statement_organizer          # dry run
py -3.13 -m spend_report.data_io.fidelity_statement_organizer --move   # sweeps ~/Downloads
```
Fidelity names every statement `Statement<MMDDYYYY>.pdf`, so downloads collide as `Statement12312025 (3).pdf` — the **`(n)` suffix means a DIFFERENT ACCOUNT or granularity, never a copy**. Never dedupe these by filename or byte hash: a re-downloaded statement has different PDF metadata but identical text, so the organizer compares **extracted text**. It also skips quarterly/year-end reports at load time because they restate the same activity as the monthlies (only monthly statements feed the ledger).

## Citi card + Schwab 086 gap fill + Dallas trips (2026-11-01)
**Citi Costco Anywhere Visa** = account `CITI-CC`, parser `citi_cc_csv`, folder `accounts/Citi Credit Card/`. Citi downloads arrive as `Year to date.CSV`; intake detects them by header and renames to `Citi_CC_<first>_to_<last>.csv`. Citi writes amounts UNQUOTED with thousands commas (`-$ 1,186.53`), so plain csv/pandas breaks; Olivia's card member name is OLIVIA BURDETTE. Windows gotcha: never glob `*.csv` AND `*.CSV` (same file twice, doubles rows past `_dedup_cc`).
**Schwab 086 PDFs:** intake names them `Bank Statement <date>.pdf` (space) while Schwab names them `Bank Statement_<date>_086.PDF`; the loader now reads both, and gap-fills dates OUTSIDE the CSV's span within a month (the CSV ending 2026-07-02 used to hide all of July). `ls | tail` hides the space-named files (space sorts before underscore).
**Dallas trips** (Jun 19-22, Jul 29-Aug 1 2026): `scripts/build/trip_spend_dallas_2026.py` -> `output/Dallas_Trips_Jun_Jul_2026_<ts>.xlsx`. June = Thompson Dallas by Hyatt (AMEX FHR DIRRZZ, $353.32/night base, $1,082.52 net) + Alamo via Costco Travel C493900010 ($176.43). July lodging and rental (Enterprise, per ERACTOLL) NOT found in any card or mailbox; Citi COSTCO TRAVEL $496.24 on 2026-07-20 is the unverified candidate. Booking mail lives in Outlook SUBFOLDERS (`Inbox\Shopping`, `Inbox\Banks\American Express`): search recursively, and build Restrict dates with `(Get-Date ...).ToString('g')` because the PC's locale reads `06/05` day-first. Frontier mail goes to Olivia's Gmail (the connected Gmail).
**Categorization (2026-11-01, commits a2bc72c + 994d5ab):** uncategorized card spend all years 2.6%, 2025 0.3%, 2026 0.6%. Reconciliation now FAILS if any year >= 2025 exceeds 5% (it used to only print [info], which let 2026 drift to 10.3%). TSP payouts are transfer_in (not income; 2026 income $141,407), Citi payments are Card Payment, AMEX "RETURNED CHECK/DECLINED BANK" is a payment reversal (not spend). Canonical names only: "Firearms & Shooting Sports", "Education & Professional". Before adding a rule, replay it against the ledger to see what it would re-file (a "brooker" keyword stole a DoorDash order). A punctuation-insensitive match pass was tried and rejected (tiny gain, false positives).
**Another tool edits this repo concurrently** (2026-11-01 it deleted Fidelity Visa folder files as dupes); verify each deletion by byte/text/row content before committing. Two it deleted were NOT dupes and were left uncommitted: `1012_2025_AAS.csv` and the hand-annotated `Fedility Credit Card - 1012_11-05-2024_12-09-2025.csv`.

## AMEX card folders (updated 2026-10-31)
`accounts/AMEX (Joshua & Olivia)/monthly/` = the ONLY card PDFs the ledger reads (`load_amex` globs `monthly/*.pdf`), now 2026-01-14..2026-10-14. `screen_reader_versions/` = AMEX "Screen Reader Optimized" re-downloads of May-Sep 2026: different bytes but identical parsed transactions, so intake's byte-hash dedupe misses them and would OVERWRITE the same-named file in `monthly/`; compare `amex_pdf.parse()` output first. `activity_csv/<closing>_activity.csv` = AMEX website CSV exports per cycle (not parsed; tie to PDFs to the cent; carry card member 31005/31013/31021, merchant city/zip, and airline passenger/ticket/From/To): use them for trip lookups. Fidelity Visa 1012 data stops 2026-06-24 (needs fresh export). Antigravity has a repo nav rules file at `.agents/rules/repo-quick-navigation.md`. Ad hoc questions: read newest `output/report_<ts>.parquet` instead of rebuilding (~7 min).

## Parsed accounts & their folders (each has its own parser + a sheet)
- **Schwab brokerage** (`accounts/Charles Schwab Brokerage - <name> (<suf>)/Brokerage Statements/<YYYY-MM-DD>.pdf`): Pure Gains (620), Insurance (604), Options (765), Vehicles (060). Parser `schwab_brokerage_pdf`.
- **Schwab futures & forex** (same account folders, `Futures & Forex/` subfolder): futures accts TDAGZ578(→765)/SCHAE608(→060), forex FX495194011(→765)/FX61464060(→060). Parsers `schwab_futures_pdf`, `schwab_forex_pdf`, `schwab_futures_1099b_pdf`. 1099-B Section-1256 gains are folded into the tax projection.
- **Schwab bank** (`schwab_bank_pdf`, wired into the ledger): Main-Vehicles checking …086 (in `Charles Schwab (5086)/csv/`), Pure Gains checking …565, Savings …630. Deposits into 565/630 are OWN-account transfers (parking for interest), NOT income.
- **Monetary Metals** (`documents/Monetary Metals/<YYYY-MM>.pdf`, `monetary_metals_pdf`): gold+silver held under **Dimaskus LLC**.
- **TSP** (`documents/TSP/`): the InvestmentActivityDetail CSVs are contributions (`tsp_csv`); the participant-statement PDFs carry the BALANCE (`tsp_statement_pdf`) — Uniformed Services (military) + Civilian plans.
- **Fidelity brokerage** (`fidelity_investment_pdf`, added 2026-08-02): ONE "INVESTMENT REPORT" PDF covers MANY accounts — Z28-754409, Z32-368439 (cash mgmt), Z35-177267, Z40-457979 in `accounts/Fidelity Investments (Joshua portfolio)/`, plus the joint Z31-887703 in its own folder. Dormant/no-activity: IRAs 244-968051, 244-968071, 249-671391, HSA 259-199580, UTMA Z29-743185 (Alaira), Z29-743190 (Agreius), Z34-206237 (Zavier).
- **Fidelity Crypto** (`fidelity_crypto_pdf`): accounts 8291498726 (Joshua) and 8065197254 (Olivia) — both **$0.00 in every statement**, dormant.
- **VA.gov payment history** (`va_payments_csv`, `source_documents/VA Payments/`): the AUTHORITATIVE record of every VA benefit payment 2018-2026 and the only source for 2018-2021. **FILL-ONLY** — `load_va_payments` runs LAST and adds a payment only when no VA-benefit deposit was already captured within ±10 days / 2%, and each captured deposit is CONSUMED by the first match (two genuine payments a day apart, retroactive + recurring, must both survive). Ledger reconciles to the file at **$0.00 in all 9 years**.
- **AMEX National Bank savings** (`amex_bank_pdf`, accounts 8069 + 2574): the PDFs in `accounts/AMEX (Joshua & Olivia)/statements/` are BANK statements, not card statements. Deposits are booked as `transfer_in` (parking), NOT income — VA money lands here and is already counted via the VA.gov record.
- **NavyFed ANNUAL SUMMARY** (`navyfed_annual_pdf`, added 2026-08-03): NFCU mails a yearly summary under the SAME `*_VISASTMT.pdf` / `*_MCSTMT.pdf` name as the monthlies, but with a "Transaction Detail" layout instead of a monthly activity block. `navyfed_cc_pdf` found no anchor and returned **0 rows**, silently losing whole years. Cards seen only here: **9538** (2023-2024), **5893** (Mastercard, 2022), plus 7084 (2022) and 7531 (2025). Parsing them added **1,584 rows / +$155K card spend** and filled the 2022-2024 hole. Gotchas: a negative category total prints as `-$673.01` (sign BEFORE the `$`), and rows end in `CR` (credit) or `PY` (payment).

## Net Worth sheet (the rollup that ties balances together)
`analyze.net_worth_summary()` shows every account's LATEST balance — from the PARSED statement where we have one (`Source = statement`), else the accounts.json Dec-2025 snapshot (`Source = accounts.json`). accounts.json is grouped by category (`checking/savings/investment/business/kids/retirement_tsp_hsa`, no flat `accounts` key). To make a snapshot account live: add its statement + parse its balance (like TSP/086 were) and add its number to `parsed_numbers`. See [[project-cc-spend]].

## Statement packet for the employer + Apex accounts (2026-12-09, commit 2cb55fa)
Repo now lives at `F:\GitHub Repos\Yearly_and_monthly_spend_per_CC` (master). The owner forwards bank and broker statements to his job: `py -3.13 scripts/export/build_statement_packet.py` COPIES every statement PDF to `~/Records/Statement Packets/Statement_Packet_<ts>/` as Brokers|Banks|Credit Cards / institution / account, with an INDEX csv; rerun it after filing new statements (add a rule in `build_rules()` for any new account; it warns on folders with no rule). Public has TWO Apex accounts: 5LV-74759 brokerage and **5OT-51609 cash account** (folder `Public - Apex Cash (5OT51609)`, inferred, owner not yet asked); intake now routes Apex by the statement's OWN account header and names files by period end. Chase `_1446`/`_8854` downloads are the same consolidated statement; JPM `_<acct>_<hash>` files are COMBINED statements (now `_combined.pdf`). Dupes are judged by extracted text, never by name.

## Work trips (FUTU) and the Travel_expenses repo (2026-12-10)
1. Trip receipts and expense reports are built in F:\GitHub Repos\Travel_expenses: May trip at repo root (build_report.py), later trips one folder each under trips/<start>_to_<end>_<place>/ with trip.json built by scripts/build_trip_report.py. Committed 2026-12-10 (0f795b7 code, b8fc082 Dec trip data), not pushed.
2. Forwardable local copies live in C:\Users\ohjos\Records\FUTU MooMoo\ (one folder per trip; Dec trip folder mirrors receipts/{airfare,bag_fees,ground_transport,lodging,meals} + reference_emails + the xlsx). Nov 29 to Dec 3 trip total $3,326.75.
3. Before 2026-12-10 CC spend counted work travel (Delta, Sonesta, Uber on AMEX 1005) as personal spend. No FUTU reimbursement deposit appears in bank data through Oct 2026 (only payroll and two $0.01 "FUTU CLEARING IN BVC" test deposits, 2026-03-12 and 03-19). BUILT 2026-12-10 (commit 2305267, not pushed): work_travel_sync copies the newest trip report xlsx per trip into source_documents/documents/FUTU Work Travel/<first>_to_<last>/ (runs automatically before report builds); analysis/work_travel.py tags matching card charges 'Work Travel - Reimbursable' (columns work_trip, work_trip_expense, category_before_work_travel; flow stays spend) and adds sheet 'Work Travel (FUTU)'. Matching reads the report xlsx (not trip.json) because the May trip has no trip.json. First run: 23 of 25 May expenses tagged ($2,341.51); May Delta $1,132.80 vs card $716.60 and second Sonesta stay $3,065.14 not found on card.

## FUTU monthly broker statement check (2026-12-10, commits 6458b3d and 1e0c831, not pushed)
1. FUTU compliance needs monthly statements for broker accounts. Account list: futu_broker_accounts.json (repo root, 47 accounts, give_to_futu column per FINRA Rule 3210: 29 Yes, 15 No (futures/forex/crypto/metals/bank), 3 Ask). Run `py -3.13 scripts/export/check_broker_statements.py` -> output/Broker_Statement_Check_<ts>.xlsx.
2. Owner confirmed 2026-12-10: TradeStation, tastyfx, Coinbase, E*TRADE, Vanguard and every earlier "confirm" account are OPEN. Still "confirm" (from accounts.json 2025 snapshot): E*TRADE IRA/futures, Schwab 847/Roth/IRA, Fidelity IRAs/minor Roth/HSA, JPM 996-90173, Robinhood, TreasuryDirect x2.
3. `scripts/export/find_missed_statements.py [--whole-drives]` finds unfiled statements anywhere; drive letters are never trusted (searches the same folder path on every mounted drive). Edge downloads to F:\PDF's on the desktop. First run: nothing on the computer filled a missing month, so the gaps must be downloaded from the firms.
4. Owner's own broker statement folder: F:/Josh's Stuff/Broker Statements 2026/ (Webull, Public, Tastytrade PDFs, no activity screenshots for Tastytrade/TradeStation/Ironbeam). Found by --whole-drives; now in the finder's default list (commit after 1e0c831).
5. Owner decision 2026-12-10: FUTU already sees IBKR, E*TRADE, Fidelity and Schwab accounts directly, so their statements are NOT sent (give_to_futu "No (FUTU sees it)"); Ironbeam and NinjaTrader are futures only as of that date, not reported. Report's "Send To FUTU" sheet lists only the Yes accounts (Public, Jiko Securities, Webull, Tastytrade, JPM, moomoo, TradeStation, Vanguard, Robinhood). Commit dfcbd29, not pushed.
