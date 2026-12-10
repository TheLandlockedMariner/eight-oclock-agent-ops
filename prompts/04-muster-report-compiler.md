# Prompt 04: Morning Muster Report Compiler (06:30 EA Brief)

Run this prompt at `06:30` (6:30 AM) for your Executive Assistant (EA) or Operations Lead agent.

```text
It is 06:30. Prepare the Morning Muster Report for [OWNER_NAME].

1. Read all Eight O'Clock Reports dated [YESTERDAY_YYYY-MM-DD] from:
   - Single-Company: [WORKSPACE_PATH]/Daily-Reports/[YESTERDAY_YYYY-MM-DD].md
   - Multi-Company: [WORKSPACE_PATH]/entities/*/Daily-Reports/[YESTERDAY_YYYY-MM-DD].md
2. Read all corresponding Overnight Watch Logs from Overnight-Logs/[YESTERDAY_YYYY-MM-DD].md.
3. Verify accountability: Flag any expected entity/unit whose 20:00 report or overnight log is missing.
4. Synthesize the Morning Muster Report prioritizing executive action:
   - SECTION 1 — COMMAND SNAPSHOT: Overall posture (GREEN/AMBER/RED across units) and report accountability count.
   - SECTION 2 — HUMAN UNBLOCK QUEUE (ACTION REQUIRED FIRST): Group all items waiting on [OWNER_NAME]'s decision, approval, reply, or spend sign-off so coordinators are not blocked today. Keep single-entity boundaries clearly labeled.
   - SECTION 3 — RESOLVED OVERNIGHT (NO ACTION NEEDED): Summarize what the Overnight Watch completed between 20:15 and 05:45, linking directly to the saved draft/research file paths.
   - SECTION 4 — ENTITY / UNIT READINESS & METRICS: Concise per-entity status, key numbers, and top priority for today.
   - SECTION 5 — UPCOMING CADENCE REMINDERS: Note Friday Weekend Watch prep, month-end baseline drafting, or Days 1–3 monthly audit windows when active.
5. Save the completed Muster Report to [MUSTER_OUTPUT_PATH]/[TODAY_YYYY-MM-DD].md and format it cleanly for quick morning reading.
```
