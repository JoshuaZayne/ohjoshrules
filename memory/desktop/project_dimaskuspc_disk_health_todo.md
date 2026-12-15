---
name: project_dimaskuspc_disk_health_todo
description: DimaskusPC SATA disk health TODO after 2026-12-14 freeze and RaidPort0 resets. REMINDER: when owner asks "whats next", "what's next", "next steps" or similar, surface the open items here (P1 first) and point to SSH_Setup TODO.md as source of truth.
metadata: 
  node_type: memory
  type: project
---

<!-- device: desktop -->

# DimaskusPC disk health TODO (2026-12-14)

Source of truth: `F:\GitHub Repos\SSH_Setup\TODO.md` (committed 2026-12-14).
Read it before answering "whats next" — this note is the pointer.

## What happened

- 2026-12-14 freeze: Kernel-Power 41 BugcheckCode=0, EventLog 6008
  (previous shutdown 19:23:01 unexpected), boot 23:14:33. No dump, no
  WHEA/TDR. Hard hang or power loss, not a BSOD.
- RaidPort0 = single AMD SATA AHCI controller (storahci) for all 5 HDDs
  (D/E/G WD 4TB, H/I Toshiba 16TB). OS C: is NVMe RAID, not on it.
- Error bursts: D: 902x disk 51 on 2026-11-18; H: 2155x disk 51 + 186x
  disk 7 bad block on 2026-12-05/06; I: 585x disk 153 Nov29-Dec05;
  2026-12-14 two storahci 129 resets, first in 90 days.
- SMART (elevated WMI dump): 05/C5/C6/C7 = 0 on all drives (no bad
  sectors pending, no cable CRC errors), temps 41-43C, PredictFailure
  False. WD load/unload C1 wear is the concern: D 261676 (norm 113),
  E 408542 (norm 64), G 661649 (norm 1, at threshold).

## Done 2026-12-14

- Pulled SSH_Setup to 45681a7, ran new desk diagnose (2f) + verify.
- Fix applied: hard disk spin-down off, AC+DC timeout 0 (was 1200s/600s),
  verified. Reversible via powercfg. Never-spin-down does not by itself
  damage HDDs; watch temps <50C.

## Open - remind owner of these when he asks whats next

P1: (1) Monitor 7-14 days for new storahci 129 / disk 51/153/7 after the
spin-down fix - if they stop, spin-up timeout was the cause.
(2) Backup priority: G: first (C1 norm 1), then H: (Dec bad blocks), then D:.
P2: wdidle3 to 300s on the 3 WD drives to stop 8-second idle head-parking
wear (backup first, admin, reboot, verify; ask before running).
P3 maintenance window (backup first): chkdsk H: /scan elevated (online
NTFS metadata scan only, not a surface read), then long SMART self-test
on H: ~15-25h (firmware full-surface read for unreadable sectors).
P3 only if resets return: swap SATA cable/port per drive, then disable
AHCI HIPM. If Kernel-Power 41 freezes repeat with no disk errors,
investigate PSU/GPU/AMD driver instead.
Code TODO: verify_ssh_setup.ps1 line 168 watt_tracker path bug
(scripts\monitor vs scripts\5_monitor).

Related: [[project_ssh_setup]]
