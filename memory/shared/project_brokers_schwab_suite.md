---
name: project-brokers-schwab-suite
description: "Brokers repo Schwab work: auth and data code with runbook, analytics notebooks and alerts, catch server bats, Brokers_merge dashboard, RUN_TRACKER hub, seasonality and futures gallery roadmap"
metadata:
  node_type: memory
  type: project
---

Merged 2026-12-07 from 6 memories: project_brokers_schwab, project-schwab-analytics-alerts, project_schwab_catch_bats, project_schwab_dashboard_trading, project_schwab_run_tracker, project-schwab-seasonality-gallery.

## project_brokers_schwab

Summary: where Schwab auth/data code and runbook live; .env placeholder gotcha
Origin session: b4172c67-98c7-4893-b78b-d46ae378a41f
Modified: 2026-08-10T04:19:19.705Z

**Summary moved from the memory index (2026-11-08):** Brokers repo (multi-broker trading platform) — where the Schwab auth/data code and its authoritative runbook live, and the .env placeholder gotcha

Repo: `F:\GitHub Repos\Brokers` (private, `JoshuaZayne/Brokers`). Multi-broker platform (Schwab, IBKR, IronBeam, TastyTrade, MooMoo, etc.) with one CLI entry point `run.py`.

**The authoritative Schwab runbook is `ARCHITECTURE.md` Section 11, "Schwab OAuth & Trader API"** (~line 7445, subsections 11.1 to 11.13). It covers the auth chain, the error catalog, the diagnostic ladder (11.11), and the proven end-to-end data flow (11.12.1). Look there first for anything Schwab, not at `broker_platform/brokers/schwab/API_SETUP_SCHWAB.txt`, which is the older generic guide.

Schwab auth entry point is **`scripts/schwab/auto_auth.py`** (Selenium + persistent Edge profile, handles 2FA), not the CLI. `reauth.py` deletes the stale token; `refresh_cron.py` + `install_refresh_task.ps1` run the daily refresh task. Token lands at `~/.schwab_token.json` in nested schwab-py format and dies after 7 days.

**`.env` gotcha:** `.env` is git-tracked and holds only `${PLACEHOLDER}` references; the real credentials live in gitignored `.env.secrets`. A short "value length" in `.env` means a placeholder, not a truncated key. Do not conclude credentials are malformed from `.env` alone.

**Local checkouts drift badly.** On 2026-08-09 the F: checkout was 83 commits behind `origin/main` and was missing the entire Schwab auth subsystem. Always `git fetch` and compare against origin before concluding code does not exist. Note `.env` being tracked means a pull can clobber local credentials, so stash or back it up first.

**The daily token refresh task is BROKEN (found 2026-08-09).** Scheduled task
`BrokersPlatform-SchwabTokenRefresh` runs
`anaconda3\python.exe "D:\code\brokers\scripts\schwab\refresh_cron.py"` with working
directory `D:\code\brokers` — the **USB stick path, which is not mounted**. Last run
2026-08-08 15:00 failed with `2147942667` (0x8007010B, "The directory name is
invalid"). This is why tokens keep going stale. Fix = re-point the task at
`F:\GitHub Repos\Brokers` (or re-run `install_refresh_task.ps1` from the current
checkout). Same class of breakage as [[project_f_drive_github_repos_reorg]].
As of 2026-08-09 there is no live token: only `~/.schwab_token.json.old`
(808 bytes, 17-Mar-26) remains, so a fresh `auto_auth.py` run is required.

**SECOND root cause of stale tokens, found + FIXED 2026-08-10.** `auto_auth.py`
wrote the token file by copying Schwab's raw `/token` response verbatim. That
response has `expires_in` (a duration) but **no `expires_at`** (an absolute
epoch). authlib, under schwab-py, decides whether to refresh by comparing
`expires_at` to the clock — with the key absent it never refreshes and keeps
resending a dead access token. Symptom looks like a credentials failure:
everything works for exactly 30 minutes, then every endpoint returns HTTP 401
`"detail": "Client not authorized"` until someone re-runs interactive OAuth.
Fix landed in `auto_auth.py` (derives `expires_at = now + expires_in`). To
repair an existing token file, add `expires_at` to its `token` dict; a past
value is fine and correctly triggers the refresh.

**Schwab market data coverage is confirmed 100%** (probed live 2026-08-10 via
`scripts/schwab/probe_symbols.py`): all 9 currency futures (6A 6B 6C 6E 6J 6M
6N 6S 6Z), all 5 metals (GC SI HG PL PA), energy, index, rates, 28 FX spot
pairs, core ETFs. 46/46. Futures need `/ROOT + CME month code + 2-digit year`,
e.g. `/6EQ26`, `/GCQ26`.

Data lands in `data/<broker>/csv/` and `data/<broker>/json/` plus InfluxDB (org `trading`, bucket `market_raw`). **Parquet is not implemented** anywhere despite the CLI advertising `data export --format parquet`. As of 2026-08-09 `data/schwab/` held only `watchlists.json`; the ~4 GB under `data/ibkr/` is git-tracked and arrived with the clone rather than being collected locally.

Related: [[user_github_and_devices]], [[project_f_drive_github_repos_reorg]]

## project-schwab-analytics-alerts

Summary: State of the Schwab analytics notebook suite + quant-pivot/spike alert system in ~/repos/Brokers
Origin session: b0cc7eca-7d03-44e1-b161-622a272d4070

The Schwab analytics suite in ~/repos/Brokers (branch Surface_Local_Branch) is built and committed.

**Notebooks** (`notebooks/schwab/01..14` + data_summary): generated by `scripts/schwab/build_notebooks.py`
(the `.ipynb` are gitignored build artifacts; the builder is the source of truth). All host-safe (pure
pandas + local CSV/JSON, no broker import). Pinned to the **`brokers-py314`** Jupyter kernel (registered
via `python -m ipykernel install --user --name brokers-py314`; host interp = C:\Python314 with
pandas/numpy/matplotlib/seaborn/mplfinance/plotly/statsmodels/scipy -- see notebooks/schwab/requirements.txt).
Key ones: 02 history (multi-symbol candles, plotly, tick/volume bars, forward curve+carry-slope+OI,
currencies, shares/position), 03 options greeks+walls, 07/08/14 efficient frontier, 11 alerts, 12 seasonality
(OLS+HAC, exponential regression, kruskal/harmonic consensus), 13 futures gallery (default light; full =
ROOTS=list(FUTURES)+SHOW_CONTRACT_MONTHS=True). SETUP reloads nb_analytics (importlib.reload) so a warm
kernel never throws the stale-import ImportError; re-run the first cell to self-heal.

**Alerts** (`scripts/schwab/run_alerts.py`, host-safe): quant-pivot Nth-band breach (default 4h band>=3) AND
percent-spike (`--spike-pct/--spike-min`). Channels: Windows toast (winotify), Telegram
(broker_platform.alerts.dispatcher -> TelegramBackend, .env TELEGRAM_*), SMS text (free email-to-SMS gateway,
.env SMS_*/SMTP_* -- SMTP_EMAIL/SMTP_PASSWORD still BLANK so SMS not live until a Gmail app password is added;
.env.secrets is read first). De-dup with `--dedup`/`--reset-per-period`/`--per-alert`. Scheduled tasks:
`Brokers_Schwab_Alerts` (4h, currencies+XOM+CL/SI/GC, run_alerts_targeted.bat) and `Brokers_Schwab_Spike_Alerts`
(5m, 0.25% currency spike, run_alerts_spike.bat); install via install_alerts_task.ps1.

**Real-time ticks**: `scripts/schwab/stream_ticks.py` (Docker; schwab-py StreamClient async -- correct
API is `level_one_futures_add`/`level_one_equity_add` + `add_level_one_*_handler` + `handle_message`,
NOT `level_one_futures`) records every level-one update to `data/schwab/ticks/<ROOT>.csv`. Three fixes
(commit 8fe1f42): (1) resolve futures roots to FRONT-MONTH dated contracts (/6E -> /6EM26) from the
latest futures_curve snapshot -- continuous roots only return a one-shot snapshot; (2) DELTA-merge
handler -- Schwab sends only changed fields per update, so merge into per-symbol state and record on any
change instead of dropping updates lacking LAST_PRICE; (3) write under the ROOT name via native->root
map so 02 finds ticks/6E.csv. Snapshot capture is verified (6E last/bid/ask). ONGOING-tick streaming is
NOT yet validated: every test fell on **Memorial Day 2026-05-25** (US market holiday) so BOTH equities
(XOM/SPY/AAPL) and futures returned only the initial snapshot, 0 ongoing -- confirming it's a closed
market, not a code bug. The script now prints a `[session]` heads-up on weekends/holidays/maintenance.
Re-validate ongoing ticks on a normal weekday session via `stream_ticks.bat`. `nb_analytics.tick_bars`
builds TRUE N-tick bars; 02 has a true-144-tick cell.

**No window/focus interruptions (2026-05-26)**: the per-minute keep-alive (Brokers_Schwab_Intraday) and the
5-min spike + 4h QP alert tasks used to launch powershell/.bat directly, flashing a console + stealing typing
focus each interval. Now ALL run windowless via wscript + a window-mode-0 VBScript: `_keepalive_hidden.vbs`
(keep-alive) and `_run_hidden.vbs` (generic hidden bat-runner, used by both alert tasks). Toasts/Telegram/SMS
still fire (tasks stay /IT interactive); only the window is suppressed. Re-register via install_intraday_tasks.ps1
+ install_alerts_task.ps1. The visible loop window only appears when the loop is actually down.

**Intraday loop AUTO-RUN DISABLED (2026-05-28, user request):** the per-minute relauncher task
`Brokers_Schwab_Intraday` was set to DISABLED (`schtasks /Change /TN Brokers_Schwab_Intraday /DISABLE`;
Next Run = N/A) so the loop no longer respawns every ~1 min. It is now MANUAL-ONLY: run
`scripts\schwab\launch_intraday_loop.bat` to open one window; close it to stop. Re-enable auto mode with
`schtasks /Change /TN Brokers_Schwab_Intraday /ENABLE`. The other 3 Schwab tasks (Brokers_Schwab_Alerts 4h,
Brokers_Schwab_Spike_Alerts ~5m, Brokers_Schwab_EOD_Refresh daily 16:35) were left running. The "no usable
1m data" spam was ROOT-CAUSED + FIXED (see the data-freshness watchdog + CWD fix section below): it was a
CWD bug (System32 launch) plus Docker being down, NOT a Schwab futures-data limit. Roadmap:
[[2026-05-28_000041_schwab-intraday-autorun-stop]].

**Data-freshness watchdog + CWD fix + Docker-down silent-failure (2026-05-28):** root-caused why the loop
printed "no usable 1m data" for all 11 watch symbols overnight. TWO independent bugs: (1) CWD bug,
`nb_analytics.data_dir()` resolved data/schwab relative to `Path.cwd()`; the scheduled-task launch (wscript
-> launch_intraday_loop.ps1 -> Start-Process, no working dir) inherits CWD=System32, so it found nothing
even though the 1m CSVs have 30k+ rows. FIXED: data_dir() now falls back to `Path(__file__).resolve().parents[2]
/data/schwab` (CWD-independent, works host + Docker /app), and run_intraday_loop.ps1 now `Set-Location $repo`
at startup. (2) Docker Desktop was DOWN, pull_intraday.ps1 runs the pull in Docker and swallows stderr with
`2>$null`, so pulls wrote NOTHING (data frozen at 16:10 UTC 05-27) while the loop kept spinning silently.
NEW host-safe script `scripts/schwab/data_freshness_watchdog.py`: watches the newest 1m bar across the watch
set and escalates a Telegram alert WARN@5m -> ERROR@1h -> CRITICAL@4h -> then STOPS (each tier once per stale
episode, [OK] note on recovery). Session-gated (mirrors pull_intraday In-FuturesSession/In-EquitySession) so it
stays quiet overnight/weekends + the daily 17:00-18:00 ET halt. Flags: `--status`, `--test-telegram`, `--tiers
5,60,240`, `--telegram/--notify/--sms`, `--no-session-gate`, `--no-recovery`, `--state`. Wired into
run_intraday_loop.ps1 each minute via knobs `$RunFreshnessWatchdog/$FreshnessTiersMin/$FreshnessPy`. TELEGRAM
VERIFIED LIVE via `--test-telegram` (real token 46 chars in .env.secrets, chat_id 861774748; load_env_creds
reads .env.secrets FIRST and never overwrites, so the real token beats the 21-char placeholder in .env).
COMPLETED 2026-05-28 (session 2): Docker Desktop started (engine 29.3.1; token was valid, ~4.3d old < ~7d
refresh limit, so the outage was purely Docker down). Loop launched manually (PID 66520) and data verified
flowing (fresh 1m bars for all 11 symbols). NEW always-on scheduled task `Brokers_Schwab_Freshness` (every
5 min, windowless via `_run_hidden.vbs` -> new `scripts/schwab/run_freshness_watchdog.bat`, host python,
`--telegram --notify`) monitors data INDEPENDENTLY of whether the loop window is open; shares the default
state file with the in-loop call so escalation never double-fires. COMMITTED as `28da2e1` on Surface_Local_Branch
(4 files: nb_analytics.py, run_intraday_loop.ps1, data_freshness_watchdog.py, run_freshness_watchdog.bat; .env
and data files deliberately excluded). Roadmap: [[2026-05-28_000041_schwab-intraday-autorun-stop]].

**Intraday loop**: launch via `launch_intraday_loop.bat` / `.ps1` (keep-alive window; relaunches if closed).
run_intraday_loop.ps1 Tees runs to data/schwab/logs/intraday_<date>.log with **24h retention** (mirrors
ServiceWatchdog's age-based cleanup). As of 2026-05-25 it ALSO runs the QP alert each minute on the
freshly-pulled 1m data (host python, run_alerts.py), **once per timeframe in `$QpTimeframes` (default 1h + 4h)**.
CORRECTED DESIGN (user flagged the mismatch): each timeframe is evaluated against its OWN-timeframe QP bands
and re-arms on its OWN period boundary via `--reset-per-period` -- the 1h alert uses 1h levels and re-notifies
each new clock hour, the 4h alert uses 4h levels and re-notifies each new 4h block. (Resetting 4h bands hourly
was wrong: 4h bands don't move within the hour, so the reset cadence MUST equal the timeframe.) Per-timeframe
state files `_alert_state_loop_<tf>.json`, independent of each other and of the 4h Brokers_Schwab_Alerts task.
Config knobs at the top: `$RunQpAlerts/$QpSymbols/$QpBand/$QpTimeframes/$QpNotify/$QpTelegram/$QpSms`. The
`--reset-period <tf>` flag in run_alerts.py still exists as an ADVANCED override (re-arm on a different cadence
than the pivot tf) but the loop does NOT use it -- the timeframe drives the period.

**QP levels table (CSV) + ASCII board**: `scripts/schwab/qp_levels_table.py` (host-safe) writes one row per
(symbol, timeframe) with marker (^/v/=), status (ABOVE Hk/BELOW Lk/INSIDE), nearest bracketing levels
(below_level/below_value/above_level/above_value), the full H1..H10/L1..L10 ladder, close, band, fit. Default
symbols = loop watch-set UNIONED with holdings; `--symbols/--timeframes` to override. `--monitor` prints an
ASCII board per (symbol,tf): marker + BELOW level + position gauge `[----*----]` (price between bracketing
levels) + ABOVE level + close + status; `--board` limits the printed board to a subset (CSV keeps all);
`--no-snapshot` refreshes only the latest CSV. Output: stable `data/schwab/qp_levels_latest.csv` (the CLICKABLE
file) + timestamped `data/schwab/qp_levels/qp_levels_<ts>.csv`. The intraday loop now refreshes the clickable
CSV (all symbols) AND prints the ASCII board (watch set) EVERY poll; a full timestamped snapshot is kept hourly.
Per-poll full table ~5.7s (watch-set ~2.1s). LIVE CLI TRACKER: `--watch SECS` re-computes + reprints the
board every SECS (clears screen); `--view-only` displays without writing any CSV (so a watch-set view never
clobbers the full latest CSV). `scripts/schwab/qp_board.bat` launches it (watch set, 1h+4h, --watch 60); a
machine-local desktop launcher `%USERPROFILE%\Desktop\Schwab QP Board.bat` (NOT committed) calls that bat. Confirmed the auto-pull self-heals gaps (pull_history resumes from
the last stored bar within the interval depth: 1m ~45d, 5m ~205d). The QP band
EQUATION is documented in notebook 11_alerts (and concisely in 02): with current period open O and trailing-N
per-period up/down moves up_i=100*(H_i-O_i)/C_i, dn_i=100*|O_i-L_i|/C_i, then H_k=O*(1+(mu_up+(k-1)*sd_up)/100),
L_k=O*(1-(mu_dn+(k-1)*sd_dn)/100); pivot=O; band k uses multiplier (k-1) so H1=avg move, each band adds 1 sigma.

**Data limits found this session (do not re-attempt):** Schwab serves NO `/VX` (use VIXY/VXX), NO `/DX`
(use UUP/UDN), NO futures option chains (/ES,/GC,/CL,/6E all HTTP 400), and NO per-trade tick data (only 1m
OHLCV) -- so true 144/100k-tick charts are impossible; volume bars are the realizable substitute. Futures
quotes DO carry `openInterest`+`totalVolume`. The 4 big currency IMM months are H/M/U/Z (Mar/Jun/Sep/Dec).

**Bug fixed this session:** compute_quant_pivots rounded band levels to 4 decimals, collapsing all bands for
sub-$1 instruments (6J/6A) -> mislabels; fixed by classifying on full precision + significant-figure display
(`_sig`) in broker_platform/thinkscript/indicators.py.

**02_get_history data-integrity hardening (2026-05-25, commit 8b12cbe):** Added a "three INDEPENDENT
cross-checks" section -- (1) raw-file provenance (path/size/sha256/mtime + literal first/last rows),
(2) cross-timeframe reconciliation (1m last-of-day vs the independent daily store; GC: 30 dates, median
|diff| 0.079%), (3) invariants on derived bars (volume conserved exactly, OHLC bounded, tick_bars count ==
ceil(ticks/N), SMA pandas==numpy). The SMA set is now ADAPTIVE: SMA_n draws only if len(bars)>=n AND >=50%
of the window has a value, else dropped with a printed reason (no fake SMA365 on thin data). Tick-bar cell
now requires >=2 full 144-tick bars before plotting (else explains the closed-market reason instead of
drawing 1 garbage candle). Added all-7-currency x all-timeframe coverage grid + explicit 1m & 4h candles,
a rich contango/backwardation markdown, and **QP levels per candle** (draw_candles overlays ST_QuantPivots
pivot + H1..Hn/L1..Ln, anchored one TF up). Daily candle density verified correct: ~21 trading days/month
(not 30 calendar). Executed 02 end-to-end: 62 cells, 0 errors. All new 02 cells are wrapped in
per-symbol/per-file try/except with column+empty guards so one bad file warns and continues instead of
aborting the cell. The host-safe carve-out (notebooks + nb_analytics/nb_seasonality/portfolio_opt/
run_alerts import NO broker SDK and run on the brokers-py314 kernel; stream_ticks.py + pulls + auth need
Docker) is now documented in ~/.claude/agents/broker-isolation-enforcer.md. (No custom skills exist under
~/.claude/skills.)

**Currency intraday data GAP (action item):** 6E/6B/6J have the full intraday set (1m/5m/15m/1h/4h/1d);
**6A/6C/6S/6N have ONLY 1m + daily** -- so 4h currency candles render for 6E/6B/6J and print "no data" for
the other four until an intraday pull is run for 6A/6C/6S/6N.

Roadmaps: [[project-brokers-schwab-suite]] and the 2026-05-25 roadmaps under CodeMapping_Brain
(incl. 2026-05-25_134703_schwab-02-data-integrity). Part of [[project-brokers-repo-structure]].

## project_schwab_catch_bats

Summary: Schwab repo-root one-click catch-server bats for snapshot/history/alerts/PnL + host helpers
Origin session: b95a972e-2b84-45ce-87ce-a886c2401606

Four double-clickable launchers at `~/repos/Brokers/` root, all built off the
catch-server login (`scripts/schwab/login_flow.py`). Each guards Docker + token
and re-auths ONLY if the token is missing/stale (> 6.5 days), then runs its job.
Broker code stays in Docker (service `schwab-puller`, `--entrypoint python -m
scripts.schwab.<mod>`, which mounts `../data/schwab` read-write so files land on
host); only the OAuth login + pure-pandas alert/PnL math run on host.

- `schwab_catch_launch.bat` : auth-if-stale -> dry-run -> live daily snapshot. Args: `rebuild` `weekly` `history` `auth`.
- `schwab_catch_history.bat` : auth-if-stale -> `historical_downloader --skip-existing`. Arg: `full`.
- `schwab_catch_alerts.bat` : auth -> `pull_all` (writes accounts snapshot = holdings) -> `print_holdings.py` -> `get_history --interval 1m` for held -> `run_alerts.py` quant-pivot 3rd-band 4h (toast/telegram/sms, dedup). Arg: `quiet` (toast only).
- `schwab_catch_pnl.bat` : auth -> `pull_transactions` -> `account_report` (open P/L, Docker) -> `pnl_report.py` (realized FIFO, host). Args: `noupdate` `years N`.
- `schwab_catch_futures_alerts.bat` : HOST-only `run_alerts` quant pivots (3rd band 4h) over ALL futures contracts (print_futures.py: roots + contract months with 1m data) UNION active holdings, re-armed each 4h period. Args: `quiet` `roots` `hardreset` `refresh`. Verified: 333 symbols, 46s.

**Logging (all 5 bats):** each run calls `scripts/schwab/log_hook.ps1` (the per-run hook) which prunes `schwab_catch_*.log` older than 5 days (scoped so it never touches service logs like schwab_puller.log) and returns a timestamped log path `logs/schwab/<bat>_YYYY-MM-DD_HHMMSS.log`. The bat runs its body in a `:_run` subroutine with output redirected to that log, then `type`s it to console (no pipe -> goto/labels work; a pipe-tee BROKE labels with "cannot find the batch label"). Time tracking via `:_tstart`/`:_done` ([DateTimeOffset]::UtcNow.ToUnixTimeSeconds, single-quote for /f) prints start/end/elapsed. Each step captures its exact exit code (`set "_rc=!errorlevel!"`); on failure `:_err` logs `[ERROR] step '<name>' failed (exit code N)` + an actionable `[HINT]` + the log path, and every run ends with a scannable `[RESULT] OK|FAILED rc=N (elapsed Ns)`. Verified on all 5: history stopped mid-run -> `[WARN] step 'Historical backfill' (exit code 137)` + hint, then `[RESULT] OK (60s)`.

New host-safe helpers: `scripts/schwab/print_holdings.py` (comma list of held
symbols from latest `data/schwab/accounts/accounts_*.json`, filters option OCC
symbols) and `scripts/schwab/pnl_report.py` (realized FIFO PnL from
`data/schwab/transactions/*.csv` via `pnl.realized_events`, bucketed by
day/week/month/year AND asset class equity/option/future/forex/other, plus
open/unrealized by asset class from the accounts snapshot; classify() maps
Schwab assetType + symbol patterns; writes `pnl_realized.json`; terminal twin of
notebooks/schwab/06_pnl.ipynb). Verified total realized -$54,202.68.

**Why:** user wanted "just launch it and it works" entry points off the catch
service, then chain history + holdings quant-pivot alerts + PnL.

**How to apply:** for any Schwab run, prefer these bats. Gotcha: `run_alerts`
builds 4h bands from 1m history, so the alerts bat MUST pull 1m first or it says
"no intraday data". Also fixed a branch bug where `ironbeam_app` was misplaced
under `networks:` in `docker/docker-compose.yml` (blocked all compose builds);
moved it into `services:`. Realized-PnL smoke run: 3949 closing events,
total -$54,202.68. Related: [[project-brokers-schwab-suite]],
[[project-brokers-schwab-suite]], [[project-brokers-repo-structure]].
Roadmap: CodeMapping_Brain/content/roadmaps/2026-06-16_233646_schwab-catch-launchers-alerts-pnl.md

## project_schwab_dashboard_trading

Summary: Brokers_merge dashboard: terminal, backtest page, recorder, tests, gotchas, open decisions
Origin session: d8a60bec-334c-4db0-9f39-6d64b4103cad
Modified: 2026-10-15T08:14:17.439Z

**Summary moved from the memory index (2026-11-08):** Schwab dashboard on Brokers branch Dimaskus_Surface_merge (worktree F:\GitHub Repos\Brokers_merge; origin at 8e4f45f8 (pushed 2026-10-28 07:18 UTC)): futures terminal, live-computed 100-Touch backtest page (/backtest),, trade panel, Accounts P/L, 59 Data health checks on Schwab's own data, built 3m/1h/2h/4h stores, the tick recorder as the account's ONE Schwab stream (lease file), schwab-ohlc fixed, daily stamps one row per day; how to run tests, Schwab quote/daily-bar/1m-request semantics, runtime gotchas, open user decisions

Brokers branch `Dimaskus_Surface_merge`, worktree `F:\GitHub Repos\Brokers_merge`. Commits pushed to GitHub remote `JoshuaZayne/Brokers` on 2026-10-12 include: 3cf26f98 data capture + coverage, 83d4e6e7 Accounts (P/L from trades only, Sharpe), c6a9f79a Data currency watchlists + chart days back, b83b576f COT links, 5c6b2b40 drawing tools, d135497e live strategy showcasing and standalone visualizer, plus /backtest Flask route (origin was at a4071056 on 2026-10-13). Local, not pushed: 752c04ea (2026-10-13 17:25 MDT) Data health on Schwab's own data, 3m/1h/2h/4h stores built by scripts/dashboard/derived_stores.py from bars.session_bars in their own timeframe folders, writer fixes, recorder on Schwab's month (derived_stores.py and the first store_maintenance.py had been swept into another session's f8e1988e, the derived job into b9afa5e9). Data health futures_all 2026-10-13 23:08:54 UTC: 0 critical, 19 warnings (CSV copies 10, IronBeam ticks 4, SR1/SR3/ZQ roll jumps 3, CL expiry 1, RB volume 1 fixed after). Launch: `schwab_dashboard.bat` or `python scripts/dashboard/schwab_dashboard.py` (http://127.0.0.1:8765; `--no-trading`, `--no-assistant`, `--no-browser`). Restart cleanly with POST /api/stop (Origin http://127.0.0.1:8765), which also stops the dash-trade container; open pages reconnect.

Page: index.html structure only, css/, js/ (relative links; opened from disk it hands over to the server). Chart: Lightweight Charts 4.2.3; drawing toolbar (js/drawings.js, one series primitive; points are true UTC seconds + price; saved per symbol in data/dashboard/drawings/<SYM>.json); days back picker (bars.chart_window(days=N), at most 60,000 bars). Strategy Showcase: toolbar button `⚙ 100-Touch Strategy` (#strategyBtn) toggles live EMA Ribbon (12, 22, 55, 100), Buy/Sell signal markers, dynamic Take Profit (at 100 EMA) and Stop Loss horizontal lines, and floating real-time Strategy HUD (#strategyHud). Backtest Visualizer: toolbar button `📈 Backtest Visualizer` (#backtestBtn) opens `/backtest` in a new tab; since 2026-10-15 it is static/backtest.html + js/backtest.js computing live through GET /api/touch_backtest (scripts/dashboard/touch_backtest.py: chart session bars, honest fills and costs, out-of-sample probabilities, CME-calendar gap warnings, per-tier checklist, stop/target zones); "Get latest data" runs the bars job then recomputes (57 s on 2026-10-15). The offline copy gui/ema_touch_strategy_backtest_dashboard.html (generate_backtest_web_dashboard.py, about 50 s) is the same page with window.BACKTEST_SNAPSHOT; the generator also writes it into the indicators repo (a tracked file there) and the Antigravity session folder via device_paths.find_existing_path. Tabs: Data currency, Data health (43 universal + 16 class + Yahoo = 59; Analyze via health_analysis.py), Coverage, Contracts (COT table of all 45 roots), Trade, Accounts, Jobs, Assistant. Agents: `#page-state` JSON (fields documented in agent_api.PAGE_STATE_FIELDS; a test pins them), `/llms.txt`, `/api/describe`.

**Why:** real-money order path (preview then confirm, send at most once); least privilege for the assistant; every number shown must be checkable against its source.

**How to apply:**
1. Tests: browser suite on the host `python -m pytest tests/ui` (Playwright 1.48.1 + Edge, about 4 min, 145 tests on 2026-10-15); the full Docker suite needs `--continue-on-collection-errors` (5 modules import ibapi, hypothesis, nbformat, schedule, absent from the image; without it pytest stops after collection in about 2 min); EVERY pytest run (host too) rewrites the results block of Broker_architecture.md through tests/conftest.py pytest_sessionfinish, so restore it before committing; unit suites in Docker `brokers-assistant-test:2026-10-11.2` (pandas 3.0.6) via the scratchpad dtest.sh: dashboard + Schwab + health suites 597 passed, 5 failing tests/test_schwab_client.py tests are pre-existing (fail on clean HEAD too); the whole repo takes about 28 min with 75 pre-existing broker-client failures and 10 import errors (hypothesis, ibapi, schedule not in the image); page routes suite `pytest tests/test_dashboard_page_routes.py` (7 tests passing, verifying /backtest and no inline styles in index.html); both rewrite Broker_architecture.md and docs/PROCESS_REGISTRY.md, restore them with git checkout. The ui `server` fixture is shared: tests that write server state (drawings, watchlists) must clean up before and after.
2. Schwab quote semantics (2026-10-11, tests/test_dashboard_quote_change.py): futurePercentChange and netPercentChange are PERCENTS; a future's closePrice is the previous session's settlement; a stock's top-level netChange restarts at 16:00 ET (the day's change is in `regular`). Quote API (2026-10-12): indices only with $ ($VIX; plain VIX, TNX, DXY are invalidSymbols), funds are MUTUAL_FUND, AUD/USD is FOREX, BTC is an ETF (Grayscale Bitcoin Mini Trust).
3. Gotchas found 2026-10-12: Windows os.replace raises PermissionError when a reader holds the file (use scripts/file_lock.replace_file); pyarrow read_table on a file under a `timeframe=1_min` folder adds a clashing hive partition column (use ParquetFile); Lightweight Charts pans on its own mousedown (mouse events, no pointer events), so drawing code stops mousedown and click in the capture phase on #chart; Python 3.9 f-strings cannot nest same-type quotes or hold backslashes; `python -I -m pkg` cannot find repo packages (-I drops cwd); never pass `'''` through a bash heredoc into Python, write the script with the Write tool. Real thinkorswim export layout: BOM, "Watchlist 'Name'", blank, the name alone, header "Symbol,...", records whose cells can span lines in quotes, futures as /ES[H25]. Schwab's 1m depth for nearly 24-hour futures is about 29 sessions (40k bar cap); data/schwab/fill_runs/confirmed.json marks days Schwab no longer has.
3a. Gotchas found 2026-10-13: every daily pull merges the newest dated CSV (data/schwab/history/<SYM>_<int>_<date>.csv) into the Parquet store, so a repair made only in Parquet is undone by the next pull (GC/SI rows came back); fix in the writers (parquet_sink.split_future, pull_history.merge_and_write). Schwab returns the still-trading daily candle, and stamps a stock's CURRENT day at New York midnight but past days at Chicago midnight (backfill_gaps.settled_daily, pull_history.chicago_midnight). Schwab's root quote ("/CL" answers keyed "/CLX26") is the month the 1m bars follow and can lag the calendar's volume roll by days. One Schwab streaming login per account: the legacy schwab-ticker service (tick_tracker.py, streams expired H26 contracts) and schwab-stream-ticks kick each other off. `ts + pd.Timedelta(hours=1)` overflows microsecond stamps beyond 2262; use `.as_unit(ts.dt.unit)`. Repair tools: `python -m scripts.dashboard.store_maintenance impossible-dates|other-month-ticks|daily-stamps --symbols ...` (moves rows to data/parquet/quarantine or data/schwab/ticks/archive, never deletes).
4. Do not route panel orders through `TraderAPI.place_order` or `SchwabClient.execute_order` (duplicate-order risk).
3c. Found 2026-10-15 (backtest rebuild): the dashboard stops 150 s after the last page heartbeat (main page sends /api/bye on unload, leaving 10 s), so any page that needs the server must POST /api/heartbeat every 10 s; Lightweight Charts 4.2.3 timeScale().logicalToCoordinate converts whole indices only (1500.5 gave 0), draw edges as bar centre +/- barSpacing/2; a touch outcome must count only once its whole horizon exists (early touches biased the newest labels); tick rounding needs round(x, 10) or 1.0050000000000001 misses a high of 1.005; the scheduled capture skipped itself on 2026-10-14 (12-hour rule; a 20:33 UTC capture preceded the 21:00 UTC close), so 2026-10-14 daily bars were missing; rule now "skip only after a capture that finished after last_daily_close (16:10 CT)". 6S is 0.00005/$6.25 (the 2026-10-14 review wrongly said the old page's specs were all right).
3b. Found/fixed 2026-10-14 (commits 4d2c23b9, dd84f874): Schwab keeps ONE streaming login per account; schwab-stream-ticks holds data/schwab/stream_lease.json (scripts/schwab/stream_lease.py, 30 s refresh) and records 14 futures + 16 stocks/ETFs; tick_tracker.py stands by while the lease is fresh; compose schwab-ticker is opt-in (`--profile legacy-ticker`), its container removed. Containers run as root, so `~` is /root: use login_flow.token_path (SCHWAB_TOKEN_PATH). Schwab answers ANY 1-minute price-history request with at least the whole current day (377 SPY candles for a 5-minute window); schwab-py's default start is 1971 (about 48 days). An unreachable InfluxDB used to swallow the pipeline's JSON/CSV writes (urllib3 NewConnectionError is not OSError); now skipped 300 s after a failure. Daily stores: parquet_sink.one_bar_per_day for every writer (Chicago midnight, fuller copy, ties to the final copy); all 678 repaired, backup data/parquet/backup/daily_stamps_2026-10-14_111925. Docker images of schwab-ohlc/ticker were 2 months old before the rebuild: services run their baked image, not the worktree. Data health futures_all 2026-10-14 17:42:46 UTC: 0 FAIL, 18 WARN, 30 of 44 all pass. Pre-existing test isolation bug: tracker modules load .env.secrets at import, so TestSchwabAuth fails when tests/observability runs first.
5. Decided 2026-10-12: GC/SI impossible-date rows moved to data/parquet/quarantine; IronBeam contract_specs left as is; dated CSV copies left (not pruned). The tick recorder runs as Docker service schwab-stream-ticks (restart unless-stopped; `docker compose -f docker\docker-compose.yml -f docker\docker-compose.schwab.yml up -d --build schwab-stream-ticks`). Decided 2026-10-14 (user): fix schwab-ohlc, the doubled daily bars and the ticker conflict (done). Open user decisions: push 752c04ea, 4d2c23b9, dd84f874, d8ed382a (another session's doc) and 177e5938 (2026-10-15 backtest page; brain e6268e2); the indicators repo's tracked copy of the backtest HTML was rewritten by the generator (uncommitted there) and its copy of test_backtest_dashboard.py still checks the old MASTER_DATA format; tier 5 on bar sizes where the model has no skill (6E 4H Brier 0.2355 vs base 0.2327); the Schwab refresh token was 3.3 days old on 2026-10-14 (browser login due by about 2026-10-17); InfluxDB container not running (pipeline writes JSON/CSV only); market data under data/ still untracked by decision; deeper 1m history (IBKR expired futures up to 2 years after expiry, Databento CME since 2010, FirstRate Data since 2008); NIY (Schwab returns no bars); register the MCP server; ANTHROPIC_API_KEY. Scheduled task BrokersPlatform-SchwabFuturesCapture (daily 15:30 local, first run 2026-10-12) points at this worktree.

Repo review 2026-10-14 (user asked for 15+ checks per area; suggestions only, fixes await the user's choice): `CodeMapping_Brain/content/roadmaps/2026-10-14_121430_brokers-repo-review-math-data-launchers-rag.md`, 28 findings. Worst: gui/generate_backtest_web_dashboard.py tier 5 random forest fit and scored in-sample, 106 losing "wins", no costs; stock 1h/2h/4h bars duplicate one start per day at the 20:00 ET session boundary (bars.resample); pnl.py skips $0 option closes (-3,100 USD missing) and floors multipliers under 50; ~600 older stores hold doubled 2026-06-16 intraday rows; Schwab daily history is additively dividend-adjusted (negative COST/EOG/CME/MAIN prices); 9 cmd paren bugs in snapshot launchers; scheduled tasks SchwabTokenRefresh and ICloudSync point at D:\code\brokers. Full Docker suite: run with `-e WATCHDOG_DISABLE_AGENTS=true` (otherwise tests/test_service_watchdog.py starts the real agents and the run hangs); 3,972 passed, 57 failed, 10 errors in 15 min, all failures pre-existing on 752c04ea; browser suite 141 passed.

Roadmaps: `CodeMapping_Brain/content/roadmaps/2026-10-11_222500_dashboard-data-coverage-backtesting-pnl-drawing.md`, `2026-10-12_162800_interactive-web-dashboards-live-strategy-and-backtesting.md` and `2026-10-13_171544_data-health-criticals-warnings-and-built-bar-sizes.md` (brain commit 1b0554b). Related: [[project-brokers-schwab-suite]], [[feedback_moomoo_isolation]], [[feedback_docker_startup]], [[project_local_llm_coding_setup]].


Added 2026-10-27 (uncommitted on Dimaskus_Surface_merge): Bayesian touch panel on /backtest. scripts/dashboard/touch_bayes.py (Beta-Binomial on same-side bars nearest in ATR distance, empirical-Bayes prior from the same-side rate worth 4 observations, evidence down-weighted to analogs at least h bars apart, curve 1 to 250 bars, median/range dates on CME FX schedule, 30-bar out-of-sample Brier vs plain rate) feeds touch_backtest.run()["bayes"]; page panel #bayesPanel (#bayes100, #bayes200) in backtest.html/js/css; tests tests/test_dashboard_touch_bayes.py (7) + assertions in tests/ui/test_ui_backtest_page.py. CLI: `python -m scripts.dashboard.touch_bayes --symbol 6E --tf 1_day`. On 2026-10-27 the Schwab token (created 2026-10-11) was expired and stores ended 2026-10-16; user must rerun `python scripts\schwab\login_flow.py`.

Capture task fixed 2026-10-27 (uncommitted): it failed daily from 2026-10-17 (login expired 2026-10-18; cause hidden in logs/dashboard/capture_*.log). Now: scripts/dashboard/capture_report.py (token_state from creation_timestamp NOT file mtime, which schwab-py resets every 30 min; diagnose() categories LOGIN_EXPIRED/DOCKER_DOWN/RATE_LIMITED/NETWORK/DISK_FULL/TIMEOUT/PYTHON_ERROR; `python -m scripts.dashboard.capture_report token`); run_job_once prints one CAPTURE_RESULT json line; capture_futures.ps1 has 6 stages, [INFO]/[OK]/[WARN]/[ERROR] lines, logs/schwab/capture_status.json + capture_history.jsonl, flags runs that never finished as "abandoned", toast on failure/warning (-NoNotify), exit codes 0 ok/skip, 1 failed, 2 login expired, 3 Docker down, 4 no Python, 5 no result line. Task re-registered with a second AtLogOn trigger (10 min delay). Dashboard status token_age_days now real login age. Stuck daily git/git-askyesno processes in session 0 are the "Git for Windows Updater" task (15:30:33, S4U), not the capture.
Login on this PC (2026-10-27): host `python scripts\schwab\login_flow.py` CANNOT work (host schwab-py 0.0.0a25 needs a Selenium webdriver). Use `powershell -NoProfile -ExecutionPolicy Bypass -File "<repo>\scripts\schwab\schwab_login.ps1" -ThenCapture` (runs login_flow_docker.py in schwab-puller with -p 127.0.0.1:8284:8285, opens AUTH_URL in the browser, waits 6 min, checks token, starts the capture task; logs logs\schwab\login_<time>.log). On LOGIN_EXPIRED the capture opens scripts\schwab\login_prompt.ps1 (WinForms: text box with that full command, Run it now / Copy / Close); launch it WITHOUT -WindowStyle Hidden (hidden start hides the form too).
2026-10-27 later (all uncommitted): touch_triggers.py ("If the trigger fires": folds toward target + either-direction Oct 12 rule, 12/22/55 ribbon flips, cascade touches; EMAs 12/22/55/100/200/365; 30/100-bar rates with Jeffreys 95%, base rate, lift, live state) on /backtest #triggerPanel. forest_freeze.py: freeze page forest (touch_backtest.forest_model/FOREST_SETTINGS) to data/dashboard/forests/*.json, numpy replay EXACT (0.0) vs sklearn n_jobs=1 (parallel predict jitters 1e-16), history/weights CLI, log data/dashboard/forests/forest_log.jsonl, reports/. Result 2026-10-27: forest beats constant on 18/20 contract x bar sizes (skill 0.09-0.22) but NOT 6J 4H (-0.28), 6S 4H (-0.07), 6J daily (0.00); tree weighting (1/Brier, best quarter) gave no consistent out-of-sample gain. coverage_tracker uses basis="calendar" (trade basis mismatched confirmed.json keys). Capture task killed 04:32 run via console close (0xC000013A); task now -WindowStyle Hidden. Old Oct 12 analyses rerun: rates reproduce but sit 2-16 pts over base rate.
2026-10-27 final batch (uncommitted): /backtest has 1m/5m/15m/30m (native stores + 1m tail, chart capped 20k bars) and "Reverse and touch: every bar size" panel (touch_drilldown.py, /api/touch_drilldown). Tracker report now covers 3m/1h/2h/4h/ticks + history depth incl 1W/1M (derived_stores.build_long, timeframe=1_week/1_month), lists only fillable gaps, explains OHLC vs ticks and EMA/ATR/Brier math. NIY dropped (schwab_dashboard.UNAVAILABLE_ROOTS). Tick recorder streams 60 symbols (all 44 futures) with heartbeat + write_tracker (issue(targets=("csv",)) added); capture writes data/_write_stats/schwab_capture.json. log_backfill_check.py: dated pulls 100% agree/0 fills; ticks agree 99%+ for FX, poor for CL/NQ/GC. Shared PS helpers scripts/schwab/_runner_common.ps1 (Find-Python, Hide-OwnConsole). Docs appended: Schwab_architecture.md sections 13-15, docs/CLI_COMMANDS.md, run/brokers/schwab/docs/CLI_COMMANDS*.txt. RAG: index data/assistant/index.sqlite last built 2026-10-11 (stale); Ollama now lacks qwen3-embedding:0.6b and qwen3.6 (only gemma4:12b, qwen2.5:14b). Open user decisions: IBKR historical-tick backfill (Schwab has no tick history), pull Ollama models + rebuild index, write tick-built 1m bars into store (not done), commit.
2026-10-27 page rework (uncommitted): touch_plan.py = trade plan (IN TRADE/SIGNAL/SETTING UP/WAIT, entry/stop/TP1 tier target EMA/TP2 next EMA, for/against, red flags, grade) + plain-English summary; tiers 6-15 (TIER_TARGET/EXTRA_TIERS, simulate target_ema); "What this means" explainers, math/data/worries reference sections; css/backtest_readable.css. Restart the dashboard after Python edits (it keeps imported touch_backtest; POST /api/stop with Origin header). Tests: 99 unit + 5 UI pass.

2026-10-27 (later): /backtest now has 30 tiers (16-30: missing folds/flips/cascades, 4 filtered, 2 "any" unions; EXTRA_TIERS kinds fold/ribbon/cascade/filtered/any), a probability dashboard (touch_matrix.py, /api/touch_matrix, 8 bar sizes x 6 EMAs, signals, 30-tier scoreboards, ~44 s, cached 300 s) and counter odds (touch_state.py, /api/touch_state). The user's "189/200" notation = thinkorswim CHART_EMA_Touch_Counter count: bars since last touch / EMA length, study default = adaptive EMA of OHLC4 + one-tick band + wick-and-cross touch (NOT the dashboard's EMA of close); touch_state copies it (rule=study). Finding: other counters add little beyond the target's age + ATR distance out of sample. Gotcha: never estimate "same age" survival from the nearest count in shorter streaks (picks their last bar, fake 89%).

2026-10-27 (afternoon): added /trigger_audit (trigger_audit.py: 10 hand-built scenarios + bar-by-bar reference loops + event inspector; all agree), /trigger_watch (touch_watch.py: closeness chips, levels, size), touch_sizing.py (probability scalar 0.50-0.90 -> 1-3 contracts + martingale tests; on 6E daily tier 3 scaling HURT per contract and in effect sized up after losses), trade-log ATR columns per bar size, 100/200 cards bar-size picker + counter table (/api/touch_bayes, /api/touch_counters). Fixed: drill-down survivor bias, touch_state warm-up (now matches indicators' ema_touch_timeframe_study.touch_engine bar for bar; REUSE that port as the oracle), Flask 1.x 12-hour static cache (SEND_FILE_MAX_AGE_DEFAULT=0; user saw 15 tiers after server sent 30). Session to-do: CodeMapping_Brain/content/roadmaps/2026-10-27_115545_brokers-backtest-session-asks-todo.md. Still blocked: folder rename (thinkorswim open), IBKR tick backfill (gateway + CME subscription), commit (ask), Git for Windows Updater (admin).

2026-10-27 evening, COMMITTED as c97d41b8 (not pushed; code/tests/docs only, never data/): counter_check.py (37 methods per counter; /api/counter_check; page "Check the counts" with typed thinkorswim counts). Root cause of "counts differ from Schwab": the table counted finished bars only; thinkorswim counts and resets on the FORMING bar, so counter_table(live=True) is now default (forming bar = chart forming bar + recorded ticks after the 1m store's newest minute, in memory only); also counters() first bar is 0 (study CompoundValue). Counter table: own symbol picker (counter_symbols), A/E line prices, data paths, Schwab ATR trailing stop (atr_trailing_stop.py, user settings modified/56/2.0/long/weighted; does not affect counts), 3m row, Refresh aborts + fresh=1. touch_history.py (last 15 touches + expected next touch). tier_audit.py: tier 16 was tier 1's rule, now fold (22,100,200)->200; tier 29 drops 16, tier 30 adds it. 3_min in TIMEFRAMES everywhere. tick_bar_store.py: tick bars in data/parquet/tick_bars (source=schwab_ticks, guarded writer, OHLC fingerprints, verify_separation, ledger) + tests/test_tick_safety.py. scripts/maintenance/influx_lp_archive.py: old InfluxDB volumes exported read-only (influxd inspect export-lp, MSYS_NO_PATHCONV=1 in Git Bash) to data/docker/influx_export, archived to data/parquet/influx_archive (IBKR 182.6M, IronBeam 625.8M lines); 9.94M IBKR bars existed only in InfluxDB. Server: Supervisor.requests_in_flight stops the dashboard shutting down during slow answers; /api/code_version + "Reload everything" button; CLI list at top of /backtest. Commit hook requires .gitmessage sections (Files and Exact Line Numbers, What It Was vs What It Now Is, Technical Rationale, Verification and Test Evidence; header <= 100 chars). Git for Windows Updater: S4U task in session 0, 92 stuck git/git-askyesno processes (244 MB) on an invisible prompt; needs elevated PowerShell.

2026-10-28, COMMITTED and PUSHED as 8e4f45f8: touch_odds.py (/api/touch_odds, E[X] worked out with noise verdicts), chart Data/Candles switch to local store files, atr_direction.py (/api/atr_direction per bar size: ATR dots at one level, flips, strength, AEMA pair gaps, L1/L2 norms, dots vs AEMAs; /api/atr_tiers), tiers 31 to 36 (ATR dots flip and dot filters; filters are now (BUY, SELL) mask pairs). Standard errors use non-overlapping cases (touch_bayes.independent_count). 4H and 2H stores start 2025-09-07, so tiers 9/10/20/26/28 (4H) and 10/26/28 (2H) never fire: history depth, not a bug. Finding: ATR exits do not help the EMA-target tiers; the 'dots flipped the trade's way within 5 bars' entry filter stood out on Daily, 2H, 1H, 30m for different tiers (lead to test out of sample).

## project_schwab_run_tracker

Summary: Brokers/RUN_TRACKER.md launch+resume hub; Schwab snapshot gotchas (revoked token, rebuild-after-edit)
Origin session: 2a81be7d-ff9a-4949-b8c8-9ddedac0cd1a
Modified: 2026-10-11T10:17:22.475Z

`~/repos/Brokers/RUN_TRACKER.md` is the launch + session-resume hub for broker data jobs:
copy-paste PowerShell for Docker check, Schwab token-age check, re-auth, image rebuild,
dry-run/live daily+weekly snapshot, log tailing; plus a script map and an append-only run
history. Use it first when relaunching Brokers work.

Schwab daily data-getter = the `schwab-snapshot-daily` one-shot compose service ->
`scripts/schwab/snapshot_daily.py`. Launch (bypassing the buggy `run_daily_snapshot.bat`):
`docker compose -f docker/docker-compose.yml -f docker/docker-compose.schwab.yml run --rm schwab-snapshot-daily`.

Two recurring "it ran fine last week" causes, both hit on 2026-06-03:
1. Revoked/expired Schwab refresh token (7-day HARD wall, not rotatable; a new/partial auth
   revokes the prior one). Symptom: `invalid_grant: Refresh token is invalid, expired or revoked`.
   Fix: re-auth with `python scripts/schwab/login_flow.py` (real browser + local catch-server,
   no copy/paste; you do login+2FA+Allow+click-through the 127.0.0.1 "not secure" warning).
   DO NOT use `auto_auth.py` -- ARCHITECTURE.md 6.4 says Schwab bot detection BLOCKS WebDriver
   logins; it deletes the old token then fails, leaving none. Authoritative token file the
   container reads = `data/schwab/schwab_token.json` (NOT ~/.schwab_token.json, which is locked/empty).
   Health: `scripts/schwab/health_check.py` / `refresh_cron.py`.
   **Desktop re-auth that WORKED 2026-10-11 (branch Dimaskus_Surface_merge):** the host's Anaconda
   schwab-py is 0.0.0a25 (too old for login_flow.py), so run it in Docker via
   `scripts/schwab/login_flow_docker.py`: `docker compose ... run --rm --no-deps -p 127.0.0.1:8284:8285
   -e SCHWAB_CALLBACK_URL=https://127.0.0.1:8284 -v <repo>/scripts:/app/scripts:ro --entrypoint python
   schwab-puller -m scripts.schwab.login_flow_docker`, read the `AUTH_URL:` line from its output and
   open it on the host (Start-Process). It forwards the in-container callback; token lands in
   `<checkout>/data/schwab/schwab_token.json`. The checkout needs `.env.secrets` (copy from the main
   checkout; gitignored). Token issued 2026-10-11 10:14 UTC, 9 accounts, dies ~2026-10-18.
   pull_history only extends stores FORWARD; `scripts/schwab/backfill_gaps.py` fills holes inside
   Schwab's depth (1m 50 d, 30m 260 d) and pulls daily bars.
2. Stale Docker image after editing code/watchlist/portfolios. The snapshot container bakes
   `broker_platform/config/portfolios.json` (and `data/universe/` is .dockerignored, so the
   canonical watchlist is NOT used; portfolios.json drives the pull). Symptom:
   `Unknown broker: 'schwab'. Available brokers: []`. Fix: rebuild the schwab image.

On 2026-06-03 added FUTU + 20 semis/tech/cyber/leveraged tickers to portfolios.json +
watchlist.json (now 582 resolved) and fixed the `equities`-key resolver in snapshot_daily.py.
Roadmap: `~/repos/CodeMapping_Brain/content/roadmaps/2026-06-03_002243_schwab-watchlist-futu-semis.md`.
Related: [[project-brokers-schwab-suite]] [[project-brokers-repo-structure]] [[feedback_moomoo_isolation]].

## project-schwab-seasonality-gallery

Summary: Active roadmap to add OLS seasonality testing + per-timeframe futures chart gallery to the Schwab notebooks
Origin session: b0cc7eca-7d03-44e1-b161-622a272d4070

Active build in ~/repos/Brokers Schwab notebook suite (started 2026-05-24): (1) OLS seasonality
testing (month-of-year + day-of-week return effects, HAC standard errors, joint F-test; optional
futures term-structure seasonality from curve snapshots) in a new `12_seasonality.ipynb`, backed by
a tested `scripts/schwab/nb_seasonality.py` helper; (2) a per-timeframe futures gallery that graphs
every continuous futures root at each stored interval (1m..4h,1d) using `available_intervals`.

Roadmap: ~/repos/CodeMapping_Brain/content/roadmaps/2026-05-24_224700_schwab-seasonality-and-futures-gallery.md

Key facts: statsmodels was MISSING in the host kernel (C:\Python314) and needs install (scipy +
mplfinance present); notebooks run host-side only (no broker import); daily store ~1255 trading days
(~5y) per future. Part of the broader [[project-brokers-repo-structure]].
