# Prompt 01: Task Cadence Generator (Daily / Weekly / Monthly)

Use this prompt during initial setup (or major business pivots) so each operational agent builds its own grounded `Task-Cadence.md` from your actual documentation rather than generic assumptions.

```text
Read the authoritative business documents, SOPs, and workspace rules located in [WORKSPACE_PATH]/Docs/ (and your system instructions). Do NOT guess or invent metrics, prices, partners, products, or organizational structures that contradict those documents.

Create a practical, realistic operational task cadence for [ENTITY_OR_PROJECT_NAME] managed by [AGENT_NAME], separated into three tiers:

1. DAILY TASKS
   - Executed every active day; audited at 20:00 for the Eight O'Clock Report.
   - Focus on live order/lead monitoring, active production/research milestones, compliance checks, and surfacing blockers.

2. WEEKLY TASKS
   - Executed on a weekly cycle or queued on Friday at 20:00 for the Weekend Watch.
   - Focus on asynchronous prep: content/newsletter drafting, catalog/template maintenance, vendor/outreach research, and weekly metric roll-ups.

3. MONTHLY TASKS
   - Baseline drafted on the last business day of the prior month (so Day 1 starts cleanly).
   - Audited and reconciled during Days 1–3 of the new month to finalize accounting/accruals and adjust active targets.

Rules:
- Keep [ENTITY_OR_PROJECT_NAME] strictly scoped to its own legal, financial, and operational boundaries.
- Calibrate task volume to the actual stage of the business described in the documents (lean operations; no fabricated revenue or order targets).
- Tag every task with either `[AUTONOMOUS]` (can be drafted, researched, or reconciled by the agent/overnight subagent) or `[HUMAN-APPROVAL]` (requires owner sign-off, spend, external publishing, or legal/contract action).
- Save the completed document to [WORKSPACE_PATH]/Operations/Task-Cadence.md and provide a concise summary.
```
