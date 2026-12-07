---
name: project-rusttos-deep-history
description: "RustTOS deep history for AEMA touch counts and E[X] (owner 2026-12-06: fill all three: 20 years daily for watchlist futures then held securities, IBKR per contract from the D drive archive, intraday 3 to 5 years); state and blockers"
metadata:
  node_type: memory
  type: project
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-07T18:51:09.768Z
---

Owner, 2026-12-06 about 21:40 MST: "I want each 3 filled. daily of 20 years or more for all the contracts on our
watchlist for futures, and then come securities like FUTU, QXO, MO, O, etc (stuff we have held)".

**Roadmap (the plan and every fact found):**
`F:\GitHub Repos\CodeMapping_Brain\content\roadmaps\2026-12-06_214148_rusttos-deep-history-for-aema-counts.md`.

**Done 2026-12-06:** branch `agent/deep-history` commit 93cb5efb (pushed, NOT on main yet): daily studies in
`rusttos-levels` stand on the long daily store (`store/timeframe=1_day/<ROOT>`, Schwab continuous front month, not
roll adjusted; stocks from `stock_history/timeframe=1_day`), decision D1455. Daily touch outlook then reads 18 to 25
years for 16 watchlist roots (ES 6,412 candles from 2001-09-10); tables saved in
`C:\Users\ohjos\Machine\deep_history\daily_outlook_2026-12-06_214834`. Also pushed and waiting for a round:
`agent/lab-c1-atr-count` 995f37ec (ATR stop counts in the condition search, D1454) and `agent/round-bq-worklog`.
Another session was running round br at 22:25 MST.

**Later the same night (23:30 MST):** `agent/deep-history` second commit 54318584: `rusttos-fill-from-staging`
(D1456; daily and one minute only, fill only, rollback copies) and the IBKR history probe extended for stocks. The
tool was RUN on the live data: 4,064 daily candles (8 new contract files) and 109,712 one minute candles (3 new, 65
topped up); rollback folder `data/curve/history/rollback/staging_fill_2026-12-06_232834`; reports
`data/reports/staging_fill_2026-12-06_232756` and `_232834`. Correction learned: the live IBKR contract history
ALREADY reached as far back as the archive (1 day 2017-03-14, 4 hours 2019-01-16, 1 hour and 30 minutes 2020-04-16).
4 hour candles refused: staged and live copies disagree on the clock (48 of 190 contracts on closes, 13,275 candles
on other boundaries); which copy is right is open and puts the pre 2024 intraday contract history in doubt.
IBKR probe answers (read only, client 8957, `Machine\deep_history\ibkr_history_probe_*.txt`): stocks daily for the
full 20 years asked (MO, O from 2006-12-13), 1 hour and 30 minute for 5 years, 5 minute for 2 years; ES continuous
future daily only from 2021-06-07 (roll adjusted), 4 hours about 5,000 candles an answer. So the held securities'
daily history can come from IBKR (pull still to be written); futures' 20 years stay Schwab's store.
Rule learned: gate a live write on the "is another writer running" check in a separate step, never in one chain.

**Blockers found (the owner must act):**
1. RustTOS's Schwab login is dead since 2026-11-29 ("Schwab answered 400: token refresh refused"); every store ends
   2026-11-27. Nothing can be pulled (store top up, palladium daily, stocks daily) until he logs in again (chart:
   Tools, Schwab).
2. The machine runs out of commit memory when several sessions build (page file fixed at 16 GB). A self elevating
   launcher waits on his Desktop: "Raise the Windows page file (run once).bat".

**2026-12-07, 00:00 to 02:36 MST:** the stocks' daily pull is built and RUN from IBKR (`rusttos-stock-daily`,
`crates/rusttos-alerts/src/stock_daily.rs`, client id 8955; D1473, D1474): 71 held securities have daily files in
`data/stock_history/timeframe=1_day` (275,410 days; FUTU from 2019-03-08, QXO 2017-04-19, MO and O 2006-12-11, to
2026-12-04); reports `data/reports/stock_daily_2026-12-06_235942`, `_2026-12-07_001616`, `_014831` (proof run: 71
asked, 0 refused, 0 to add). Faults found and fixed on the way: the watchlist writes futures without a slash, so CL,
ES, HG, NG were pulled as stocks (set aside in `data/stock_history/set_aside/2026-12-07_001133_...`, not deleted);
`--held` missed positions with no trade on record (BLK, CAT, HLT; now read from `*_accounts.json`); client id 8959
clashed with the option history probe (found by round bs's repository rules). Another session's USB import wrote
175 more daily stock files there at 00:40 (not mine).
Numbers were renumbered because round br landed first: D1471 (long daily series), D1472 (staged fill), D1473,
D1474 (stock pull), D1470 (ATR counts in search), sections 124 to 127. Round br ALSO added a fill only mode to the
USB archive importer (main's D1456, D1457): two tools for one job, to compare.
ATR trailing stop E[X] (owner asked twice): `rusttos-levels touches SYMBOL --outlook` now prints the stop's past
sides and the net E[X] of a reversal and of touches (D1475, `atr_trail_outlook.rs`, `trail_outlook_tables.rs`);
a stock's money is per share with no commission (D1476). First runs: a reach holds 43% to 54%; no row positive with
a star; ES and NQ daily touches negative with a star. Reports:
`C:/Users/ohjos/Machine/deep_history/atr_stop_outlook_2026-12-07_022743`.
Round bs LANDED 2026-12-07 03:18 MST: main = 772ef4b7, tag `main-2026-12-07-bs`, pushed (72,451 tests planned,
72,429 passed, 0 failed, 22 ignored). `data/bin/rusttos-levels.exe` reinstalled from it at 03:24 MST (SHA begins
892117C904FC10AE; rollback `target/release/rusttos-levels_before_round_bs_2026-12-07_032416.exe`). The round's
worklog is on branch `agent/round-bs-worklog` (pushed), waiting for the next round. Held securities' daily
outlooks and a one page summary: `C:/Users/ohjos/Machine/deep_history/daily_outlook_held_2026-12-07_023532`.
Learned from round br's tag: the coordinator's rule is cargo at 4 jobs and only with 30 GB or more of free commit
memory (made after the IBKR recorder crashed 2026-12-06 22:12 MST); follow it in later rounds.

**Backfill bug found 2026-12-07 by another session's front month fill (fix NOT made; owner's call):**
`plan_chunks` (`crates/rusttos-ibkr/src/history.rs:485`) steps back exactly 7 days per one week request for 1, 5 and
15 minute bars. A week ending on a Monday holiday comes back a session short, so the Tuesday before falls between two
chunks: trading dates 2026-05-19 and 2026-09-01 were missing for EVERY contract the fill downloaded (confirmed in the
live files). Month chunks (30 minute, 1 hour, 4 hour) overlap and are fine. Evidence (request lines, end sent, first
and last bar): `C:\Users\ohjos\ibkr_front_fill_2026-12-06_220502\work\holiday_chunk_evidence_2026-12-07_095615.csv`.
Any intraday pull from this plan should overlap its week chunks or check those dates afterwards.

**Still to build:** PA daily and the store top up (need the owner's Schwab login); roll adjustment question; E[X] in
average ranges; which copy has the right 4 hour, 1 hour and 30 minute clock; intraday pulls from IBKR (stocks 30
minute and 1 hour for 5 years; continuous futures from 2023-09-27); the ATR counts and outlook as chart chips.

Related: [[project_rusttos]], [[reference-rusttos-lab-manual]], [[reference-desktop-game-mode]].
