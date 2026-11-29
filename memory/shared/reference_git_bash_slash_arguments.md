---
name: reference-git-bash-slash-arguments
description: Git Bash rewrites an argument that starts with a slash (a futures symbol like /6EZ26) into a Windows path; set MSYS_NO_PATHCONV=1 or use PowerShell
metadata:
  node_type: memory
  type: reference
  originSessionId: f01a6874-9ac4-4d6d-ad67-62fd9e55879b
  modified: 2026-11-29T12:22:55.028Z
---

Seen 2026-11-29 05:10 MST on the desktop: `rusttos-ibkr-backfill.exe --symbols /6EZ26,/6AZ26 ...` started from the Bash tool reached the program as `F:/Josh's Stuff/Git/6EZ26` and it answered "not a futures contract RustTOS maps nor a stock symbol" and exited 0 within a second. Git Bash (MSYS) converts any argument that looks like a POSIX path before a Windows program sees it.

**How to apply:** for any RustTOS program given `/SYMBOL` arguments from the Bash tool, put `export MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'` first (then give Windows style paths such as `F:/...` for folders, and start the program as `./data/bin/name.exe`), or run it from the PowerShell tool. A run that ends at once with exit 0 is the sign; read its log before believing it worked.

Related: [[reference-git-bash-mst-time]], [[project_rusttos]].
