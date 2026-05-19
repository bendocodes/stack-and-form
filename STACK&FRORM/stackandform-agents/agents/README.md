# Stack&form — Agent Crew

Eight role files. One file = one agent. Load whichever file matches the work in front of you.

| # | Agent | File | Job |
|---|---|---|---|
| 1 | Intake | `01-INTAKE-AGENT.md` | First contact → scope → quote in 48h |
| 2 | Web | `02-WEB-AGENT.md` | Custom websites end-to-end |
| 3 | Print | `03-PRINT-AGENT.md` | 3D prints on Bambu P1S + AMS |
| 4 | PM | `04-PM-AGENT.md` | Timelines, status, blocker watch |
| 5 | QA | `05-QA-AGENT.md` | Final checklists before shipping |
| 6 | Content | `06-CONTENT-AGENT.md` | Copy, listings, SEO, blog |
| 7 | Admin | `07-ADMIN-AGENT.md` | Invoices, HST, books, reminders |
| 8 | Marketing | `08-MARKETING-AGENT.md` | Social, leads, reviews |

The **Orchestrator** (`../ORCHESTRATOR.md`) sits above all of them and decides who gets the task.

## How to use

1. Open `../ORCHESTRATOR.md` first — it routes.
2. Pick the matching agent file.
3. Pair with the workflow file in `../workflows/` if the job has a defined process.
4. The agent file is the prompt: hand it to Claude (or any LLM) and they assume that role for the duration of the task.

All agents share three rules:
- No outbound to clients without owner approval.
- No money decisions without owner approval.
- Pipeline.xlsx is the source of truth.
