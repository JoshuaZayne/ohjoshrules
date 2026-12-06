---
name: project_hardware_verification_tool
description: "Hardware verification (true specs, spoofing) in DimaskusSecurityToolkit_AnyComputer; any OS; USB stick D:\\HardwareVerification; pushed, not merged"
metadata:
  node_type: memory
  type: project
  originSessionId: 1b7f20a7-4558-49b0-bbb3-bdc98193e9b8
  modified: 2026-12-06T20:37:16.904Z
---

Built 2026-12-06 in F:\GitHub Repos\DimaskusSecurityToolkit_AnyComputer. Pushed 2026-12-06 to the PRIVATE repo github.com/JoshuaZayne/DimaskusSecurityToolkit_AnyComputer (created that day; it never existed before), branch hardware-verification-2026-12-06 (c6074c4, 0b63284). NOT merged into master: owner decides.

1. Windows: scripts/Invoke-HardwareVerification.ps1, launcher launchers/VERIFY_HARDWARE.bat (installed as "19 Verify this computer's hardware"), self test scripts/Test-HardwareVerification.ps1 (-IncludeNative).
2. Other systems: linux/hardware_verification.py via linux/run_hardware_verification.sh; self test linux/test_hardware_verification.py.
3. Rules live ONLY in the PowerShell script; scripts/Update-HardwareReferenceData.ps1 exports them plus pci.ids names into hardware_reference.json (scripts/ and linux/). Rerun it after any rule edit, then Update-ToolkitManifest.ps1.
4. USB stick: scripts/New-PortableHardwareVerificationFolder.ps1 -Destination D:\HardwareVerification (SanDisk Ultra, FAT32). From the stick, reports go to Reports\<computer name>. -CheckOnly compares the stick with the repo.
5. Never tested on a real Pi, Mac or FreeBSD box, only sample command output.

**Why:** owner wants to validate used computers (specs real, no HWID spoofing). No ban lookup exists; the tool must keep saying so.
**How to apply:** edit rules in the .ps1, regenerate the JSON, run both self tests, rebuild the stick. In Bash heredocs a doubled backslash can arrive as one (it turned a path's \r into a carriage return once), so use the Edit tool for text with backslashes. Roadmap: CodeMapping_Brain/content/roadmaps/2026-12-06_030746_security-toolkit-hardware-verification.md (not committed there: that repo has other sessions' uncommitted work). Related: [[project_security_incident_fake_webex_rat_2026-11-25]].
