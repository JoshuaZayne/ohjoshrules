---
name: reference-outlook-mail-access
description: "Reading the user's mail: Classic Outlook through PowerShell COM (stores, send and draft gotchas), Gmail through MCP, Graph, and New Outlook having no COM"
metadata:
  node_type: memory
  type: reference
---

Merged 2026-12-07 from 2 memories: reference_check_email_outlook_com, reference_new_outlook_com.

## reference_check_email_outlook_com

Summary: How to read/search the user's email — Classic Outlook (hotmail) via PowerShell COM, and Gmail via MCP
Origin session: c20cac6a-98c1-41e5-9601-db94a22bcc15
Modified: 2026-11-09T04:32:53.803Z

**UPDATE 2026-10-04: all 9 stores open via COM again; first call may throw RPC_E_CALL_REJECTED (retry after 5s), and call `$ns.SendAndReceive($false)` + wait ~60s before trusting Sent Items. The two Gmail stores in Outlook were stale (last sync ~2026-09-20).** OLD NOTE: **BROKEN SINCE 2026-08-07, still broken 2026-08-11 — check this before trusting anything below.** A MAPI shared-resource exhaustion left **8 of the 10 stores unopenable by COM** (`.Folders` reads back null), and an Outlook restart on 2026-08-09 did NOT fix it. Dead: `joshua.a.zayne@hotmail.com`, `joshua.a.zayne@gmail.com`, `u0773052@utah.edu`, `dimaskusllc@gmail.com`, `ojoshrules@hotmail.com`, `zaynesbot@`, `zaynebots@`. Only **`ohjoshrules@hotmail.com`** still syncs; the other .ost files are frozen at 2026-08-07 01:13, so **offline .ost parsing cannot see recent mail either**. Until repaired, the only reliable route is having the user drag messages into a folder and parsing the `.msg`/`.eml` off disk (`extract_msg`, or stdlib `email` — remember `iter_attachments()`, and note `py -3.12` is the interpreter with `pypff`/`extract_msg`). Diagnostic trap: do **not** call GC/`Clear-ComGarbage` inside a `foreach` over `$ns.Folders` — it kills the enumerator and every later mailbox then fakes a dead-store error; fetch each mailbox **by name** instead. See [[project-thicket-hill-highland-dispute]].

The user reads email in **Classic Outlook (desktop)**. Accounts: **joshua.a.zayne@hotmail.com** (Outlook/hotmail, the one used for the Ram deal) and **ohjoshrules@gmail.com** (Gmail, connected via the claude.ai Gmail MCP). Also has ohjoshrules@hotmail.com.

**To search / read Outlook mail, use PowerShell + Outlook COM** (not the Gmail MCP — that's only the gmail account):
- `$ol = New-Object -ComObject Outlook.Application; $ns = $ol.GetNamespace("MAPI"); $null = $ns.CurrentUser` — the `CurrentUser` access is the **COM warm-up** that prevents CreateItem/read errors.
- Inboxes across all accounts: `$ns.GetDefaultFolder(6)` (Inbox) plus `foreach ($f in $ns.Folders) { $f.Folders["Inbox"] }`. Sent = `GetDefaultFolder(5)` / `$f.Folders["Sent Items"]`.
- Sort newest-first: `$items = $inb.Items; $items.Sort("[ReceivedTime]", $true)`, then bound the loop (`if ($n -gt 150) break`) — don't scan the whole store.
- Filter on `$m.SenderEmailAddress`, `$m.Subject`; read `$m.Body`, `$m.UnRead`, `$m.ReceivedTime`, `$m.ConversationTopic`. Dealer emails append an **eLead tracking footer** — strip everything from `"---Please Do Not Delete"`.
- **Create a draft:** `$mail = $ol.CreateItem(0)`; set `.Subject`, `.To`, `.HTMLBody`; pick the sending account via `foreach ($a in $ol.Session.Accounts){ if ($a.SmtpAddress -eq "...") { $mail.SendUsingAccount = $a } }`; `.Display()` opens it for review (Outlook launches if closed). Build HTML with `@'...'@` single-quoted here-strings (literal `$`, no interpolation of prices) and use HTML entities (`&mdash;`, `&ndash;`) to dodge console-encoding mangling.

**Multi-account gotcha (the source of "search errors"):** the profile has ~10 mail stores, and **3 are NOT normal mailboxes** — "Public Folders - u0773052@utah.edu", the **iCloud** add-in store, and the utah.edu Exchange store. Blindly looping every store and doing `$store.Folders["Inbox"]` (or `$ns.Folders[...]`) **errors** on those. Fixes that make search bulletproof: (1) COM warm-up first; (2) **skip Public Folders** + wrap each `$store.GetRootFolder()` / `.Folders.Item("Inbox")` in try/catch; (3) only read **mail items** — `if ($it.Class -ne 43) { continue }` — meeting/receipt items throw on `.SenderEmailAddress`; (4) guard `$items.Sort("[ReceivedTime]",$true)`; (5) date cutoff + item cap so a huge mailbox doesn't hang. Reusable tool: **`F:\iCloudDrive\Documents\Carvana Ram\Search-Outlook.ps1`** (`-Query` regex, `-Account` filter, `-Days`, `-Max`, `-IncludeSent`). The deal account is **joshua.a.zayne@hotmail.com**; the default/CurrentUser store is ohjoshrules@hotmail.com.

**Gmail MCP is connected to olivia.m.zayne@gmail.com (not the user's own mailbox, as of 2026-10-04); don't use it to search the user's mail.** Old note: **Gmail account** (ohjoshrules@gmail.com): use the MCP tools — `search_threads`, `get_message`, `create_draft` (note: draft attachments are flaky; embed data in the HTML body). create_draft requires a recipient (To/Cc/Bcc). See [[project-ram3500-truck]] for the deal this was used on.

**Send gotcha (2026-10-14):** setting `$mail.SendUsingAccount` to joshua.a.zayne@hotmail.com inside a `Start-Job` was silently ignored. The mail went out from the default account ohjoshrules@hotmail.com, with the copy in that store's Sent Items. Check the actual sender after sending. A send attempted while Outlook was still starting up hung the COM call; once the main window had loaded, the same code sent instantly.

**Send fix that works (2026-10-14):** create the item in the target account's own Drafts (`$acct.DeliveryStore.GetDefaultFolder(16).Items.Add(0)`), set the account with `$m.GetType().InvokeMember("SendUsingAccount","SetProperty",$null,$m,@($acct))`, read back `$m.SendUsingAccount.SmtpAddress` and abort if wrong. This sent correctly from joshua.a.zayne@gmail.com (confirmed in the recipient's Gmail). The gmail IMAP account leaves no copy in Outlook's Sent folders, so verify via a recipient instead. Script: scratchpad send_final.ps1 pattern.

**Learned 2026-11-06 (drafts):** the reusable draft tool is `ThicketHillProperty/scripts/create_outlook_draft.ps1` (HTML file in, draft in the account's own Drafts, Display, never sends); see [[feedback_outlook_drafts_recipe]]. After agy's retry loop, Outlook showed "Outlook has exhausted all shared resources" (dialog titled "Outlook Data File") even after restarts, because other processes kept OLMAPI32.DLL loaded: iCloudOutlookConfig64.exe and mmgaserver.exe (background, safe to stop) plus Word, Excel and OneNote (user documents, ask first). A force-closed Outlook asks "start in safe mode?" next launch; answer No. Find MAPI holders with `Get-Process | where Modules -match 'olmapi32|msmapi32|mapi32'`.

**Learned 2026-11-08 (reading without Outlook):** Graph reads joshua.a.zayne@hotmail.com with classic Outlook closed: dot-source `ThicketHillProperty/scripts/GraphAuth.ps1`, then GET `/me/messages?$search=...` and `/attachments`; prefer narrow search terms (broad ones like "change order" pull unrelated mail). Gmail MCP DOES give attachments: `get_message` with `messageFormat: RAW` saves base64url MIME to a tool-results file; decode with Python `email` + `iter_attachments()`. Older notes saying the connector cannot download attachments are out of date.

**Learned 2026-10-20:** (1) An open "Reminders" dialog makes COM calls fail with RPC_E_CALL_REJECTED / RPC_E_SERVERCALL_RETRYLATER; wrap every call in a retry loop and run the whole COM script inside `Start-Job` with `Wait-Job -Timeout` so a stuck dialog cannot hang the session. (2) In PowerShell, returning a COM collection (e.g. `$folder.Items`) through a helper function unrolls it; get `.Items` and call `.Sort()` directly. Do not name a helper `R` (built-in alias for Invoke-History). (3) `$ns.OpenSharedItem(path.msg)` locks the file until `$item.Close(1)`; a second open of the same file fails and the previous `$item` silently gets attached again, so verify embedded attachments by saving and reopening them. (4) Before rewriting an open draft, close its Inspector with `Close(0)` (save); then find it again via `Items.Sort("[LastModificationTime]",$true)` + `GetFirst()`. (5) The Gmail MCP connector is olivia.m.zayne@gmail.com; mail sent to dimaskusllc@gmail.com cannot be read, so ask the user to forward to joshua.a.zayne@hotmail.com.

## reference_new_outlook_com

Summary: How to read the user's Outlook.com/hotmail mail on this Windows PC; New Outlook has no COM/MAPI, must use classic Outlook
Origin session: 1b737734-5063-4aa8-9b83-fa47a43e091d

On this Windows PC the user runs **"New Outlook for Windows"** (`Microsoft.OutlookForWindows_8wekyb3d8bbwe`). New Outlook exposes **NO MAPI/COM automation** and keeps **almost no local mail cache**, so `New-Object -ComObject Outlook.Application` attaches only to the **classic Outlook** profile, which by default holds just `u0773052@utah.edu` (school).

The user's real personal mail is in **Microsoft/Outlook.com accounts**: `joshua.a.zayne@hotmail.com` (the big one, ~2,966 inbox), `ohjoshrules@hotmail.com`, `ojoshrules@hotmail.com`, plus `zaynebots@`/`zaynesbot@hotmail.com`. The connected claude.ai **Gmail** MCP only sees `ohjoshrules@gmail.com` (which does aggregate `ohjoshrules@hotmail.com` mail, but NOT the joshua.a.zayne accounts).

**To read these accounts locally:**
1. Discover signed-in MS accounts: `Get-ChildItem 'HKCU:\Software\Microsoft\IdentityCRL\UserExtendedProperties'`.
2. Launch classic Outlook: `C:\Program Files\Microsoft Office\root\Office16\OUTLOOK.EXE` (user toggles "New Outlook" off if it reopens new).
3. User does **File > Add Account** for the desired hotmail address; it creates a `.ost` and syncs.
4. Read via COM: `[Runtime.InteropServices.Marshal]::GetActiveObject("Outlook.Application")`, then `GetNamespace("MAPI").Folders`. Each added account = one store. If COM throws `0x80080005 Server execution failed`, Outlook is still starting/showing a dialog: wait and retry.
5. **Search fast**: filter by date range + keyword on Subject/Sender; do NOT iterate `.Items` one-by-one over thousands of messages (slow, may background-timeout). HTMLBody saved to .html then Edge headless `--print-to-pdf` makes clean PDF receipts.

Used for [[project_travel_expenses_may2026]].

**Learned 2026-12-09 (read only Graph search that cannot hang):** the DPAPI refresh token (SecureString file, read with ConvertTo-SecureString, NOT ProtectedData.Unprotect) refuses scope Mail.Read (AADSTS70000) but accepts `Mail.ReadWrite`. A refresh only script (no device code fallback, Invoke-RestMethod -TimeoutSec) with `$search="term"` per term worked; pass terms as one pipe separated string because `powershell -File` does not pass arrays. The Gmail MCP connector is still oliviamzayne@gmail.com (not the user's mail).
