---
name: feedback_ascii_only_no_section_sign
description: "ASCII symbols only, never the section sign (U+00A7) or any non-ASCII symbol/punctuation, in output, files, code, comments, filenames, or commit messages; write the word section instead"
metadata:
  node_type: memory
  type: feedback
---

NEVER use the section sign (U+00A7) or any other non-ASCII symbol or
punctuation character in chat output, documents, files, code, code comments,
filenames, or commit messages. ASCII characters and symbols only.

Write the word "section" instead of the symbol: "section 305",
"section 9.11", "section 55.03", "see section 4". For dashes use the plain
hyphen-minus. Use straight quotes only. Do not use smart quotes, en dashes,
em dashes, multiplication signs, arrows, check marks, or any other
non-ASCII punctuation/symbols.

Why: The user banned the section sign on 2026-05-23 ("NEVER EVER USE THIS
... IN ANY DOCUMENT") and re-stated the rule on 2026-12-13 as a general
ASCII-only rule after it appeared again in chat output that day.

How to apply: Before sending or writing anything, scan for non-ASCII
characters and replace them: section sign -> the word "section", curly
quotes -> straight quotes, en/em dash -> hyphen-minus. If a file being
edited already contains the section sign, replace it with the word
"section" (symbol followed by 8 becomes "section 8").

Supersedes and generalizes: [[feedback_no_section_sign]] and
[[feedback_no_section_symbol]] (same rule, narrower scope).
Related: [[feedback_no_dashes]] (same spirit: banned punctuation).
