---
name: feedback_no_section_sign
description: "Never use the section sign (U+00A7) anywhere: output, files, filenames, comments, commits; write the word \"section\""
metadata:
  node_type: memory
  type: feedback
  originSessionId: d922e761-6958-4bbd-b601-44af9f52b242
  modified: 2026-12-08T01:02:38.024Z
---

NEVER use the section sign character (U+00A7) in any document, file, filename, code comment, commit message or chat
output. When cross-referencing a numbered section, write "section N" ("section 9.11", "see section 4") or a markdown
link like `[section 9.11](#anchor)`.

**Why:** The user explicitly dislikes the symbol and banned it on 2026-05-23 ("NEVER EVER USE THIS ... IN ANY
DOCUMENT") after seeing it in a generated report.

**How to apply:** Never emit it. If it already exists in a file being edited, replace it with the word (the symbol
followed by 8 becomes "section 8"). A purge agent exists at `~/.claude/agents/section-symbol-purger.md` to find and
remove it everywhere. Already scrubbed from `Yearly_and_monthly_spend_per_CC/ARCHITECTURE.md`.

Merged 2026-12-07 with the duplicate memory `feedback-no-section-symbol` (the same rule saved twice; its file is set
aside as `feedback_no_section_symbol_merged_into_no_section_sign_2026-12-07_180229.md.bak`).
Related: [[feedback_no_dashes]] (same spirit: banned punctuation).
