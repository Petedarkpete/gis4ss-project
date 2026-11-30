# TODO — book project (created 2026-09-01; rename for your project)

Working list for this project: substantive decisions, open questions, and pending follow-ups with their due dates. Progress is recorded here in the same round as the work — what was done, dated. Strike through finished or withdrawn items with a date rather than deleting them. Questions for the project owner are flagged inline in bold.

## In progress

## Open decisions

## Later / ideas

- **From PR10 feedback (2026-11-16), not counted against the grade, deferred past PR11 (2026-11-22):**
  - Report the Lagrange multiplier test p-values from code in the results chapter (`04-results.qmd`) — currently they're only typed in `03-model.qmd`'s prose, not shown from an inline expression.
  - Rerun the LM diagnostics under k=4 (KNN) weights, not just Queen contiguity, before claiming the model choice is robust to the weights scheme.
  - Report the main estimate under every promised check in one table (`@tbl-checks`) — the proposal's two checks are there, but the plan's two (k=4 Moran's I, seed-stability correlation) are computed in `03-model.qmd` but never reported in the results chapter table.
  - Move both maps' legends outside the plotted area so they stop covering the northeastern tracts — `loc="upper left", bbox_to_anchor=(1, 1)` for both `@fig-rent-map` and `@fig-lisa-map`.
  - Rerun the local Moran's I / FDR correction with more permutations (Lecture 21 uses 99,999, two-sided) and report the count both before and after correction, not just the final corrected count.
  - Give the main finding's effect size in real dollar terms across the middle 50% of tract incomes (the professor's own check: about $230/month across the interquartile range), not just the per-dollar coefficient.
  - Export the actual AI conversation transcript with `/export` for the PR10 session rather than a hand-written summary (`transcripts/2026-11-15-pr10-finalized-results.qmd`); same for future sessions going forward.
  - AI-use note: name explicitly which of Lecture 27's six silent-error checks were done and what was found, not just a general description.
  - **Going further (recommended, not required):** compute affordability directly via ACS B25071 (renters' own gross rent as % of household income) instead of regressing rent on income separately; rerun the local Moran's I test on the regression residuals (as the original analysis plan committed to) rather than on raw rent, reading it with Anselin's (1995) caution that county-wide clustering can manufacture apparent "local" hot spots.
  - Still open from PR7/PR8/PR9 (carried forward, see `log.md`): `01-proposal.qmd` line ~33's factually incorrect renter-income claim, `data/documentation.csv`'s missing Script column, Bornwell's Presentation 2 question answered in writing, stray OneDrive zip duplicates.

## Done
