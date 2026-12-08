---
name: feedback-thinkscript-gotchas
description: "thinkScript compiler gotchas: def and rec hold only numbers, a fold accumulator read inside GetValue() crashes the compiler, and watchlist TooComplexException tracks recursion chain depth"
metadata:
  node_type: memory
  type: feedback
---

Merged 2026-12-07 from 3 memories: feedback_thinkscript_def_no_strings, feedback_thinkscript_fold_getvalue_crash, feedback_thinkscript_watchlist_complexity.

## feedback_thinkscript_def_no_strings

Summary: thinkScript gotcha — def/rec hold only numbers (doubles), never strings
Origin session: 77d1ff79-a72b-462c-977f-55d5bdb9f957

In thinkScript (thinkorswim/Schwab studies), a `def` or `rec` variable can ONLY hold a number (double). Assigning a string — e.g. `def tag = if x then "A" else "B";` — fails to compile with errors like `Expected double` and `Incompatible parameter: "A"`.

Build any text inline at the point it's consumed (inside `AddLabel(...)` or `AddChartBubble(...)` text arguments), where string/if-else expressions are allowed. Do not factor a string into a named variable.

**Why:** Hit this in the ThinkScript_Studies repo — a `def modelTag = if ... then "TrueSigma" ...` broke both ST_QuantPivots v11 studies at compile time.
**How to apply:** When writing/reviewing thinkScript in [[project_thinkscript_version_tracking]], never store strings in def/rec. Inline the conditional text directly in the label/bubble call. Also recall labels (AddLabel) don't render on the thinkorswim mobile app — use AddChartBubble for mobile-visible text.

## feedback_thinkscript_fold_getvalue_crash

Summary: fold accumulator in GetValue() crashes the compiler; run thinkscript_capabilities.py first
Origin session: 83278193-d6eb-4085-ace1-167c2497bcd2
Modified: 2026-10-18T03:51:35.659Z

**Summary moved from the memory index (2026-11-08):** thinkScript gotcha: reading a fold accumulator inside GetValue() crashes the thinkorswim compiler; run thinkscript_capabilities.py before handing over any study

Reading a `fold` accumulator inside `GetValue(...)` (for example `fold i = 0 to n with s = start do GetValue(x, BarNumber() - s, 100000)`) crashes thinkorswim's compiler: `UnexpectedASMException`, `NullPointerException: field` at `FoldingSubGenerator.putFoldingAccumulatorRead`. Hit on 2026-10-17 in the Quant Pivots H4/L4 watchlist column. It passed every static rule we had at the time.

**Why:** thinkorswim has no offline compiler, so "looks valid" is not "compiles". The user pasted the column and got a raw Java stack trace.

**How to apply:** In the indicators repo, run `python thinkscript_capabilities.py <file.txt>` (knowledge base + decision tree) on any thinkScript before handing it over, and use the `thinkscript-compat-checker` agent in `.claude/agents/`. Prefer `rec` shift-register slots over `fold` for per-period windows. Only use `GetValue(series, index)` with the fold INDEX. When thinkorswim rejects something new, add a KNOWLEDGE_BASE entry, a detector, and a test. Related: [[feedback-thinkscript-gotchas]], [[project_thinkscript_version_tracking]].

## feedback_thinkscript_watchlist_complexity

Summary: TooComplexException tracks chain depth; log a pass only when the user confirms
Origin session: 83278193-d6eb-4085-ace1-167c2497bcd2
Modified: 2026-10-18T04:35:59.049Z

**Summary moved from the memory index (2026-11-08):** thinkScript watchlist TooComplexException tracks recursion chain depth (shift-register slots = depth 23 failed; working EMA columns = depth 2); only log a pass when the user confirms that exact file runs

thinkorswim watchlist custom quote columns raise `com.devexperts.tos.thinkscript.runtime.TooComplexException` ("may not be reliable with real-time data"). On 2026-10-17 EVERY Quant Pivots ladder column with a 20- or 50-slot shift register (`slot_k = slot_(k-1)[1]`, recursion chain depth 23 or 53) failed, whatever its size score (349 to 592). The user's working EMA columns have depth 2. The fix that keeps depth at 2: a one-rec Wilder ruler, and reading the completed period as `pHigh[1]` / `pLow[1]` / `pOpen[1]` on the boundary bar instead of chains of previous-period recs. Charts tolerate deep chains.

**Why:** I logged the 2156_39 column as "working" because the user saw magenta cells. It was never confirmed, and two rounds of fixes chased a wrong theory (size, then a history counter) before the re-paste showed 2156_39 failing too. The user asked for these results to be documented in decision trees, with the watchlist tree separate from the chart tree.

**How to apply:** Only record a watchlist pass when the user says that exact file runs. Run `recursion_chain_depth()` / `python thinkscript_capabilities.py <file>` in the indicators repo, and keep new columns at depth 2 or 3. Log every paste result in `WATCHLIST_COMPLEXITY_OBSERVATIONS`, then run the tests and `--write-docs`. When something breaks, roll back to a CONFIRMED good file and change one thing at a time. Never `open(path, "w").write(f(open(path).read()))`, because it truncates the file first. Related: [[feedback-thinkscript-gotchas]], [[project_thinkscript_version_tracking]].
