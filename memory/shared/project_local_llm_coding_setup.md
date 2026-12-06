---
name: project_local_llm_coding_setup
description: "Local LLM coding setup on the desktop — hardware, LM Studio models + benchmarks, Antigravity, Gemini CLI removed"
metadata: 
  node_type: memory
  type: project
  originSessionId: c0a9b32a-21ae-4389-a4d6-78da8cd26041
  modified: 2026-12-06T07:47:16.927Z
---

Desktop rig used for running local coding LLMs (set up July 2026).

**Hardware:** AMD Ryzen Threadripper 1950X (16C/32T) · 80 GB RAM · Radeon RX 7900 XTX with **24 GB VRAM** (Win32_VideoController misreports it as 4 GB — read true VRAM from registry `HardwareInformation.qwMemorySize`).

**Runtime:** LM Studio (`lms` CLI at `~/.lmstudio/bin/lms.exe`). Selected engine = **llama.cpp Vulkan 2.24.0** (correct AMD backend; a ROCm 2.24.0 runtime is available-but-not-installed if we ever want to benchmark it). Server: `lms server start`, OpenAI-compatible at `http://localhost:1234`. `lms` has NO delete command — remove models by deleting their folder under `~/.lmstudio/models/<publisher>/`.

**Models downloaded + benchmarked** (same prime/linked-list smoke test, warm-up then 500-tok timed gen):
- **Qwen2.5-Coder-7B-Instruct** (Q4, 4.68 GB) — 40.7 tok/s, fully GPU. Fast daily driver / autocomplete. Catalog shortname didn't resolve; pulled via HF URL `lmstudio-community/Qwen2.5-Coder-7B-Instruct-GGUF`.
- **Gemma 4 31B** dense (Q4, 19.9 GB, arch `gemma4`) — 17.3 tok/s, fully GPU (18.5 GiB). Best quality/speed balance. This is the recommended everyday model.
- **Qwen3-Coder-Next** 80B MoE (48.5 GB, arch `qwen3next`) — only 4.7 tok/s: too big for 24 GB VRAM so experts spill to RAM. `qwen3next`/Gated-DeltaNet DOES load on runtime 2.24.0. Keep for huge-context/hard tasks only. Offload tuning may raise speed.

**Gotcha:** big downloads from some HF repos throttle to ~1.6 MB/s and time out; `lms get` has no auto-resume, so I wrap it in a retry loop (`scratchpad/dl_retry.sh`) — it resumes partial downloads across attempts.

**Ollama (added Aug 2026, alongside LM Studio):** Ollama 0.32.1 native Windows, running on **ROCm** (gfx1100), not Vulkan. Model: `qwen3.6:latest` (36B MoE, Q4_K_M, 23 GB, tools + thinking + vision, 256K ctx). Benchmarked at 64K context: 41 of 42 layers on GPU, 20.8 GB VRAM, only 877 MB spill, **14.9 tok/s**. KV cache is only 1.25 GB at 64K because the arch is hybrid (10 full-attention layers, 40 recurrent), so long context is cheap on this model. Models live at `F:\OllamaModels`.

**Big Ollama gotcha:** the Ollama desktop app stores its own settings in `%LOCALAPPDATA%\Ollama\db.sqlite` (table `settings`, columns `expose` and `models`), and **those override the `OLLAMA_HOST` / `OLLAMA_MODELS` environment variables entirely**. Setting the env vars does nothing. Stop the app, edit the DB, restart. `expose=1` makes it bind `0.0.0.0`; `models` is the blobs/manifests parent dir. This is how 22.3 GB of blobs ended up dumped loose in `C:\Users\ohjos\blobs` despite the machine env var pointing at F:.

**Also done this setup:** installed **Google Antigravity 2.2.1** (`%LOCALAPPDATA%\Programs\Antigravity`).

**Antigravity gets Claude memory (2026-09-19):** `~/.gemini/config/skills/claude-memory/scripts/sync_from_claude.ps1` mirrors this memory folder into an Antigravity skill (`references/`) plus an always-on core (feedback + user memories + index) at `~/.gemini/config/rules/claude-memory.md` and `~/.gemini/GEMINI.md`. Runs automatically from SessionStart (async) and SessionEnd hooks in `~/.claude/settings.json`. Antigravity global customizations live in `~/.gemini/config/`; its rules budget is 20K tokens, 24 KB per file.

**Gemini CLI (reinstalled 2026-08-11, working):** `@google/gemini-cli` v0.55.1 via npm. The reason it looked "broken" in July was never the package: a personal wrapper script at `F:\Josh's Stuff\Coding Folder\AI_folder\ai_studio\gemini.ps1` was shadowing the command. PowerShell resolves `.ps1` by name even though `.PS1` is not in PATHEXT, so `gemini` hit the script. npm's shim dir (PATH index 41) actually sorts *before* the ai_studio dir (index 45), so the real CLI now wins; the wrapper was renamed to `gask.ps1` to end the collision. Auth is configured as Google OAuth via `~/.gemini/settings.json` -> `security.auth.selectedType: "oauth-personal"` (v0.55 uses this nested key; `selectedAuthType` is the legacy flat form). Note `~/.gemini` is shared with Antigravity, which owns the `antigravity/` and `config/` subdirs.

**ai_studio script folder (`F:\Josh's Stuff\Coding Folder\AI_folder\ai_studio`):** all 6 personal Gemini scripts had the same live API key hardcoded. As of 2026-08-11 they all read `$env:GEMINI_ASK_API_KEY` instead, which is set in the User environment scope. Because Windows child processes inherit the parent's environment block, an already-running shell will NOT see a newly set User variable, so these scripts appear broken until the shell is restarted. `run_gemini_twopointzeroflash.ps1` still fails, but for an unrelated pre-existing reason: `gemini-2.0-flash` was retired by Google and now returns 404. Original small `gemma-4-e4b` model was deleted. See [[user_github_and_devices]] for the machine, [[feedback_cross_device_paths]] for path handling.

**Qwen Code + gemma4 (2026-10-23):** Ollama now has only `gemma4:12b` and `qwen2.5:14b` (qwen3.6 is gone). The user runs Qwen Code 0.25.x via `ollama launch qwen` (config `~/.ollama/config.json`, settings `~/.qwen/settings.json`); it loads `~/.qwen/QWEN.md` plus repo `AGENTS.md`/`QWEN.md`, keeps auto-memory in `~/.qwen/memories` and `~/.qwen/projects/<cwd-slug>/memory`, chats in `~/.qwen/projects/*/chats/*.jsonl`. `sync_from_claude.ps1` now also writes a COMPACT `~/.qwen/QWEN.md` (one line per feedback memory) and mirrors files to `~/.qwen/claude-memory/`. **gemma4:12b is a thinking model:** API calls need `"think": false` + `num_predict`, or one call ran ~19K tokens to a 180 s timeout (also the cause of Qwen's repetition loops). Context is 262,144, never the problem. Qwen's own memory was rewritten 2026-10-23 (backup `~/.qwen/memory_backup_20261023_145726`). See [[project_resume_builder]].

**State measured 2026-12-05 19:31 MST:** Ollama 0.40.17 holds ONLY `qwen3-embedding:0.6b`; LM Studio holds only qwen2.5-coder-7b-instruct + nomic embed. Gemma 4 31B, Qwen3-Coder-Next, qwen3.6, gemma4:12b, qwen2.5:14b are all gone. RAM is 128 GB (8 sticks at 2133), VRAM 24 GB. Recommended that day (from web guides, not yet benchmarked here): Qwen3.8 27B dense Q4_K_M (~17 GB, needs llama.cpp b10419 or newer); alternates Qwen3.6 35B-A3B (speed), Gemma 4 26B A4B (long context).

**Unsloth Studio (installed by the user 2026-12-05 ~18:35 MST):** app in `~/.unsloth` (studio, own llama.cpp build 13019 with ggml-hip ROCm at `~/.unsloth/llama.cpp/build/bin/Release/llama-server.exe`, whisper.cpp, audio.cpp); launcher `%LOCALAPPDATA%\Unsloth Studio\launch-studio.ps1`. Its models land in the Hugging Face cache `~/.cache/huggingface/hub` (no HF_HOME set, so on C:), as real files in `snapshots\` with no `blobs\` copies, 55.45 GB: Qwen3.8-27B-UD-Q5_K_S (17.48 GiB, hybrid: only every 4th of 65 layers has a growing KV cache, 2 GiB per 32K at 16 bit), gemma-4-26B-A4B-it-UD-Q5_K_S (17.56 GiB, 25 of 30 layers sliding 1024, about 5.4 GiB cache at 256K), Qwen3-Coder-30B-A3B-Q4_1 (17.87 GiB, full cache 3 GiB per 32K). GGUF header reader that computes the fit: re-create from this description if the scratchpad is gone.

**Ollama update (measured 2026-10-11):** Ollama is now 0.40.2. Pulled `qwen3-embedding:0.6b` (639 MB, 1024-dim, normalized) for the Brokers dashboard assistant. An embedding model at its default context (32,768 for this one) takes 5.8 GB and makes Ollama UNLOAD qwen3.6 (23 GB) to fit, so alternating embed/chat pays a 27 to 32 s reload every time; request embeddings with `options.num_ctx` 2048 and both stay resident (2.1 GB + 23 GB per /api/ps, chat reload 0.01 s). CPU embedding (`num_gpu` 0) avoids VRAM but took 35 s per 32 passages vs 0.5 s on GPU. qwen3.6 cold load 27 to 44 s; generation 25 to 41 tok/s through the assistant; `think: false` is honored. See [[project_schwab_dashboard_trading]].
