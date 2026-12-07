---
name: project-security-toolkit-website-inventory
description: "DimaskusSecurityToolkit (desktop version) Get-WebsiteInventory.ps1 + Clear-BrowserSiteData.ps1 (2026-12-06): capture every website and OAuth sign in BEFORE any browser wipe; uncommitted; gotchas"
metadata:
  node_type: memory
  type: project
  originSessionId: f64b3a1f-afc7-4239-a409-3e07dcf471a5
  modified: 2026-12-07T06:03:35.160Z
---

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
   ([[project-security-toolkit-package-audit]]) is still uncommitted in the same working folder and was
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
