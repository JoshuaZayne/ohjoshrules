---
name: project-codemapping-brain-suite
description: "CodeMapping_Brain repo: codemap.py function index and reuse hook, layered graph redesign roadmap, and self executing agent markdown files"
metadata:
  node_type: memory
  type: project
---

Merged 2026-12-07 from 3 memories: project_codemapping_brain, project-codemap-graph-redesign, project-executable-agents.

## project_codemapping_brain

Summary: codemap.py indexes functions, finds duplicates, powers the reuse hook
Origin session: 34178c54-c10f-43c6-b548-81ced589d7ee
Modified: 2026-09-19T21:32:23.945Z

**Summary moved from the memory index (2026-11-08):** CodeMapping_Brain = the user's 'code base map': the code brain (codemap.py) that indexes every function/folder on a machine, finds duplicates, and powers the reuse-before-writing hook

When the user says **"run code base map"**, "code base", "codemap", "code map", "brain map" or similar, they mean the repo **JoshuaZayne/CodeMapping_Brain** (desktop clone: `F:\GitHub Repos\CodeMapping_Brain`, cloned 2026-09-19). Run it with `python codemap.py run` (scan + similar + fix dry run); `python run_all.py --continue-on-error` runs that plus the older Obsidian/Quartz vault pipeline (22 phases).

**The code brain (added 2026-09-19, stdlib only, Python 3.7+; tested on 3.7 32-bit / 3.9 / 3.14 Windows and 3.12 Linux via WSL):**
- `brain/` package + `codemap.py` CLI: `scan`, `similar`, `fix [--apply]`, `find WORDS`, `check FILE|-`, `stats`, `install-hooks`, `hook-precheck`.
- Auto-discovers roots per machine: home + every data drive (Windows fixed/removable except C:, `/media` `/mnt` `/Volumes` on Linux/Pi/Mac) + `extra_roots` in `codemap.config.json`. Env overrides: `CODEMAP_ONLY_ROOTS`, `CODEMAP_SCAN_DRIVES=0`, `CODEMAP_HOME`, `CODEMAP_REPORT_DIR`.
- Index: `~/.codemap/brain.sqlite` (per machine, not in git). Desktop: ~54k defs from ~5.5k files, ~230 projects. Full scan ~2 min, incremental ~20 s.
- Reports: `data/brain/REPORT.md` (duplicate code clusters + similar folders + snapshot series), `data/brain/FIXES.md` + `fixes/*.diff`; also copied to `content/brain/` for Obsidian.
- Self-test: `python tests/test_brain.py` (temp fixture, never touches the real index).

**Gotchas learned building it:**
- Installed software (Miniconda, PyCharm, VS Code, Git, JDK, STATA on F:) is skipped by marker files (conda-meta, product-info.json, Code.exe, python.exe, unins000.exe ...), not by path.
- `F:\iCloudDrive` has thousands of cloud-only placeholder files; opening one triggers a download. The brain checks Windows file attributes and never opens them.
- A file literally named `nul` exists on F: (reserved name) and breaks `os.path.relpath`.

**Fix policy:** auto-fix only identical-logic top-level Python functions in the same project with a safe import path, safe-to-import canonical module, same outside-name bindings, clean git file; never commits; never edits versioned/backup snapshot files (`_v5`, `(1)`, `old/`, `OldIterations/` ...). As of 2026-09-19: 52 safe fixes ready (42 in Alphainsider strategies), **none applied yet** pending the user's go-ahead.

See [[feedback_reuse_existing_code]], [[feedback_cross_device_paths]], [[user_github_and_devices]].

## project-codemap-graph-redesign

Summary: roadmap: Repo > Code > Outputs > Agents/Skills layers
Origin session: 95bde9f9-b52d-4edc-9fb3-c617c6135c1e

**Summary moved from the memory index (2026-11-08):** Active roadmap to redesign CodeMapping_Brain graph into Repo > Code > Outputs > Agents/Skills layers to surface wrapper overlap and code-reuse opportunities

Active codemap graph redesign roadmap.

**Why:** User wants the codemap to function as an engineering hub that highlights wrapper overlap (especially across the 13 brokers), code-reuse opportunities, and downstream blast radius. Current graph colors all nodes the same gray; node types are not visually distinguished.

**How to apply:** When the user mentions the codemap graph, MAP.html, graph view, wrapper overlap, or "Repo > Code > Outputs > Agents", continue from `~/repos/CodeMapping_Brain/content/roadmaps/2026-05-24_131531_graph-repo-code-outputs-redesign.md`. Step 1 (category colors + legend) is complete on 2026-05-24; remaining steps 2-9 cover output-node detection, edge schema, overlap highlighting, and a /MAP-overlap.html page. Related: [[project-brokers-repo-structure]], [[project-brokers-repo-structure]], `data/proposed_refactors/_index.md`.

## project-executable-agents

Summary: Self-executing agent MD files in CodeMapping_Brain — markdown that runs its own code block and rewrites its results section
Origin session: 4b2a06eb-7b46-4ba1-b02d-10a82a886a05

CodeMapping_Brain has a tier of **executable agent** markdown files under `~/repos/CodeMapping_Brain/content/agents/`. Each carries a fenced ` ```python agent ` probe block plus `AGENT:RESULTS:START/END` markers. The runner `scripts/run_agents.py` extracts the probe, runs it in a subprocess (cwd = repo root, so it can read `data/*.json` and `content/`), parses the probe's last JSON stdout line (contract: `{status, summary, metrics{name:number}, details[]}`), and splices a PASS/WARN/FAIL badge + metric table with Δ-prev deltas + stdout tail into the same file. Per-agent history lives in `data/agent_runs.json`.

Detection requires `agent: executable` in frontmatter (deliberately NOT a loose "has a python block" fallback — the `executable-agents.md` overview describes the contract in prose and must not self-execute).

The 5 agents: orphan-finder (dangling `[[wikilinks]]` + orphan nodes), test-gap-reporter (`data/test_gaps.json`), dep-drift-watcher (`data/dep_drift.json`), broker-isolation-checker (broker repos in `discovered.json` missing a Dockerfile — static read only, never executes broker SDK, so [[memory-broker-isolation]] holds), node-census (node counts per tier).

Wired as the `agents` phase of `run_all.py` (after `memory`, before `tailor`). Run standalone: `python scripts/run_agents.py [--list|--only <name>|--strict]`. Add a new one by dropping `agent-*.md` with the frontmatter flag + probe + markers.

Roadmap: `content/roadmaps/2026-05-31_003128_executable-agent-md-files.md`. Overview node: `content/agents/executable-agents.md`. Related: [[project-codemapping-brain-suite]], [[memory-run-log]], [[feedback-roadmap-default]].
