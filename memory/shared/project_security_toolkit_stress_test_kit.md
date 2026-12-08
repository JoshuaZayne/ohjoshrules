---
name: project-security-toolkit-stress-test-kit
description: "Full computer test kit (2026-12-07) in DimaskusSecurityToolkit_AnyComputer: Rust wgpu stress test exe, driver age + CoD readiness checks, Blender runner, one FULL_COMPUTER_TEST.bat on G:\\ComputerTestKit; uncommitted"
metadata:
  node_type: memory
  type: project
  originSessionId: 24d3d1c5-abfb-434b-8d74-d3e7302d426f
  modified: 2026-12-08T00:11:17.639Z
---

Built 2026-12-07 because the owner is buying a USED computer that should have an RTX 5080 and fears a scam.
Repo F:\GitHub Repos\DimaskusSecurityToolkit_AnyComputer, branch hardware-verification-2026-12-06, all UNCOMMITTED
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
   Write it with linux_test_stick\step3_prepare_test_card_in_reader.bat (allows disk 4 only at 40 GB or less). Roadmap 2026-12-07_101946_computer-test-kit-blank-computer-nvidia-driver-and-omarchy-stick.md.

**Design lesson:** a recurrence a = a*m + c with |m| < 1 converges, which washes out wrong answers; half the
accumulators use m = -1 (never settles) so a single error persists to the final check.
**Unverified:** core count thresholds (PASS at 88 percent) were never run on a real NVIDIA card; first run on a
genuine 5080 should confirm them. G: is a GoPro SD card; its footage was moved to
C:\Users\ohjos\Videos\GoPro_from_SD_card_2026-12-07_042209 with SHA-256 receipts in C:\Users\ohjos\Machine.
Related: [[project_hardware_verification_tool]], [[project_cod_tpm_attestation]], [[feedback-no-unbounded-waits-stoppable-code]].
