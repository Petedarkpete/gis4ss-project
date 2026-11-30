---
title: "Working Log"
---

::: {.callout-note}

## Provenance

Internal working document. Human author: the project owner (sets direction, makes decisions, bears responsibility for content). AI assistant: review, literature search, editing, drafting, code checking. This file is never rendered into or shipped with the book.

:::

This file logs substantive decisions (what changed, why, and what was deliberately left unchanged) and worked misjudgments worth remembering. Entries are organized newest first, dated absolutely (YYYY-MM-DD). Open items and questions live in `todo.md`, not here.

## 2026-11-22: PR10-feedback fixes applied ahead of PR11

- **Fixed a real off-by-operator bug in the FDR correction**, in both `03-model.qmd` and `04-results.qmd`: `significant = p_sim < fdr_thresh` should have been `<=`, since Benjamini-Hochberg (1995) rejects every hypothesis *at or below* its threshold, not strictly below it. This changed the reported local-cluster count from 2 of 82 to 4 of 82 tracts. The wrong number had already been typed by hand into `03-model.qmd`'s prose (`"only 2 of 82 tracts remain..."`) instead of being computed inline — replaced with an inline expression so it can't silently drift from the code again. This is exactly the kind of error the course's "every number from code" rule exists to catch, and it slipped through because the prose number was typed once and never re-derived after the underlying code was adjusted.
- **Fixed the LISA cluster map's missing-tract bug**: tract 000404 (rent estimate present, income estimate missing) fell through both the valid-data layer (`dropna` on both columns) and the old "no rent estimate" hatched layer (checked `median_rent.isna()` only), so it rendered as an unexplained white gap. Changed the hatched layer's filter to `median_rent.isna() | median_income.isna()` (3 tracts, confirmed against the data) and corrected the caption, which had fallen out of sync with an earlier change to what grey meant on the map (reused for "not significant" once the hatch pattern was introduced for missing estimates, but the caption still said "Grey = no rent estimate").
- **Deliberately left unchanged for now (recorded in `todo.md`):** the rest of PR10's "worth fixing" (not counted) list — reporting LM-test p-values from code in the results chapter, rerunning LM diagnostics under k=4 weights, reporting every promised check's estimate in one table, moving map legends outside the plotted frame, rerunning the local test with more permutations, reporting the effect size in real dollar terms, and switching the local test to residuals per the original analysis plan. None of these are required for PR11 (new chapters, not a re-grade of PR10's numbers), and the two new chapters depend only on the corrected cluster count, not on these deeper analytical additions — queued for the final report rather than done under today's deadline.

## 2026-11-01: PR8 modeling decisions

- **Queen contiguity chosen as the primary spatial weights**, k-nearest-neighbors (k=4) as the comparison scheme, per Lecture 21's requirement to report both. Queen suits irregularly-shaped census tracts better than a fixed-distance or fixed-k scheme; KNN is the sensitivity check, not a candidate for the main analysis.
- **Spatial error model chosen over spatial lag**, despite the LM diagnostics being genuinely ambiguous (both plain LM tests significant, neither robust version significant). Decided on the lower robust p-value as the tiebreaker (LM-error p=0.16 vs LM-lag p=0.77) rather than defaulting to lag or picking arbitrarily. This is a judgment call, not a clean result — recorded here so it isn't mistaken for a confident choice later.
- **FDR correction implemented manually** (Benjamini-Hochberg) rather than via `esda.moran.FDR`, which doesn't exist in the installed esda version (2.10.0). Deliberate choice to not chase the right import path across versions when the underlying procedure is a few lines of arithmetic.
- **Deliberately left unchanged for now:** all of PR7's "worth fixing" (not counted) feedback items — the stale sentences in `02-data.qmd`, the documentation table's missing Script column and notes, `01-proposal.qmd`'s outdated Data section numbers, answering Bornwell's presentation question, the `_quarto.yml` appendices fix, and the stray zip cleanup. None of these block PR8's own scoring; they're queued for a dedicated cleanup session rather than done piecemeal under today's deadline pressure.

## 2026-10-08: added a VS Code multi-root workspace

Created a `.code-workspace` file with three folders open together: this project (`book`), the shared class project folder (`OneDrive_3_10-6-2026`), and the course textbook source (`gis4ss-lecture_source`) — the latter two for reference only, not part of this project's own submission.

## 2026-09-01: project created from template

(First log entry — replace the date with the day you actually started.)
