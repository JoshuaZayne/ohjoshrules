---
name: project-security-toolkit
description: "DimaskusSecurityToolkit tools: package audit before installs, full computer stress test kit, website inventory before browser wipes, and hardware verification for used computers"
metadata:
  node_type: memory
  type: project
  originSessionId: 24d3d1c5-abfb-434b-8d74-d3e7302d426f
  modified: 2026-12-08T01:24:36.122Z
---

Merged 2026-12-07 from 4 memories: project-security-toolkit-package-audit, project-security-toolkit-stress-test-kit, project-security-toolkit-website-inventory, project_hardware_verification_tool.

## project-security-toolkit-package-audit

Summary: DimaskusSecurityToolkit Invoke-PackageAudit.ps1 (2026-12-05): checks every Python/npm package and version before an install; Unsloth AMD preset; uncommitted pending the owner
Origin session: 6884e992-b232-4398-aff3-1011931bd642
Modified: 2026-12-06T02:31:13.823Z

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

## project-security-toolkit-stress-test-kit

Summary: Full computer test kit (2026-12-07) in DimaskusSecurityToolkit_AnyComputer: Rust wgpu stress test exe, driver age + CoD readiness checks, Blender runner, one FULL_COMPUTER_TEST.bat on G:\ComputerTestKit; committed and pushed 2026-12-07 as 1fbf080
Origin session: 24d3d1c5-abfb-434b-8d74-d3e7302d426f
Modified: 2026-12-08T00:11:17.639Z

Built 2026-12-07 because the owner is buying a USED computer that should have an RTX 5080 and fears a scam.
Repo F:\GitHub Repos\DimaskusSecurityToolkit_AnyComputer, branch hardware-verification-2026-12-06, COMMITTED and PUSHED 2026-12-07 18:43 MST as 1fbf080, MERGED into master (merge 5ee1c08, pushed, owner asked)
(owner decides). Roadmap: CodeMapping_Brain/content/roadmaps/2026-12-07_042024_security-toolkit-full-stress-test-kit.md.

1. stress_test/ (Rust, wgpu 30.0.1 pinned to RustTOS's vetted versions, build --offline):
   graphics FP32 speed / clock = working cores (5080 10,752 vs 5070 Ti 8,960), exact answer checks, all VRAM
   filled+verified, memory bandwidth, long run with nvidia-smi telemetry; processor clock by dependent add chain,
   AVX2 FMA load with answer sheet, memory pattern test; combined GPU+CPU phase (power supply test). Watchdog
   (120 s silence), Job Object kills helpers, report saved after every phase. Build: stress_test\Build-StressTest.ps1
   (target folder %USERPROFILE%\cargo_targets\computer_stress_test, exe copied to stress_test\bin, gitignored).
2. Driver currency + Call of Duty readiness added to scripts\Invoke-HardwareVerification.ps1 by a helper agent
   (NVIDIA RTX 50 minimum drivers, 572.16 for the 5080; AMD fTPM 3.*.0.* FAIL).
3. Blender Benchmark: scripts\Get-BlenderBenchmarkFiles.ps1, Invoke-BlenderBenchmark.ps1, BlenderBenchmarkShared.ps1,
   data in blender_benchmark\ (Blender 5.2.0). RTX 5080 OptiX median about 9,100.
4. Kit: scripts\New-ComputerTestKit.ps1 -Destination G:\ComputerTestKit (reuses the hardware stick builder),
   launcher launchers\FULL_COMPUTER_TEST.bat. -CheckOnly after visiting a seller (it drops the kit's own files
   from the hardware check's EXTRA list, so only a planted file shows; tested with one). BUILT on G: and
   checked 2026-12-07 ~05:25 MST (7,121 kit files + 10 hardware files). Desktop quick run: PASS 16 WARN 3 FAIL 0.
   PowerShell gotcha: Start-Process -PassThru needs `$null = $process.Handle` or ExitCode comes back empty.
5. Owner 2026-12-07 08:00 MST: "everything in under 3 min". Launcher default (Enter) is now
   scripts\Invoke-ThreeMinuteComputerTest.ps1: hardware check (-SkipBenchmark, ~40 s) in a hidden window IN PARALLEL
   with stress --quick (45 s GPU, 30 s CPU, 20 s combined, 1 memory pass), 175 s hard limit, prints specs + every
   FAIL/WARN. Measured 118 s on the desktop (not elevated). F = full 50 min run. Blender is full-only (3 scenes x
   30 s fixed renders, cannot fit).
6. Owner 2026-12-07 10:18 MST: wiped computer support. Do NOT clone his Windows. Reset Windows at setup screen:
   Shift+F10 runs the kit as admin with no account. scripts\Get-NvidiaDriverFiles.ps1 (NVIDIA 621.47, signature +
   INF lists DEV_2C02) and Install-NvidiaDriverIfMissing.ps1 (pnputil, only when an NVIDIA card has no NVIDIA driver)
   run before the timed test; on G:. Blank drive: linux_test_stick\ boots Omarchy 4.6.0 x86 "Try" mode (Space at
   welcome) + TESTKIT exFAT partition with linux\run_three_minute_test.sh and the Linux stress binary (built in WSL).
   The "32 GB stick" is a second GoPro microSD in the owner's carry-along USB card reader (shows as disk 4 / G:,
   same as the kit card): its 179 files (29.77 GB) were moved with SHA-256 checks to
   C:\Users\ohjos\Videos\GoPro_32GB_card_2026-12-07_164742 (receipt in C:\Users\ohjos\Machine, 0 failed, 17:10 MST).
   Write it with linux_test_stick\step3_prepare_test_card_in_reader.bat (allows disk 4 only at 40 GB or less).
   WRITTEN 2026-12-07 18:16 MST (log step3_prepare_test_stick_2026-12-07_180703.log): ISO byte for byte, TESTKIT
   25.57 GB exFAT, 12 kit files verified. Never booted yet. Gotcha: never `tail -F` a log the writer appends to
   (Git bash tail locks it, Add-Content fails, script stops); read it with FileShare ReadWrite instead. Roadmap 2026-12-07_101946_computer-test-kit-blank-computer-nvidia-driver-and-omarchy-stick.md.

**Design lesson:** a recurrence a = a*m + c with |m| < 1 converges, which washes out wrong answers; half the
accumulators use m = -1 (never settles) so a single error persists to the final check.
**Unverified:** core count thresholds (PASS at 88 percent) were never run on a real NVIDIA card; first run on a
genuine 5080 should confirm them. G: is a GoPro SD card; its footage was moved to
C:\Users\ohjos\Videos\GoPro_from_SD_card_2026-12-07_042209 with SHA-256 receipts in C:\Users\ohjos\Machine.
Related: [[project-security-toolkit]], [[project_cod_tpm_attestation]], [[feedback-no-unbounded-waits-stoppable-code]].

## project-security-toolkit-website-inventory

Summary: DimaskusSecurityToolkit (desktop version) Get-WebsiteInventory.ps1 + Clear-BrowserSiteData.ps1 (2026-12-06): capture every website and OAuth sign in BEFORE any browser wipe; uncommitted; gotchas
Origin session: f64b3a1f-afc7-4239-a409-3e07dcf471a5
Modified: 2026-12-07T06:03:35.160Z

Built 2026-12-06 because the owner asked that the desktop security code capture "all of the websites we have
ever visited before it deletes everything", to get a list of OAuth sites to sign out of after the
[[project-security-incident-fake-webex-rat-2026-11-25]] wipe.

1. Capture: `F:\GitHub Repos\DimaskusSecurityToolkit\scripts\Get-WebsiteInventory.ps1`, launcher
   `launchers\LIST_SITES_TO_SIGN_OUT.bat`. Read only, PowerShell 5.1 and 7, reads SQLite through Windows'
   own `winsqlite3.dll` from compiled C# embedded in the script. Output:
   `Desktop\Security Reports\WebsiteInventory_<date>_<time>\SIGN_OUT_LIST_<stamp>.html` plus CSVs and
   `capture_complete_<stamp>.json` (the proof file). Exit 0 COMPLETE, 1 INCOMPLETE, 2 FAILED.
2. Wipe: `scripts\Clear-BrowserSiteData.ps1`, launcher `launchers\WIPE_BROWSER_SITE_DATA.bat`. Always runs a
   NEW capture first and refuses (exit 3) unless the proof says COMPLETE, hashes match, and every needed
   file is unchanged since it was read. Rehearsal unless `-Execute`. Never run with -Execute by a session
   without the owner asking: it deletes browser data.
3. Sweep: `Invoke-SecurityResponse.ps1` got section 9b (add only): `-Clean` runs the capture first and skips
   the temp cleanup when no list was written.
4. Self test: `tests\Test-WebsiteInventory.ps1`, 57 checks, passes under pwsh 7 and powershell 5.1.
5. Status 2026-12-06 22:45 MST: COMMITTED as `b614178` on new branch `website-inventory-2026-12-06` and
   PUSHED to the private GitHub repo (owner: "also please commit and push"). Not merged to master. The
   branch also carries the earlier inspector commit 5ebb2db. The package audit work
   ([[project-security-toolkit]]) is still uncommitted in the same working folder and was
   left out on purpose (README.md was staged by hand with only this section). The any computer version
   does NOT have it and its DIFFERENCES file was not updated.
   Owner also asked that every site be a clickable link: the page now links all tiers (sections 5 and 6
   folded shut), plus a "saved sign in page" link; test count is 61.

6. Deployed 2026-12-06 22:26 MST: both scripts and the updated sweep copied to `C:\Users\ohjos\Scripts`
   (old sweep kept as `Invoke-SecurityResponse_before_2026-12-06_222634.ps1.bak`), launchers 09 and 10 in
   `Desktop\Security Tools`.
7. First real list: `Desktop\Security Reports\WebsiteInventory_2026-12-06_222645` (INCOMPLETE only because
   Chrome, Brave and Edge were open: their three cookie files). 4,204 sites, 17 sign in accounts, 475 sites
   with proof of an account, 947 saved logins, 117 OAuth sign ins, 22,230 history rows back to 2020-07-06.
   The owner still has to run launcher 09 option 2 (closes browsers) for a COMPLETE one.

8. Second commit `5580ef3` (pushed 2026-12-06 23:07 MST), tool version 1.1, on two more owner requests:
   (a) "highlight websites that might have cc or money": rows flagged MONEY (name pattern
   `$script:MoneySitePattern`) or CARD LIKELY (checkout/billing page or title, a payment service reached
   from the site via History `visits.from_visit`, or `$script:CardOnFileSites`), page switch "Show only
   money and card sites", and `saved_payment_cards_<stamp>.csv` (type, expiry, last four only where the
   browser stores that readable; never the number or name on card). Real run found 12 saved cards in
   Chrome, Brave and Edge, 101 MONEY and 106 CARD LIKELY sites.
   (b) "for apps that hold site cookies can we get the information that it holds": section 4 shows per
   app the folder and per site cookie counts, sign in cookie NAMES, validity, last used, expiry;
   `cookie_details_by_app_and_browser_<stamp>.csv` has one line per cookie. Cookie VALUES are never read:
   I told the owner that is deliberate (they are live session keys). Test count is now 78.
   Latest real page: `Desktop\Security Reports\WebsiteInventory_2026-12-06_225429` (still INCOMPLETE,
   browsers open). Older folders 222645 and 223623 are superseded.
9. The owner's add only rule was applied to this script too: a script that diffs against the previous
   commit and inserts `# ORIGINAL (kept under the add only rule): ...` above each replaced line (`//`
   inside the C# and JavaScript here strings). Do that before every commit to the toolkit.

Findings worth knowing next time:
1. Nothing in the toolkit cleared browsers before this; the 2026-11-25 wipe was done by hand in a session.
2. Chrome, Brave and Edge keep `User Data\Snapshots\<version>\<profile>` copies that "clear browsing data"
   does not touch. That is where most pre wipe history on the desktop was still found.
3. A running Chrome, Brave or Edge locks `Network\Cookies` with no sharing, so a capture with browsers open
   is always INCOMPLETE. Always running apps (Windows Search, Steam) lock theirs too, so app stores never
   count toward COMPLETE; they are listed on the page instead.
4. PowerShell 7 `ConvertFrom-Json` turns ISO date text into DateTime, 5.1 leaves text. Compare times as
   ticks (`ConvertTo-UtcTime` in the wipe script), never as text.
5. Bash heredocs in this harness collapse `\\` to `\`, so `System32\\taskkill` written through a Python
   heredoc became a TAB. Use the Edit or Write tool for anything with backslashes.
6. Test sites must have different registered names: `a.example.com` and `b.example.com` are one site to
   the tool.

## project_hardware_verification_tool

Summary: Hardware verification (true specs, spoofing) in DimaskusSecurityToolkit_AnyComputer; any OS; USB stick D:\HardwareVerification; merged into master 2026-12-07 (5ee1c08)
Origin session: 1b7f20a7-4558-49b0-bbb3-bdc98193e9b8
Modified: 2026-12-06T20:37:16.904Z

Built 2026-12-06 in F:\GitHub Repos\DimaskusSecurityToolkit_AnyComputer. Pushed 2026-12-06 to the PRIVATE repo github.com/JoshuaZayne/DimaskusSecurityToolkit_AnyComputer (created that day; it never existed before), branch hardware-verification-2026-12-06 (c6074c4, 0b63284). Merged into master 2026-12-07 as 5ee1c08 (the repo's main line is named master; GitHub's default branch was still set to the feature branch).

1. Windows: scripts/Invoke-HardwareVerification.ps1, launcher launchers/VERIFY_HARDWARE.bat (installed as "19 Verify this computer's hardware"), self test scripts/Test-HardwareVerification.ps1 (-IncludeNative).
2. Other systems: linux/hardware_verification.py via linux/run_hardware_verification.sh; self test linux/test_hardware_verification.py.
3. Rules live ONLY in the PowerShell script; scripts/Update-HardwareReferenceData.ps1 exports them plus pci.ids names into hardware_reference.json (scripts/ and linux/). Rerun it after any rule edit, then Update-ToolkitManifest.ps1.
4. USB stick: scripts/New-PortableHardwareVerificationFolder.ps1 -Destination D:\HardwareVerification (SanDisk Ultra, FAT32). From the stick, reports go to Reports\<computer name>. -CheckOnly compares the stick with the repo.
5. Never tested on a real Pi, Mac or FreeBSD box, only sample command output.

**Why:** owner wants to validate used computers (specs real, no HWID spoofing). No ban lookup exists; the tool must keep saying so.
**How to apply:** edit rules in the .ps1, regenerate the JSON, run both self tests, rebuild the stick. In Bash heredocs a doubled backslash can arrive as one (it turned a path's \r into a carriage return once), so use the Edit tool for text with backslashes. Roadmap: CodeMapping_Brain/content/roadmaps/2026-12-06_030746_security-toolkit-hardware-verification.md (not committed there: that repo has other sessions' uncommitted work). Related: [[project_security_incident_fake_webex_rat_2026-11-25]].
