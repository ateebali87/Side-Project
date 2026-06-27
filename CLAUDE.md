# CLAUDE.md — Weekly Sales Summary

## About this project
We turn each week's raw sales export into one clean summary report — the same shape, every week.

## How memory works in this project
- Read **`memory-index.md`** first — it's the one-page map of what we know.
- Open a topic file under `memory/` (decisions · lessons · data) only when the task needs that detail.

## Conventions / rules
- Raw data arrives every **Tuesday** morning in `data/` (filename `week-NN-raw.csv`).
- Always write the summary using the **report_v2** template (adds a "week-over-week change" line at the top). v1 is retired after the March mix-up.
- Currency is USD; round to whole numbers.
- Drop empty rows before computing any totals; recompute every `total` yourself as `units × unit_price` — don't trust the export's `total` column.
- Database / pipeline access is **self-serve** (Sarah, who used to own it, left in March).
- Keep the summary to one page.
- The report goes out **Monday** so it's ready for the Monday leadership call. *(So Monday's report covers the export that arrived the previous Tuesday — confirm this cadence with the team.)*

## House format for the summary (report_v2)
1. Week-over-week change (vs. last week's total)
2. Headline number (total sales)
3. Top 3 products
4. Anything unusual (outliers)
5. One-line takeaway
