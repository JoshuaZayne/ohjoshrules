---
name: project-trainllm
description: "trainLLM (F:\\GitHub Repos\\trainLLM, 2026-12-06): LLM training data from RustTOS output; JSON schema answers + Data Designer secure Jinja templates + Unsloth Studio recipes"
metadata:
  node_type: memory
  type: project
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-12-06T07:42:32.406Z
---

Owner asked 2026-12-05 ~23:55 MST: "create me a structured output + jinja expressions on our data, backtesting, quant pivots, AEMA and other strats to train LLM models and put it in a trainLLM model folder". Read as NVIDIA Data Designer terms (its tutorial is named "Structured Outputs, Jinja Expressions"); Data Designer is the engine of Unsloth Studio's Data Recipes, which the owner was installing (package audit 2026-12-05, [[project-security-toolkit-package-audit]] roadmap).

Built `F:\GitHub Repos\trainLLM` (Python, Anaconda 3.9 already had jinja2/jsonschema/pyarrow/PyYAML/pytest, nothing installed):
1. `generate_datasets.py` runs installed `rusttos-levels` (always `--files --no-save`) and `rusttos-backtest` (`--reports` inside trainLLM), read only, time limited, 4 at a time; presets quick/standard/full in `config/generation_settings.json`.
2. Six tasks, answers built from RustTOS's printed numbers only: aema_touch_outlook, quant_pivot_outlook, touch_odds_both_sides (odds arithmetic re-checked), backtest_tier_review, trade_plan_both_sides (made up positions, odds assumed or none), report_tables_extraction.
3. `templates/*.j2` pass Data Designer's SECURE sandbox (26 filters, no set/macro/include, no nested for, 600 nodes, depth 10); `trainllm/template_sandbox.py` mirrors its rules and its JSON value decoding ("1.08750" becomes 1.0875), so seeds carry no number-only text.
4. Outputs: `datasets/<stamp>/` chat, sharegpt, alpaca, seeds (JSONL + Parquet), manifest, card; `recipes/` Data Designer YAML/JSON + UNSLOTH_STUDIO_BLOCKS.md; `evaluate_model.py` scores an LM Studio model with response_format json_schema.

Gotchas found: `rusttos-levels streaks` writes `data/reports/touch_streaks_*.csv` even with `--no-save`, and `lab` writes the research ledger, so both are refused by trainLLM. Unsloth's recipe export format is undocumented (guide gives block text instead). Stored candles ended 2026-12-02 07:31 UTC, so one run = one market state; historical snapshots need a RustTOS `--as-of` (owner decision).

Roadmap: `F:\GitHub Repos\CodeMapping_Brain\content\roadmaps\2026-12-06_000838_trainllm-structured-outputs-jinja-datasets.md`. Related: [[project_rusttos]], [[project_local_llm_coding_setup]].
