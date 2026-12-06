---
name: project-security-toolkit-package-audit
description: "DimaskusSecurityToolkit Invoke-PackageAudit.ps1 (2026-12-05): checks every Python/npm package and version before an install; Unsloth AMD preset; uncommitted pending the owner"
metadata:
  node_type: memory
  type: project
  originSessionId: 6884e992-b232-4398-aff3-1011931bd642
  modified: 2026-12-06T02:31:13.823Z
---

Built 2026-12-05 because the owner asked to check "every single one" of the packages an installer pulls in,
before installing, starting with Unsloth Studio (`irm https://unsloth.ai/install.ps1 | iex`).

1. Tool: `F:\GitHub Repos\DimaskusSecurityToolkit\scripts\Invoke-PackageAudit.ps1`, launcher
   `launchers\AUDIT_PACKAGES.bat`, preset `presets\unsloth_windows_amd_gfx1100.json`, self test
   `tests\Test-PackageAudit.ps1` (54 offline, 58 with -Live). Roadmap:
   CodeMapping_Brain/content/roadmaps/2026-12-05_183815_security-toolkit-package-audit.md.
2. Status 2026-12-05 19:40 MST: files UNCOMMITTED in that repo; the owner has not yet said to commit or push.
3. The owner had NOT yet installed Unsloth. Plan given: audit before (option 1), install with
   UNSLOTH_SKIP_AUTOSTART=1, audit the installed venv `%USERPROFILE%\.unsloth\studio\unsloth_studio` (option 2)
   before first use.

**Why:** the desktop had a RAT compromise on 2026-11-25 ([[project-security-incident-fake-webex-rat-2026-11-25]]),
so installs are vetted first.

**How to apply:** when Unsloth updates install.ps1, the preset's version floors and AMD tag (rocm7.14.0) must be
updated from the lines named in its notes. The rocm source archive is approved by SHA-256 only; a new archive
must be re-read before approving. Desktop GPU is AMD RX 7900 XTX (gfx1100), so Unsloth takes the AMD ROCm path.
