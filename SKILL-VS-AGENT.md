# Skill or agent? — the three weekly tasks

*Task 5 (Skills vs. Agents). The three repeated tasks from the README, sorted.*

| Task | Skill / Agent | Why |
|---|---|---|
| Clean & summarise the dataset | **Skill** | A fixed, repeatable procedure with a clear input → output; no orchestration. |
| Build the weekly bar chart | **Skill** | One deterministic step: cleaned numbers → chart. |
| Produce the full report pack (clean → chart → write-up → email, deciding as it goes) | **Agent** | Multi-step; it orchestrates the two skills and makes judgment calls (is the data sane? send or hold?). |

## What I built
The **`weekly-report-pack` agent** → `agents/weekly-report-pack/AGENT.md`.

It chains the `clean-and-summarise` skill (Task 4) and a chart skill, then decides
whether the numbers are sane before writing up and emailing the team — exactly the
"decides as it goes" quality that makes it an agent rather than a skill.
