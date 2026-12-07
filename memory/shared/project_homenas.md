---
name: project-homenas
description: "HomeNAS (F:\\GitHub Repos\\HomeNAS, private GitHub JoshuaZayne/HomeNAS since 2026-12-06): verified copy of the RAID 0 SSDs to SATA disks before the Linux NAS switch; final check gate; iCloud download built but not run"
metadata:
  node_type: memory
  type: project
  originSessionId: f9cdf5cd-4425-45c0-a395-22a268d831b7
  modified: 2026-12-07T05:49:50.032Z
---

HomeNAS moves everything off the AMD RAIDXpert2 RAID 0 arrays (C: and F:, unreadable by Linux) onto SATA disks so the Threadripper can become a Linux home NAS. Pushed private 2026-12-06 22:49 MST, commit 56d2642.

State at 2026-12-06:
1. 113 tests pass (Windows; Linux WSL 112 OK, 2 Windows-only skips).
2. SATA disks NOT plugged in yet; no real copy run yet. Owner's next steps are in docs/TODO.md.
3. iCloud Photos download (icloudpd) is built but must NOT be run until the owner says; icloudpd needs a package audit ([[project-security-toolkit-package-audit]]) and a hand sign in.
4. The final check (10_Final_Check.bat) must PASS before any RAID wipe. There is deliberately no delete command.

**Why:** the owner wants all data safe and self hosted; the RAID wipe is irreversible.
**How to apply:** never suggest wiping or formatting until the final check passes on the real disks; do not start the iCloud download yourself; open Steam (C:\Ohjoshrules, 377 GB) and REVIEW units are the owner's decisions.
