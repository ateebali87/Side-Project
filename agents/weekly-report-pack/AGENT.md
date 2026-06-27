---
name: weekly-report-pack
description: Produce the full weekly report pack end to end — clean & summarise, build the chart, write it up, and email the team — deciding what to do at each step.
---

# Weekly report-pack agent

## When to use
Once a week, when a new `data/week-NN-raw.csv` has landed and you want the whole
pack produced and sent — not just one piece. This is an **agent** (not a skill)
because it orchestrates several steps and makes judgment calls along the way:
what to flag, whether the numbers look sane, whether anything needs a human.

## What it does
1. **Clean & summarise** — run the `clean-and-summarise` skill on this week's file.
2. **Sanity check (judgment)** — does the headline look plausible vs. recent weeks?
   If a number looks off (e.g. a suspected return, like the April outlier),
   pause and flag for a human instead of sending.
3. **Build the chart** — bar chart from *this week's* cleaned numbers (never reuse last week's — the wrong-chart lesson).
4. **Write it up** — assemble the one-page report_v2 + chart.
5. **Email the team** — draft the email and send it Monday so it's ready for the
   leadership call. Hold and ask first if anything was flagged in step 2.

## Decisions it owns
- Whether the data is clean enough to proceed, or needs a human.
- Whether an outlier is real or an error worth flagging.
- Whether to send now or hold for confirmation.

## Skills it orchestrates
- `clean-and-summarise` (Task 4)
- `build-weekly-chart` (the chart skill — the other "skill" from the sort)
