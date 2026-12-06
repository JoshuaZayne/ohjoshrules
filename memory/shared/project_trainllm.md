---
name: project-trainllm
description: "trainLLM (F:\\GitHub Repos\\trainLLM, private GitHub JoshuaZayne/trainLLM since 2026-12-06): RustTOS data to LLM training sets, Studio recipes, model comparison, training explainer, per repo adapters"
metadata:
  node_type: memory
  type: project
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-12-06T22:19:16.430Z
---

Owner asked 2026-12-05 ~23:55 MST for structured outputs + Jinja expressions on RustTOS data (backtests, Quant Pivots, AEMA) to train LLMs; then Unsloth Studio Data Recipes (http://127.0.0.1:8889/data-recipes; Studio serves on 8889, Data Designer 0.5.4). Every gold answer comes from RustTOS's printed numbers, never from an LLM.

State as of 2026-12-06 ~04:40 MST:
1. Repo: `git init` 2026-12-06, pushed to PRIVATE GitHub JoshuaZayne/trainLLM (owner chose this ~03:55 MST). Commits dedbf65 (first, 108 files, 41 tests) and 55458bd (explainer). Commit only named paths: other agents work in the same folder.
2. Studio facts: recipes saved with `push_recipes_to_studio.py --local-owner` (owner OK'd credentials passing through); training API /api/train/start, /api/train/status, stop needs {"save","expected_job_id"}; data must sit in ~/.unsloth/studio/assets/datasets/uploads; export /api/export/load-checkpoint + /api/export/export/gguf. Studio's training types: LoRA/QLoRA, Full Finetuning, Continued Pretraining (+ rsLoRA, LoftQ, DoRA); TRL 0.23.1 in Studio's Python has DPO, ORPO, CPO/SimPO, KTO, GRPO, PPO, GKD trainers (Python only, not in Studio's screens).
3. Comparison `work/compare_2026-12-06_031346` (detached, started 03:13:47 MST, 7 models x 25 steps at 4,096 tokens): model 1 Gemma 4 E2B done 03:52 (loss 1.94 to 0.706; exam 221.5 tok/s, trading schema valid 100%, leaf agreement 65.3%, headline 66.7%, code similarity 0.322); Phi-3.5-mini started 04:01 (ETA ~1 h, 22.8 GB peak).
4. Explainer `inspect_adapter.py` + `trainllm/explain/` writes docs/how_training_works/HOW_TRAINING_WORKS_<stamp>.md + facts + graphs (light and dark). Verified: logged LR = formula; optimizer fingerprint (A's m/sqrt(v) = 0.1/sqrt(0.001) = 3.1623 when A had one gradient: measured median 3.1748); hand Q4_K/Q6_K/Q4_0 decoders equal gguf's exactly; Q4_K_M placement = llama.cpp use_more_bits; GGUF carries delta W (slope 0.998).
5. GOTCHA found by measurement: Studio's GGUF export quantizes from 32 bit merged weights (the part a bfloat16 copy would lose still shows, slope 1.03), NOT bfloat16; Unsloth _merge_lora keeps the loaded dtype.
6. Owner decisions 2026-12-06: trained models saved to D:\trainLLM_models (SanDisk USB, FAT32; ONLY that folder on D:) and GitHub release attachments split under 2 GB; personal and legal repos stay out of training unless named.
7. Done by 06:00 MST, all pushed (main c9350aa): audit 0e365e3 (found the comparison mix had 0 touch odds, pivot, backtest rows: the character cap dropped them; cut AEMA answers; hidden prompt texts; wrong touch odds verdicts; dust profit factors); fixes 14a5a7a (verdicts from the odds table net cell, texts shown, DUST_GROSS_LOSS_USD 0.01, compare_models.py --max-tokens); per repo pipeline 78ba783 (41 repos read, 33 datasets, 6.8 h queue, llama-server switch with --lora-scaled file:0 because --lora-init-without-apply leaves adapters ON); save/restore 553ef0f (model 1 in store, D:\trainLLM_models, release model-gemma-4-E2B-it_compare-2026-12-06_031346; USB writes ~2.3 MB/s).
8. Owner decisions 2026-12-06 ~13:50 MST: EVERY repo gets its own GGUF LoRA, personal and legal repos INCLUDED (names and addresses may stay; secrets, keys, passwords and 9+ digit numbers always dropped); base unsloth/gemma-4-E2B-it for all repo adapters; Brokers_merge gets its own adapter; identical commit copies become aliases. Earlier the same day: trading training at 8,192 tokens with trimmed prompts, backtests split; keep the 9.31 GB bf16 base GGUF. The PC slept 06:38 to 13:17 and broke the comparison: trainllm/keep_awake.py and comparison_followup.py (7f4330c) fix and finish it from a frozen worktree C:\Users\ohjos\trainLLM_frozen_c9350aa.
9. Owner 2026-12-06 ~15:20 MST: e-mail addresses and phone numbers MAY stay in every repo's training rows, technical ones too (secrets, keys, passwords, account and 9+ digit numbers still always dropped). Downloaded ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-Coder-GGUF (59.32 GB, SHA-256 checked) to C:\Users\ohjos\.lmstudio\models\ISTA-DASLab\ (unsloth does not publish it); its 11.61 GB of interrupted download leftovers deleted with the owner's OK.
10. Older open choices: 8,192 tokens plus trimmed prompts (4,096 fits no odds, pivot or backtest rows), splitting backtest answers, Brokers_merge, deleting C:\Users\ohjos\.cache\trainllm\base_gguf bf16 (9.31 GB); push refreshed recipes to Studio and retrain the winner after the comparison.

Gotchas: rusttos-levels `streaks` writes data/reports even with --no-save, `lab` writes the research ledger (both refused). Data Designer 0.5.4 lacks `upper` and from_config drops processors. Adapter inference in transformers 1.8 tok/s vs GGUF 149 to 221 tok/s; 8,192 tokens spilled 8.8 GB to shared memory.

Roadmap: `F:\GitHub Repos\CodeMapping_Brain\content\roadmaps\2026-12-06_000838_trainllm-structured-outputs-jinja-datasets.md`. Related: [[project_rusttos]], [[project_local_llm_coding_setup]], [[project_codemapping_brain]].
