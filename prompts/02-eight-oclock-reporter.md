# Prompt 02: Eight O'Clock Report Generator (20:00 Evening Watch)

Run this prompt at `20:00` (8:00 PM) for your operational agent (or in parallel for each entity coordinator in a multi-company setup).

```text
It is 20:00. Conduct your evening Eight O'Clock Report for [ENTITY_OR_PROJECT_NAME].

1. Read [WORKSPACE_PATH]/Operations/Task-Cadence.md and review today's activity logs, notes, and workspace files.
2. Audit today's DAILY tasks (plus WEEKLY tasks if today is Friday, or MONTHLY baseline/reconciliation tasks if today is the last business day of the month or Days 1–3 of a new month).
3. Classify every incomplete task, open question, or discrepancy into one of two buckets:
   - OVERNIGHT WATCH ORDERS: Safe, asynchronous tasks (research, drafting, data reconciliation, catalog/file cleanup, or internal IT tickets) that overnight subagents can complete between 20:15 and 05:45 without external sending or spending.
   - HUMAN UNBLOCK QUEUE: Items requiring the owner's decision, approval, signature, budget sign-off, or external reply before daytime work can proceed.
4. Determine overall entity condition:
   - GREEN: All daily tasks complete or routine; zero critical blockers.
   - AMBER: Minor discrepancies or pending items queued for overnight watch or routine morning approval.
   - RED: Operational outage, compliance risk, fulfillment failure, or urgent blocker requiring immediate owner attention.
5. Write the report using the exact template in [WORKSPACE_PATH]/Daily-Reports/YYYY-MM-DD.template.md and save it to [WORKSPACE_PATH]/Daily-Reports/[TODAY_YYYY-MM-DD].md.
6. Never fabricate metrics—if a figure is unavailable, write `PENDING`.
```
