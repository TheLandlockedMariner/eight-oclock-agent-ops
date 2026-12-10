# Multi-Company (Holding) Edition

Use this layout when managing **multiple independent LLCs, brands, client accounts, or ventures** under one umbrella—where each entity has its own P&L, compliance rules, and coordinator agent, rolled up by a central **Executive Assistant (EA)** agent.

## Folder Layout

```text
multi-company/workspace/
├── executive-assistant/
│   ├── Muster-Reports/
│   │   └── YYYY-MM-DD.md            # Cross-portfolio 06:30 Muster Brief
│   └── Escalations/
│       └── IT-Infra-Tickets.md      # Technical/server/webhook issues routed to IT agent
└── entities/
    ├── entity-alpha/                # e.g., Publishing / Consulting LLC
    │   ├── Docs/                    # Entity-specific Business Plan & Operating Agreement
    │   ├── Drafts/                  # Entity-isolated overnight deliverables
    │   ├── Operations/
    │   │   └── Task-Cadence.md
    │   ├── Daily-Reports/
    │   │   └── YYYY-MM-DD.md
    │   └── Overnight-Logs/
    │       └── YYYY-MM-DD.md
    └── entity-beta/                 # e.g., E-Commerce / Retail LLC
        ├── Docs/
        ├── Drafts/
        ├── Operations/
        │   └── Task-Cadence.md
        ├── Daily-Reports/
        │   └── YYYY-MM-DD.md
        └── Overnight-Logs/
            └── YYYY-MM-DD.md
```

## Multi-Entity Governance Rules

1. **Strict Entity Isolation:** Each Coordinator reads and writes **only** inside its own `entities/<entity-name>/` directory. Cross-pollination of customer lists, ledgers, or contracts is prohibited.
2. **Parallel `20:00` Reporting:** All Entity Coordinators file their Eight O'Clock Reports simultaneously at `20:00`.
3. **Scoped Overnight Subagents:** Overnight workers process each entity's Section 3 queue inside that entity's folder. Technical/infrastructure failures (broken webhooks, cron errors, server/NAS faults) are routed to a dedicated **IT/Infrastructure Agent** via `executive-assistant/Escalations/IT-Infra-Tickets.md`.
4. **Single `06:30` Muster Brief:** The EA reads every entity's report and overnight log, flags any missing report, and groups all owner decisions into one prioritized **Human Unblock Queue**.
