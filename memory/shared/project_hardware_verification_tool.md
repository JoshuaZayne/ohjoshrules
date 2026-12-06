---
name: project_hardware_verification_tool
description: "Hardware verification (true specs, spoofing) in DimaskusSecurityToolkit_AnyComputer; Windows + Linux/Pi/macOS/FreeBSD; uncommitted 2026-12-06"
metadata:
  node_type: memory
  type: project
  originSessionId: 1b7f20a7-4558-49b0-bbb3-bdc98193e9b8
  modified: 2026-12-06T11:42:08.787Z
---

Built 2026-12-06 in F:\GitHub Repos\DimaskusSecurityToolkit_AnyComputer, NOT committed (owner has not said to).

1. Windows: scripts/Invoke-HardwareVerification.ps1, launcher launchers/VERIFY_HARDWARE.bat (installed as "19 Verify this computer's hardware"), self test scripts/Test-HardwareVerification.ps1 (-IncludeNative).
2. Other systems: linux/hardware_verification.py via linux/run_hardware_verification.sh; self test linux/test_hardware_verification.py.
3. Rules live ONLY in the PowerShell script; scripts/Update-HardwareReferenceData.ps1 exports them plus pci.ids names into hardware_reference.json (scripts/ and linux/). Rerun it after any rule edit, then Update-ToolkitManifest.ps1.
4. Never tested on a real Pi, Mac or FreeBSD box, only sample command output.

**Why:** owner wants to validate used computers (specs real, no HWID spoofing). No ban lookup exists; the tool must keep saying so.
**How to apply:** edit rules in the .ps1, regenerate the JSON, run both self tests. See roadmap CodeMapping_Brain/content/roadmaps/2026-12-06_030746_security-toolkit-hardware-verification.md. Related: [[project_security_incident_fake_webex_rat_2026-11-25]].
