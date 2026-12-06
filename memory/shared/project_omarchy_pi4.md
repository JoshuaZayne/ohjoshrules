---
name: project-omarchy-pi4
description: "Omarchy on the Pi 4 (2026-12-06): Pi 4 needs pftf UEFI firmware on the SD card, installer on PNY stick, free space install; scripts in RaspberryPIE_Claude_Install_setup branch omarchy-pi4"
metadata:
  node_type: memory
  type: project
  originSessionId: 599d70cf-c7e2-4056-86bb-cf7cf5bf6abb
  modified: 2026-12-06T10:28:32.536Z
---

Owner wants Omarchy (Arch + Hyprland) on a Raspberry Pi 4 Model B (RAM unknown) that boots straight from the 238 GB microSD card, plus Ollama with a 1B model (llama3.2:1b) and VS Code.

Key facts found 2026-12-06:
1. Omarchy 4.6.0 aarch64 ISO is plain UEFI, no Pi boot files; a Pi 4 needs pftf/RPi4 UEFI firmware (v1.53 used) in Devicetree mode, RAM limit off.
2. Layout: card = MBR, 512 MB FAT32 type 0xEF firmware partition, rest empty; installer on the 16 GB PNY stick; Omarchy "Free space install" onto the card (full disk install would erase the firmware).
3. thinkorswim, IB Gateway: not officially ARM Linux; owner has a separate repo IBKR_Install_raspie_IGversion. Steam: not realistic on a Pi 4.
4. PNY stick held family photos and an ultrasound folder; backed up to C:\Users\ohjos\Archive\PNY_16GB_USB_backup_2026-12-06_023004 with a hash verify report that gates erasing it.

Scripts and guide: F:\GitHub Repos\RaspberryPIE_Claude_Install_setup\omarchy-pi4\ (branch omarchy-pi4, pushed; head d3cf063 as of 2026-12-06 03:28 MST; not merged to main). Files are named by guide step: step2_verify_backup.py, step3_prepare_drives.bat/.ps1, step6_pi_setup.sh. Each step 3 run writes into logs\ a .log, a .terminal.log (word for word window copy) and a .code snapshot with diffs vs the previous run; the owner asked for logs that capture everything, code included. Card was erased 2026-12-06 03:18; stick untouched until a successful run. C:\Users\ohjos\Machine\omarchy_card_flash holds stale old-name copies (deleting needs the owner's OK). Related: [[feedback_uac_prompt_from_session]].
