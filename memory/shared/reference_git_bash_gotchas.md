---
name: reference-git-bash-gotchas
description: "Git Bash gotchas on the desktop: TZ=America/Phoenix prints UTC so use TZ=MST7, and arguments starting with a slash such as /6EZ26 get rewritten unless MSYS_NO_PATHCONV=1"
metadata:
  node_type: memory
  type: reference
---

Merged 2026-12-07 from 2 memories: reference-git-bash-mst-time, reference-git-bash-slash-arguments.

## reference-git-bash-mst-time

Summary: In Git Bash on the desktop, TZ=America/Phoenix silently prints UTC; use TZ=MST7 or plain date
Origin session: dfe8eb70-bebc-45d2-b981-4703bed5ae51
Modified: 2026-11-09T14:57:19.108Z

On the Windows desktop, Git Bash's `date` does not know the zone name America/Phoenix: `TZ=America/Phoenix date` silently falls back to UTC (seen 2026-11-09: it printed 14:50 while the real time was 07:50 MST). A format string with a literal "MST" then mislabels UTC as MST.

Use `TZ=MST7 date '+%Y-%m-%d %H:%M:%S MST'` (POSIX zone string, works), plain `date` (the machine is on MST), or PowerShell `Get-Date`. Check against `date -u` when a time matters.

Matters because the user requires real MST times on every claim ([[feedback_verifiable_claims]], [[project_rusttos]]).

## reference-git-bash-slash-arguments

Summary: Git Bash rewrites an argument that starts with a slash (a futures symbol like /6EZ26) into a Windows path; set MSYS_NO_PATHCONV=1 or use PowerShell
Origin session: f01a6874-9ac4-4d6d-ad67-62fd9e55879b
Modified: 2026-11-29T12:22:55.028Z

Seen 2026-11-29 05:10 MST on the desktop: `rusttos-ibkr-backfill.exe --symbols /6EZ26,/6AZ26 ...` started from the Bash tool reached the program as `F:/Josh's Stuff/Git/6EZ26` and it answered "not a futures contract RustTOS maps nor a stock symbol" and exited 0 within a second. Git Bash (MSYS) converts any argument that looks like a POSIX path before a Windows program sees it.

**How to apply:** for any RustTOS program given `/SYMBOL` arguments from the Bash tool, put `export MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'` first (then give Windows style paths such as `F:/...` for folders, and start the program as `./data/bin/name.exe`), or run it from the PowerShell tool. A run that ends at once with exit 0 is the sign; read its log before believing it worked.

Related: [[reference-git-bash-gotchas]], [[project_rusttos]].
