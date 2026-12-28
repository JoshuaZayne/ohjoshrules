---
name: project-rusttos-lake-caches-and-e-copy
description: "RustTOS lake row_groups column, memory and joined caches (branch agent/lake-row-groups-caches, D1752), and the one time full data copy on E: made 2026-12-28"
metadata:
  type: project
---

On 2026-12-28 the owner asked for the catalog row group column, the caches, and a data copy on another drive such as E:.

1. Built on branch `agent/lake-row-groups-caches` (decision D1752, architecture section 151). Not merged or installed as of 2026-12-28.
2. The lake had 133,325 files, most under 64 KB; merging small files is the next real gain and was only proposed, not approved.
3. `E:\RustTOS_DATA\full_copy` is a one time copy of the live data folder without `backups`, proven by SHA-256. No job updates it.

**Why:** the lake was slow because of file count, not folder shape; H: and GitHub hold the lake, but no single place held everything.
**How to apply:** before installing, get the owner's yes and swap `rusttos-data` and `rusttos-backup` together, then run `catalog row-groups --run`. See [[project-rusttos]], [[feedback-one-worktree-per-session]].
