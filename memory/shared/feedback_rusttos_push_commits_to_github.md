---
name: feedback-rusttos-push-commits-to-github
description: "RustTOS: owner said 2026-11-29 that commits should be pushed to GitHub so everything is up to speed; do not leave main or finished branches local only"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 030adbe3-54de-4de0-b8e4-959637b22e49
  modified: 2026-11-29T11:54:04.599Z
---

On 2026-11-29 about 04:48 MST, after I had left main merged and tagged but unpushed for a day and a half and asked
twice whether to push, the owner said: "also commits should push to github to get everything up to speed" (same
message: he has no problem with the lab phases going to main "especially if they dont break anything").

**Why:** an unpushed main kept other sessions and the laptop behind, and the question kept coming back to him.

**How to apply (my reading, not his exact words):**
1. In RustTOS, once work is committed and its checks have passed, push it (branch, or main plus its round tag with
   `git push --atomic origin main <tag>`) without asking again, and say in the report that it was pushed.
2. This does not relax the gates: main still moves only after clippy, check-all and the whole test suite pass on
   the exact commit; the commit hook is never skipped; another session's branch is not pushed or moved for it.
3. Scope is RustTOS. For other repos, still push only when asked.

Related: [[feedback_commit_details]], [[feedback-never-skip-commit-hook]], [[project_rusttos]].
