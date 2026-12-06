---
name: project-trainllm
description: "trainLLM (F:\\GitHub Repos\\trainLLM, 2026-12-06): LLM training data from RustTOS output; JSON schema answers, Data Designer secure Jinja, 8 Unsloth Studio recipes"
metadata:
  node_type: memory
  type: project
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-12-06T10:14:22.442Z
---

Owner asked 2026-12-05 ~23:55 MST: "create me a structured output + jinja expressions on our data, backtesting, quant pivots, AEMA and other strats to train LLM models and put it in a trainLLM model folder"; then ~00:50 MST: "I have unsloth installed, and can you make the data recipes for this? http://127.0.0.1:8889/data-recipes". "Structured outputs + Jinja expressions" is NVIDIA Data Designer's tutorial name; Data Designer is the engine of Unsloth Studio's Data Recipes.

Built `F:\GitHub Repos\trainLLM` (Anaconda Python 3.9 already had every package; nothing installed; no git repo made, owner not asked yet):
1. `generate_datasets.py` runs installed `rusttos-levels` (always `--files --no-save`) and `rusttos-backtest` (`--reports` inside trainLLM), time limited, 4 at a time. Standard preset: 984 runs in 449 s.
2. Six tasks with answers built only from RustTOS's printed numbers (odds arithmetic re-checked; trade plans made up around real prices, odds assumed or none). Dataset 2026-12-06_010726: 1,976 examples, split by whole market.
3. `templates/*.j2` pass Data Designer's SECURE sandbox; `trainllm/template_sandbox.py` mirrors its rules and its JSON value decoding.
4. Unsloth Studio (installed at `C:\Users\ohjos\.unsloth\studio`, serves on 8889 because 8888 is taken; Data Designer 0.5.4): recipes are stored in studio.db as `{id, name, payload: {recipe, run, ui}}`; Import recipe dialog takes the same JSON; API `/api/data-recipe/recipes` needs a Studio API key (keyless "full" scope exists but opens everything, not advised). 8 recipes in `recipes/unsloth_studio`, seeds in `studio_seeds`; SAVED into Studio 2026-12-06 01:25 MST (owner: "Idc about if the creditials pass through you. get it up") with `push_recipes_to_studio.py --local-owner` run by Studio's python (signs an owner JWT via `unsloth_cli._inference._studio_token` after `verify_studio_identity`, the same as `unsloth start`; no API key made); Studio's /validate passed all 8. `verify_studio_recipes.py` previews them in Data Designer 0.5.4 (all pass). Studio maps columns system/user/assistant to chat roles; `schema_transform` processor makes a `messages` column; `is_local` provider = model loaded in Studio's Chat tab.

Model comparison (owner asked 2026-12-06 ~01:45 MST to "train each model ... see which one is the best one to run with our hardware" plus RustTOS/Python code): `make_code_dataset.py` (RustTOS main export, house style functions) and `compare_models.py` (Studio API: /api/train/start, /api/train/status, stop needs {"save", "expected_job_id"}; training data must sit in `~/.unsloth/studio/assets/datasets/uploads`; export via /api/export/load-checkpoint + /api/export/export/gguf Q4_K_M; exam on the GGUF through /v1/chat/completions). Full run started 03:13:47 MST, detached pid 81944, folder `work/compare_2026-12-06_031346`, 7 models, 25 steps at 4,096 tokens. AMD/Windows facts: 8,192 tokens spilled 8.8 GB to shared memory (~80 tok/s training); adapter inference 1.8 tok/s vs GGUF 149 tok/s; other apps (Steam, Brave, Chrome, Sunshine, Terminal) hold ~4-5 GB VRAM.

Gotchas: `rusttos-levels streaks` writes `data/reports/touch_streaks_*.csv` even with `--no-save`, `lab` writes the research ledger (both refused). Data Designer 0.5.4 lacks the `upper` filter and its `from_config` drops processors. The odds Terms line rounds tick values to cents.

Roadmap: `F:\GitHub Repos\CodeMapping_Brain\content\roadmaps\2026-12-06_000838_trainllm-structured-outputs-jinja-datasets.md`. Related: [[project_rusttos]], [[project_local_llm_coding_setup]].
