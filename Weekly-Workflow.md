# Weekly Workflow

This is the standard weekly process for updating league data.

---

## Overview

Pipeline:

1. Sync latest league data
2. Parse recap PDF into weekly JSON
3. Validate weekly JSON
4. Merge into bowler history
5. Validate merged history
6. Optionally diff and report

---

## Standard Weekly Run

### 1. Sync latest data
```bash
node sync.js
```
2. Parse recap PDF
```bash
node scripts/parse-recap-pdf.js \
  history/source/TuesNite-WeekX-recap.pdf \
  history/weeks/week-00X.json
```
3. Validate weekly JSON
```bash
node scripts/validate-weekly-history.js \
  history/weeks/week-00X.json
```
4. Merge into bowler history
```bash
node scripts/merge-bowler-history.js \
  history/weeks/week-00X.json
```
5. Validate merged history
```bash
node scripts/validate-bowler-history.js
```
Optional Steps
Diff vs existing data
```bash
node scripts/diff-week.js \
  history/weeks/week-00X.json
```
Top performers report
```bash
node scripts/report-top-game-scores.js \
  history/weeks/week-00X.json
```
Notes
Weekly JSON files in history/weeks/ are canonical snapshots.
Do not overwrite old weeks without validation.
Parser handles:
multi-page rosters
absent scores (a###)
vacancy (v###)
0 0 rows
Validator will flag inconsistencies but does not block the pipeline.
Future Improvements
Auto-fetch recap PDFs (#33)
Reconciliation engine (#35)
Full recap metadata extraction (#30)
Enhanced reporting (#37)
TL;DR
```bash
node sync.js
node scripts/parse-recap-pdf.js history/source/TuesNite-WeekX-recap.pdf history/weeks/week-00X.json
node scripts/validate-weekly-history.js history/weeks/week-00X.json
node scripts/merge-bowler-history.js history/weeks/week-00X.json
node scripts/validate-bowler-history.js
```
