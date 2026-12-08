---
name: project_ssdi_guide
description: "SSDI repo: guide, 54-row DDS CSV, lookup script"
metadata:
  node_type: memory
  type: project
  originSessionId: 5e772145-f916-4997-8413-2c7846c92379
  modified: 2026-11-08T02:49:02.378Z
---

**Summary moved from the memory index (2026-11-08):** SSDI repo (F:\GitHub Repos\SSDI, private JoshuaZayne/SSDI): disabled-veteran SSDI guide, 54-row state DDS CSV, state lookup script; created 2026-11-07

The user (a disabled veteran) asked on 2026-11-07 for a repo on applying for SSDI. Built at `F:\GitHub Repos\SSDI`, pushed as private `JoshuaZayne/SSDI` (first commit 79c02f6).

Contents: README, docs/01 to 11 (09 disqualifiers, 10 intellectual disability + VA helpless child, 11 SSI vs SSDI) (eligibility, steps, checklist, by-state, lawyer, appeals, after approval, sources), `data/state_dds_directory.csv` (54 rows, blank website = not confirmed), `scripts/ssdi_state_lookup.py <STATE> [--write-checklist]`, `scripts/ssi_vs_ssdi_screener.py` (own record SSDI vs parent record SSDI vs SSI; dollar figures in `data/benefit_program_thresholds.json`; 18 unittest cases in tests/, run `python -m unittest discover -s tests`), and `reference/` holding two SSA PDFs the user downloaded to `C:\Users\ohjos\Documents` (SSDI.pdf = pub 05-10519, EN-05-10075.pdf).

**Why:** Dollar figures change every January (SGA, credit amount, TWP, COLA). The figures in the repo are 2026 and 2027, and the fee cap is $9,200.

**How to apply:** Each January, add the new year's block to data/benefit_program_thresholds.json. When updating, refresh the README key-numbers table and docs/08_sources.md together. SSA blocks curl (403), so verify SSA pages through search results or Internet Archive snapshots. The user lives in CO or TX (see [[project-thicket-hill-highland-dispute]]), so the docs carry notes for those two states.
