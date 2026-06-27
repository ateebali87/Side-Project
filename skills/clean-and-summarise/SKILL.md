---
name: clean-and-summarise
description: Clean a weekly raw sales export and write the one-page summary in the house report_v2 format. Use when a new data/week-NN-raw.csv has landed and you need this week's summary.
---

# Clean & summarise the weekly dataset

## When to use
When a new raw export lands in `data/week-NN-raw.csv` and you need this week's
one-page summary in the house format. **Not** for building the chart (separate
skill) or for emailing the full pack (that's the `weekly-report-pack` agent).

## Steps
1. Load `data/week-NN-raw.csv`.
2. Drop fully empty rows.
3. Flag any row missing `units` or `unit_price` — you can't compute its total, so exclude it and note it under "unusual."
4. Recompute `total = units × unit_price` for every remaining row (don't trust the export's `total` column).
5. Compute the headline total (sum of recomputed totals), in USD, rounded to whole numbers.
6. Find the top 3 products by total.
7. Spot outliers — unusually large or negative lines (likely returns or bulk orders); eyeball the top 3 before trusting them (the April lesson).
8. Compute the week-over-week change vs. last week's total if available (the report_v2 line).
9. Write the summary in report_v2 order: WoW change · headline · top 3 · unusual · one-line takeaway. Keep it to one page.

## Example (week 42)
`data/week-42-raw.csv` had 8 data rows; dropped 1 fully empty row and excluded
Stapler (missing `units`). Blank `total`s for Pen / Whiteboard were recomputed.

> **Week-over-week:** n/a (no prior week on file)
> **Total sales:** $1,227
> **Top 3:** Notebook ($300), Desk Lamp ($270), Sticky Notes ($250)
> **Unusual:** Stapler row had no `units` — excluded, needs a source fix; `total` was blank for Pen and Whiteboard and was recomputed (units × unit_price).
> **Takeaway:** Solid week at $1,227, led by office basics — fix the missing Stapler units before the next export.
