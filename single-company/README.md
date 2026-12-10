# Single-Company Edition

Use this layout when running **one business, brand, creator operation, or software project**.

## Folder Layout

```text
single-company/workspace/
├── Docs/                        # Place your Business Plan, SOPs, Pricing, and Brand Guide here
├── Drafts/                      # Overnight subagents save emails, posts, and articles here
├── Operations/
│   └── Task-Cadence.md          # Generated via Prompt 01 (Daily / Weekly / Monthly lists)
├── Daily-Reports/
│   └── YYYY-MM-DD.md            # Generated at 20:00 via Prompt 02
├── Overnight-Logs/
│   └── YYYY-MM-DD.md            # Generated 20:15–05:45 via Prompt 03
└── Muster-Reports/
    └── YYYY-MM-DD.md            # Generated at 06:30 via Prompt 04
```

## Role Setup

- **Operations Agent (e.g., `ops_lead`):** Runs at `20:00` to audit `Task-Cadence.md` and write `Daily-Reports/YYYY-MM-DD.md`.
- **Overnight Watch Subagent (`overnight_worker`):** Runs `20:15–05:45` to complete queued drafts, research, and reconciliations.
- **Morning Brief Compiler (`ea_brief` or same `ops_lead` profile):** Runs at `06:30` to generate `Muster-Reports/YYYY-MM-DD.md` so you start the day with clear unblock actions.
