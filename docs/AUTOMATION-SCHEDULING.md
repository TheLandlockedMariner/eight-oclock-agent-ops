# Automation & Scheduling Guide

You can trigger the **20:00 Eight O'Clock Report**, **20:15 Overnight Watch**, and **06:30 Muster Report** using whichever scheduler fits your stack.

## Option A: Linux / macOS `crontab` (CLI Agents: Hermes, Claude Code, Custom Python)

```cron
# 1. 20:00 (8:00 PM) - Generate Eight O'Clock Reports
0 20 * * * /usr/local/bin/run-agent --profile entity_alpha --prompt-file /opt/data/AgentOps/prompts/02-eight-oclock-reporter.md >> /var/log/agentops-2000.log 2>&1

# 2. 20:15 (8:15 PM) - Run Overnight Watch Subagents
15 20 * * * /usr/local/bin/run-agent --profile overnight_worker --prompt-file /opt/data/AgentOps/prompts/03-overnight-watch-worker.md >> /var/log/agentops-overnight.log 2>&1

# 3. 06:30 (6:30 AM) - Compile Morning Muster Report
30 6 * * * /usr/local/bin/run-agent --profile executive_assistant --prompt-file /opt/data/AgentOps/prompts/04-muster-report-compiler.md >> /var/log/agentops-muster.log 2>&1
```

## Option B: n8n Workflow Pattern (Self-Hosted / Docker)

1. **Schedule Trigger (`20:00`):** Triggers parallel branches—one per entity/project—passing the entity's `Task-Cadence.md` and `Docs/` context to your LLM/Agent node and writing output to `Daily-Reports/YYYY-MM-DD.md`.
2. **Wait / Trigger (`20:15`):** Reads Section 3 (`Overnight Watch Orders`) from each `YYYY-MM-DD.md` report, spawns subagent loops for each `[ISSUE-XX]` item, writes deliverables to each entity's `Operations/` or `Drafts/` folder, and logs results to `Overnight-Logs/YYYY-MM-DD.md`.
3. **Schedule Trigger (`06:30`):** EA Agent node reads all `Daily-Reports/YYYY-MM-DD.md` and `Overnight-Logs/YYYY-MM-DD.md` files, generates `Muster-Reports/YYYY-MM-DD.md`, and pushes a summary via Email, Slack, Discord, Telegram, or Obsidian.

## Option C: Token & Concurrency Safeguards

- **One Task Per Subagent Session:** Run each overnight `[ISSUE-XX]` item in an isolated session with a strict max-turn/token cap so a single research rabbit hole cannot exhaust overnight compute.
- **Idempotent File Naming:** Always use ISO dates (`YYYY-MM-DD.md`) so re-running a failed job overwrites cleanly rather than creating duplicate reports.
