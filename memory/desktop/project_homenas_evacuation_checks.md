---
name: project_homenas_evacuation_checks
description: "HomeNAS evacuation resume: docs/RESTART_EVACUATION_CHECKS.md. Step 1 BLOCKED 2026-12-23, five SATA disks unplugged. Read it before RAID or drive work."
metadata:
  node_type: memory
  type: project
  originSessionId: grok-2026-12-23
---

<!-- device: desktop -->

# HomeNAS evacuation checks (resume here)

Source of truth: `F:\GitHub Repos\HomeNAS\docs\RESTART_EVACUATION_CHECKS.md` in JoshuaZayne/HomeNAS.

Read that file before answering where the NAS copy stands, before plugging drives, and before any talk of removing the RAID card. Then run the resume query in its "How a later session resumes" section and update the Result lines plus the position log at the bottom.

Position measured 2026-12-23 22:23:22 -07 on DIMASKUSPC:

1. Current step: 1, state BLOCKED. Only AMD-RAID Array 1 (C:, "Windows 10 Raid") and Array 2 (F:, "1TB RAID") were attached.
2. The five SATA serials were absent: WD-WCC7K4HEUZR3, WD-WCC7K5UNFFLD, WD-WCC7K6VZY17D, Toshiba 1180A16SFVGG, Toshiba 81G0A12YFVGG.
3. Next action: full shutdown (hibernate is already off), plug in the five SATA disks, boot, rerun the query, fill step 1.
4. Final check is still FAIL: `F:\GitHub Repos\HomeNAS\reports\final_check_2026-12-15_003746.txt`. Do not wipe the RAID.
5. C:\found.000 through C:\found.031 exist and this account cannot read them. Step 4 check 9 needs an elevated listing before anyone skips them.

Each of the 11 steps has 15 checks. A step is DONE only when every Result line is PASS. Match disks by serial and by `.homenas_volume.json`, never by the letters in the December map.

Related: [[project_homenas]], [[project_dimaskuspc_disk_health_todo]].
