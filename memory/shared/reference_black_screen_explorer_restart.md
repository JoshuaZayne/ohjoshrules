---
name: reference-black-screen-explorer-restart
description: "Black screen with no taskbar after ending 'Windows Explorer' in Task Manager: start explorer.exe again; fixed 2026-12-06"
metadata:
  type: reference
---

On 2026-12-06 the user accidentally ended the Windows Explorer task in Task Manager on DimaskusPC, and the screen went black (no taskbar, no desktop).

What was found: two explorer.exe processes still ran, but both were folder window copies (command line `/factory,{75dff2b7-...} -Embedding`), so "is explorer running" looked true. The real test is whether the taskbar window exists: user32 FindWindow('Shell_TrayWnd') returned 0.

Fix that worked: `Start-Process "$env:WINDIR\explorer.exe"` (a plain start with no arguments). The taskbar came back within 1 second as a new process with the command line `"C:\WINDOWS\explorer.exe"`. Fallback if a plain start only opens a folder: stop every explorer process, then start explorer.exe again.

The user can do it themselves: Ctrl+Shift+Esc, then File, Run new task, type `explorer`, Enter.
