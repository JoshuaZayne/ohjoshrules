---
name: project-omarchy-pi4
description: "Omarchy on the Pi 4 (2026-12-06): Pi 4 needs pftf UEFI firmware on the SD card, installer on PNY stick, free space install; scripts in RaspberryPIE_Claude_Install_setup branch omarchy-pi4"
metadata:
  node_type: memory
  type: project
  originSessionId: 599d70cf-c7e2-4056-86bb-cf7cf5bf6abb
  modified: 2026-12-06T09:38:08.533Z
---

Owner wants Omarchy (Arch + Hyprland) on a Raspberry Pi 4 Model B (RAM unknown) that boots straight from the 238 GB microSD card, plus Ollama with a 1B model (llama3.2:1b) and VS Code.

Key facts found 2026-12-06:
1. Omarchy 4.6.0 aarch64 ISO is plain UEFI, no Pi boot files; a Pi 4 needs pftf/RPi4 UEFI firmware (v1.53 used) in Devicetree mode, RAM limit off.
2. Layout: card = MBR, 512 MB FAT32 type 0xEF firmware partition, rest empty; installer on the 16 GB PNY stick; Omarchy "Free space install" onto the card (full disk install would erase the firmware).
3. thinkorswim, IB Gateway: not officially ARM Linux; owner has a separate repo IBKR_Install_raspie_IGversion. Steam: not realistic on a Pi 4.
4. PNY stick held family photos and an ultrasound folder; backed up to C:\Users\ohjos\Archive\PNY_16GB_USB_backup_2026-12-06_023004 with a hash verify report that gates erasing it.

Scripts and guide: F:\GitHub Repos\RaspberryPIE_Claude_Install_setup\omarchy-pi4\ (branch omarchy-pi4, commit d2c1807, pushed to GitHub 2026-12-06; not merged to main). Older copies in C:\Users\ohjos\Machine\omarchy_card_flash are superseded. Related: [[feedback_uac_prompt_from_session]].
