---
name: project-brokers-repo-structure
description: "Brokers repo structure and roadmaps: architecture docs split, per broker bat launchers, multi phase market data pipeline roadmap, and the pipeline learning agent overlay roadmap"
metadata:
  node_type: memory
  type: project
---

Merged 2026-12-07 from 4 memories: project_broker_architecture_docs, project_broker_bat_launchers, project-brokers-market-data-pipeline, project-pipeline-learning-agent.

## project_broker_architecture_docs

Summary: Brokers architecture docs split into main Broker_architecture.md + per-broker docs/architecture/ files
Origin session: 25a8425d-6a76-4411-a108-b996aae65e52

The Brokers repo architecture docs are split as: main `Broker_architecture.md` at repo root
(renamed from `ARCHITECTURE.md` 2026-06-17) holding platform-wide design + a "Per-broker
architecture documents" index, and one detail doc per broker under
`docs/architecture/<Broker>_architecture.md` for Schwab, IBKR, IronBeam, TastyTrade, MooMoo.
The main doc's section 6.x broker blocks are now overview + link only.

Legacy standalone docs (InteractiveBrokers/.../Architecture_for_IBKR.md, IronBeam/ARCHITECTURE.md,
IronBeam/.../Architecture_for_IronBeam.md, docs/TASTYTRADE_API_ARCHITECTURE.md) kept their content
but got a canonical-pointer banner at top (so their maintaining Agent_09 docs agents do not
regenerate empty files).

Functional code that reads the main doc was repointed from ARCHITECTURE.md to Broker_architecture.md:
`agents/agent_architecture_doc.py`, `broker_platform/core/healer_prompts.py` (also now loads the
per-broker doc per broker via `_BROKER_ARCH_DOC`), `tests/conftest.py`, `scripts/docs/gen_todo_log.py`.

Bug registry lives at `docs/KNOWN_BUGS.md`: BUG-001 (IronBeam start_collector.bat host-execution
isolation violation, FIXED) and BUG-002 (cmd unescaped-paren `(Phase 6)`/`(live)` parse bug, OPEN
in 7 pre-existing launchers run_daily/weekly_snapshot, run_monthly_*, run_events_collect, run_monthly_reconcile).

Gotcha: `sed s/ARCHITECTURE.md/.../` over-matches the tail of `TASTYTRADE_API_ARCHITECTURE.md`, guard against it.
Roadmap: CodeMapping_Brain/content/roadmaps/2026-06-17_000115_broker-architecture-doc-split.md.
Related: [[project-brokers-repo-structure]] [[project-brokers-schwab-suite]].

## project_broker_bat_launchers

Summary: Per-broker startup/history/currency .bat launchers under Brokers/scripts/<broker>/
Origin session: 25a8425d-6a76-4411-a108-b996aae65e52

Brokers repo has uniform Windows `.bat` launchers per broker under `scripts/<broker>/`, named
`<broker>_startup.bat` / `<broker>_history.bat` / `<broker>_currency.bat` (broker-prefixed,
function-named, unique). Built 2026-06-16 for IBKR, IronBeam, Schwab, TastyTrade, MooMoo.

All follow the gold-standard `scripts/schwab/run_daily_snapshot.bat` template: `%~dp0` drive-agnostic
root, preflight (docker compose v2 present + both compose files exist), liveness gate, single
`docker compose run/up`, `:LogRun` -> `logs/<broker>_<task>_runs.log`. **Docker-only, never host
SDK** (isolation policy). Exit codes: 1=Docker down, 2=TWS/OpenD down, 3=quota abort,
4=missing compose file, 5=no compose v2.

Per-broker specifics:
- IBKR/Schwab history reuse pre-existing `run_daily_snapshot.bat`/`run_weekly_snapshot.bat`; Schwab has NO currency bat (equities/ETFs only); `schwab_startup.bat` checks the 7-day token age but re-auth is host-only `login_flow.py`.
- IBKR `ibkr_currency.bat`: default runs fx-correlation refresh, `--puller` brings up live 11-pair FX stream.
- IronBeam history = `collect_historical_data.py` via the collector image; the old `IronBeam/IronBeam_API_Code/start_collector.bat` (host python, hardcoded D:\) is now a shim to `ironbeam_startup.bat`.
- MooMoo history/currency are quota-guarded (YES prompt) for the 300-pull HK-L1 cap [[project_moomoo_quota]]; needs OpenD gateway on host:11111.

cmd gotcha learned: unescaped `()` inside an `if`-block echo closes the block early ("... was unexpected at this time"). Keep parens out of echoes inside blocks. The pre-existing snapshot bats still carry this `(live)` bug.

Docs: per-broker docs/architecture/<Broker>_architecture.md (Launchers section), RUN_TRACKER.md
section 4b, docs/KNOWN_BUGS.md. (The old main-doc section 6.4.0 was removed when the architecture
doc was split: see [[project-brokers-repo-structure]].) Roadmap:
CodeMapping_Brain/content/roadmaps/2026-06-16_231244_broker-startup-bat-files.md.
Related: [[project-brokers-repo-structure]] [[project-brokers-schwab-suite]] [[feedback_docker_startup]].

## project-brokers-market-data-pipeline

Summary: multi-phase roadmap: Schwab + IBKR + events + storage + scheduler
Origin session: ab66236a-9f95-4d9e-a400-58c56960bc39

**Summary moved from the memory index (2026-11-08):** Active multi-phase roadmap to build recurring market-data pipelines across Schwab + IBKR + free-source events calendar + parquet/sqlite/postgres storage + Windows Task Scheduler orchestration. Started 2026-05-22.

Active roadmap building daily/weekly/monthly market-data collection across Schwab (equities + options), IBKR (equities + options + futures + forex), an events calendar (Yahoo earnings, FRED FOMC, BLS CPI/NFP, Treasury auctions), three storage backends (parquet/sqlite/postgres), and Windows Task Scheduler.

**Why:** seed question was "is there a best day of the week to buy options". The VIX-by-weekday proxy ships today (`~/repos/FinanceCode/analysis/dow_seasonality/vix_by_weekday.py`); the per-ticker IV answer requires accumulating chain snapshots since Schwab does not backfill historical option prices.

**How to apply:** before any work on broker market-data pipelines, equity OHLCV collectors, options-chain pulls, futures/forex pulls, events calendar collectors, or the Windows Task Scheduler orchestration -> read the roadmap and the 6 sub-plan docs first. Update the roadmap as steps complete; never spawn a parallel roadmap for the same scope.

**Roadmap:** `~/repos/CodeMapping_Brain/content/roadmaps/2026-05-22_224303_brokers-market-data-pipeline.md`

**Sub-plans (all under `~/repos/Brokers/docs/`):**
- `MARKET_DATA_PIPELINE_PLAN.md` (top-level)
- `TODO_storage.md` (parquet + sqlite + postgres)
- `TODO_schwab_pipeline.md` (80% wired; option chain wrapper missing)
- `TODO_ibkr_pipeline.md` (70% wired; canonical = broker_platform/brokers/ibkr/)
- `TODO_events_calendar.md` (net-new, free sources)
- `TODO_scheduler.md` (Task Scheduler + .bat + Docker liveness)

**Locked decisions (2026-05-22):**
- Build on top of `Surface_Local_Branch` (not rebase onto main)
- Watchlist scope = 50-100 symbols
- OPRA subscription confirmed active on IBKR
- Phase 2 (Schwab daily snapshot) starts first with stubbed storage
- Postgres deployment decision deferred to Phase 7

**Related:** [[feedback_moomoo_isolation]] (Docker+venv mandatory), [[feedback_docker_startup]], [[feedback_file_timestamps]], [[feedback_roadmap_default]].

## project-pipeline-learning-agent

Summary: overlay roadmap: instrumentation, failure classifier, LLM agents over broker pipelines
Origin session: ab66236a-9f95-4d9e-a400-58c56960bc39

**Summary moved from the memory index (2026-11-08):** Active overlay roadmap that adds step instrumentation, PyTorch failure classifier, step-decomposer LLM agent, and diagnostic LLM agent over every broker pipeline. Goal is highest practical automation. Sits alongside the main brokers market-data pipeline roadmap.

Active subsystem under construction: a self-monitoring + self-healing overlay for every broker pipeline.

**Why:** Once Schwab + IBKR + events + scheduler pipelines all run on cadence, hand-watching them does not scale. User explicitly asked for PyTorch learning checks of what works and what doesn't, an agent to identify steps per process, and the highest practical automation.

**How to apply:** any work that touches pipeline instrumentation, telemetry, step decomposition, failure classification, automated retries, or diagnostic agents -> read this roadmap and the parent [[project-brokers-repo-structure]] first. Do NOT spawn a parallel roadmap for the same scope.

**Roadmap:** `~/repos/CodeMapping_Brain/content/roadmaps/2026-05-23_000000_pipeline-learning-diagnostic-agent.md`

**Subsystem layers:**
- L1 step instrumentation library (`broker_platform/observability/`) + JSONL/parquet event store
- L2 step-decomposer LLM agent emitting `docs/runbooks/<pipeline>.md` + applying `@step` decorators
- L3 PyTorch failure classifier (per-pipeline or shared) + cold-start rule-based fallback
- L4 diagnostic LLM agent on failure with safe-action whitelist for auto-apply
- L5 dashboards, weekly summary, full retrofit

**Status (2026-05-23): L1+L2+L3+L4-safe-heal-slice SHIPPED.**
- L3 classifier built under `broker_platform/observability/classifier/` (features, rules cold-start, PyTorch HealthMLP, dataset+train gate at 200 samples, HealthClassifier auto rules<->MLP switch). 19 tests pass.
- L4 safe-heal: `heal.py` Healer, auto-apply whitelist = {reauth} only, confidence>=0.80, audit log to `data/telemetry/heals/`. Decision was "auto-heal a safe whitelist".
- Schwab re-auth instrumented: `scripts/schwab/refresh_cron.py` emits `schwab.token_refresh` step events; `scripts/schwab/health_check.py` is the read-only verdict CLI.
- ARCHITECTURE.md section 9.11 documents the whole thing + run commands.
- **ONE BLOCKER to full automation:** `install_refresh_task.ps1` needs an ELEVATED PowerShell (non-admin = Access Denied). User must run it once as admin to register the daily 03:00 re-auth task. Until then the 7-day token wall is NOT auto-handled on this machine.

**Resolved decisions (2026-05-23):** PyTorch confirmed for L3; auto-apply = tight whitelist (reauth) not propose-only; event store = JSONL (parquet rollup still deferred).

**Next (L5):** wire a watchdog/cron call-site that invokes `HealthClassifier.predict` + `Healer.handle` on a cadence; train MLP once >=200 real labelled runs accumulate; dashboard + weekly summary.

**Related:** [[project-brokers-repo-structure]] (parent), [[feedback_moomoo_isolation]], [[feedback_roadmap_default]].
