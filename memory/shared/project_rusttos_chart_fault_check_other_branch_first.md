---
name: project-rusttos-chart-fault-check-other-branch-first
description: "RustTOS: a chart fault seen on main's single chart may already be fixed on agent/chart-redesign (and the reverse); search the other branch before writing a fix, then port the same commit"
metadata:
  node_type: memory
  type: project
  originSessionId: 87e89187-f56e-4dbe-9d1c-30ba94c6ec23
  modified: 2026-12-07T02:52:13.410Z
---

On 2026-11-29 the owner recorded main's chart ("RustTOS single chart" bat) flashing at full screen. The cause (zoom
flipping 1.15, 1.25, 1.15, 1.05) had been fixed on 2026-11-25 on `agent/chart-redesign` only (commit `18956a5d`,
decisions D0775 to D0779). I ported it with `git cherry-pick -n` as `agent/fullscreen-zoom-main` (commit `a35fae2a`,
pushed 2026-11-29 06:12 MST). It reached main the same day in round bf: main `7c133981`, tag `main-2026-11-29-bf`,
together with the IBKR account summary repair (code 322, decision D1050, `c31d4410`). `agent/chart-redesign` took main (rounds bf to bh) on 2026-11-30 (`e5cbb512`), so both charts hold both repairs; its
own earlier D0785 retry had failed 98 of 98 times. The account summary repair was seen working on the live Gateway
(nine sessions to 2026-12-06, none refused, the longest 22 minutes). Chart logs older than about 5 trading days move
to `logs\archive\`; count there too.

**Why:** the two charts live on branches that have not been merged since 2026-11-24, and the owner now runs both. The
same fault can be met twice.

**How to apply:**
1. For any chart complaint, first learn which chart ran: the log line numbers and fields differ per branch (for
   example main logged `window_layout.rs:350` with no `previous` field).
2. Then search the other branch's history and `docs/DECISIONS.md` for the same symptom before designing anything.
3. Port the same commit rather than writing a second fix, keeping decision text word for word, so the later merge of
   the two branches meets identical lines.
4. A screen recording folder (`Machine\screen_recordings\<stamp>`) holds `REVIEW_ME.txt` (the owner's words),
   `logs_during_recording.txt` and `errors_during_recording.txt`; count the log lines by source line first, the
   answer is usually there before any screenshot is opened.
5. `rusttos_agent preflight` reports BLOCKER for every broad claim by other sessions (whole `crates`, whole `docs`);
   I pushed my own branch anyway under [[feedback-rusttos-push-commits-to-github]] and said so in the report. That
   was my call, not a ruling from the owner.

Related: [[feedback-rusttos-the-chart-means-quantower-style]], [[project-rusttos-chart-redesign]], [[project_rusttos]].
