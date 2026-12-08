---
name: shared-memory-sync-via-ohjoshrules-repo
description: ohjoshrules hourly memory sync: restores removed notes, rebuilds MEMORY.md; delete in the repo too
metadata:
  node_type: memory
  type: reference
  originSessionId: ba63db71-b54f-4229-93b0-785382017f76
  modified: 2026-12-08T08:38:21.784Z
---

The source of truth for memories that need to follow the user across **desktop / laptop / Raspberry Pi** lives in the GitHub repo **`JoshuaZayne/ohjoshrules`**, under `memory/`:

- `memory/shared/` — applies to every device
- `memory/desktop/`, `memory/laptop/`, `memory/raspie/` — only loaded on that device

Sync script: `sync_memory.py` at the repo root (plus `sync_memory.bat` / `sync_memory.sh` wrappers).

Commands:
- `python sync_memory.py` — git pull, then copy repo -> local Claude memory dir (rebuilds `MEMORY.md` index)
- `python sync_memory.py --push` — copy local Claude memory -> repo (no git)
- `python sync_memory.py --sync` — pull, push local up, commit + push to GitHub
- `python sync_memory.py --status` — show detected hostname + device + paths

Device detection is **hostname-first** via `device_registry.json` (e.g. `DimaskusPC` -> `desktop`), with a filesystem fallback for unregistered machines. When adding a new device, run `--status` to see its hostname, then add it to the registry.

When saving a memory that should only apply on one device, either drop the file directly into `memory/<device>/` in the repo, or add a line `<!-- device: laptop -->` inside the file and let `--push` route it automatically.

Clone location on each device is anywhere convenient. On the desktop the only clone is `C:\Users\ohjos\ohjoshrules` (the `ClaudeMemorySync` scheduled task runs from it). The old desktop copy at `F:\ohjoshrules` was a stale April 2026 clone, 224 commits behind, and was deleted on 2026-11-14 with the user's approval. Whether the laptop still has its own copy at `F:\ohjoshrules` was not checked.

**How the hourly task really behaves** (read from `sync_memory.py`, `scheduled_sync.bat` and `sync_memory.log`,
2026-12-08 01:40 MST):
1. Task `ClaudeMemorySync` runs `sync_memory.py --sync` every hour at :56 (log: `sync_memory.log` in the repo). Order:
   git pull; copy every local note that differs INTO `memory/shared/`; copy EVERY repo note back into this folder;
   rewrite MEMORY.md; `git add memory/`, commit "sync memory from desktop", push.
2. It never deletes. A note removed or set aside only in this folder comes back within the hour, byte for byte with
   its old timestamp. On 2026-12-07 at 18:56 MST it restored 50 notes that had been merged into 15 topic notes at
   18:16 (their set-aside copies are the `*.merged_into_*.md.bak` files here). To remove or merge a note for good, it
   must also leave `memory/shared/` in the repo, and that is a commit to the owner's repo: ask first.
3. MEMORY.md is rebuilt every run from the repo's notes: one line per note, the frontmatter `name` in brackets, the
   file link, then the raw `description` text. Hand edits to MEMORY.md are lost within the hour. The only lasting way
   to shorten the index is shorter `description:` lines (about 100 characters) or fewer notes. Claude Code loads only
   the first 24.4 KB and 200 lines of the index; on 2026-12-08 it was 36.7 KB with 184 lines, so everything after
   line 127 (the late project notes, every reference note and every user note) was not loaded.
4. Since 2026-11-01 every commit in the repo is "sync memory from desktop": the laptop and the Pi do not push.
   `sync_memory.py` has an uncommitted change in the working tree (the time limits of 2026-11-23); do not commit it
   by accident with other work.
