---
name: project-omarchy-pi4
description: "Omarchy on the Pi 4 (2026-12-06): Pi 4 needs pftf UEFI firmware on the SD card, installer on PNY stick, free space install; scripts in RaspberryPIE_Claude_Install_setup main, omarchy-pi4/ folder"
metadata:
  node_type: memory
  type: project
  originSessionId: 599d70cf-c7e2-4056-86bb-cf7cf5bf6abb
  modified: 2026-12-06T11:02:42.991Z
---

Owner wants Omarchy (Arch + Hyprland) on a Raspberry Pi 4 Model B (RAM unknown) that boots straight from the 238 GB microSD card, plus Ollama with a 1B model (llama3.2:1b) and VS Code.

Key facts found 2026-12-06:
1. Omarchy 4.6.0 aarch64 ISO is plain UEFI, no Pi boot files; a Pi 4 needs pftf/RPi4 UEFI firmware (v1.53 used) in Devicetree mode, RAM limit off.
2. Layout: card = MBR, 512 MB FAT32 type 0xEF firmware partition, rest empty; installer on the 16 GB PNY stick; Omarchy "Free space install" onto the card (full disk install would erase the firmware).
3. thinkorswim, IB Gateway: not officially ARM Linux; owner has a separate repo IBKR_Install_raspie_IGversion. Steam: not realistic on a Pi 4.
4. PNY stick held family photos and an ultrasound folder; backed up to C:\Users\ohjos\Archive\PNY_16GB_USB_backup_2026-12-06_023004 with a hash verify report that gates erasing it.

Scripts and guide: F:\GitHub Repos\RaspberryPIE_Claude_Install_setup\omarchy-pi4\ (on main since merge 91df455, pushed 2026-12-06; branch omarchy-pi4 deleted locally and on GitHub at the owner's request). Steps: step1_download_and_verify (newest stable Omarchy via nightly.omarchy.org/stable/latest.json, GPG pinned key; newest stable pftf firmware; writes downloads\manifest.json), step2_verify_backup.py, step3_prepare_drives.ps1 -Part Card|Stick|Both (launchers step3, step3a card only, step3b stick only), steps 4 and 5 by hand on the Pi (GUIDE.md), step6_pi_setup.sh runs ON the Pi from the card. Shared logging in shared_functions.ps1; each run writes .log, .terminal.log and a .code snapshot with diffs into logs\ (owner asked for logs that capture everything, code included).

State 2026-12-06 03:42 MST: BOTH drives READY (card 0xEF firmware partition, stick verified byte for byte, Omarchy 4.6.0). Next: the Pi (both drives in at once, firmware menu, free space install). Pi side never run yet; fix GUIDE.md from the first real run.

Gotcha: Git for Windows gpg needs /c/ style paths, and exits 2 in window-less processes (gpg-agent cannot start) even on success; judge by IMPORT_OK / VALIDSIG status lines. C:\Users\ohjos\Machine\omarchy_card_flash holds stale old-name copies (deleting needs the owner's OK). Related: [[feedback_uac_prompt_from_session]].
