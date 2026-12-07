---
name: project-rusttos-deep-history
description: "RustTOS deep history for AEMA touch counts and E[X] (owner 2026-12-06: fill all three: 20 years daily for watchlist futures then held securities, IBKR per contract from the D drive archive, intraday 3 to 5 years); state and blockers"
metadata:
  node_type: memory
  type: project
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-12-07T05:28:22.191Z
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

**Still to build:** stocks' daily pull (the pull programs do minute candles only; 73 held symbols are in
`data/schwab_accounts` statements, none has daily candles; D drive staging has daily for 177 others); PA daily;
roll adjustment question; E[X] in average ranges; a small tested tool to bring the IBKR 1 day (2017 on) and 4 hour
(2019 on) dated contract history from staging `C:\Users\ohjos\usb_import_2026-12-05_201728\data` into the live
curve history, filling only times the live files lack (the existing importer cannot limit sizes or fill only);
intraday 3 to 5 years (archive 30 minute to 2 hour from 2020 has unproven time zones).

Related: [[project_rusttos]], [[reference-rusttos-lab-manual]], [[reference-desktop-game-mode]].
