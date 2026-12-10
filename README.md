# Eight O'Clock Agent Ops

> **A framework-agnostic, naval-inspired Day-to-Night operational handoff, autonomous overnight execution, and morning Muster Report workflow for AI Agents.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Agnostic](https://img.shields.io/badge/Agents-Hermes%20%7C%20CrewAI%20%7C%20AutoGen%20%7C%20Claude%20Code%20%7C%20n8n-brightgreen)](#framework-compatibility)

## Overview

Most multi-agent setups treat AI agents like passive chatbots waiting for human prompts, or force distinct projects into artificial functional silos. **Eight O'Clock Agent Ops** adapts the U.S. Navy's **Eight O'Clock Reports** (`2000` evening watch handoff) and morning **Muster Report** (`0630` executive brief) into a clean, file-based operating rhythm for solo founders, operators, and teams running AI agents.

### Why It Works
1. **Day-to-Night Operational Handoff (`2000`):** At the end of the workday, operational agents audit their Daily, Weekly, and Monthly task lists, log completed work, and package unresolved discrepancies into structured overnight work orders.
2. **Autonomous Overnight Watch (`2000 – 0600`):** Overnight subagents execute low-risk research, drafting, data reconciliation, and technical maintenance while you sleep—resolving routine bottlenecks before morning.
3. **Weekend & Monthly Cadence Discipline:**
   - **Friday Evening (`2000`):** Queues asynchronous weekly prep items for the **Weekend Watch** without risking live customer interactions or unapproved spend.
   - **Month-End Baseline + 3-Day Post-Close Audit:** Next month's baseline task list is drafted before month-end so Day 1 begins cleanly, followed by a 3-day reconciliation audit (`Days 1–3`) to adjust active targets.
4. **Actionable Morning Muster (`0630`):** Your Executive Assistant (EA) agent consolidates overnight completions and highlights **Command Decisions & Unblock Items**—telling you immediately what needs your input so your agents aren't backlogged during the day.

---

## Choose Your Architecture

This repository ships with two complete, ready-to-deploy editions so you don't over-engineer a single project or under-structure a portfolio:

| Edition | Path | Best For | Agent Topology |
| :--- | :--- | :--- | :--- |
| **Single-Company Edition** | [`single-company/`](single-company/) | Solo founders, single businesses, creator brands, or dedicated project teams | 1 Operations Lead Agent (or functional domain leads) + Overnight Subagents + Optional EA Brief |
| **Multi-Company (Holding) Edition** | [`multi-company/`](multi-company/) | Holding companies, multi-LLC portfolios, agencies, or serial builders running independent ventures | 1 Chief of Staff / EA Agent + Independent Entity Coordinators (1 per venture) + Overnight Subagents + Shared IT/Ops Escalation |

---

## Repository Structure

```text
eight-oclock-agent-ops/
├── README.md                                  # You are here
├── LICENSE                                    # MIT License
├── docs/
│   ├── METHODOLOGY.md                         # Naval Eight O'Clock & Muster adaptation theory
│   ├── SCHEDULE-AND-GUARDRAILS.md             # Daily, Weekend Watch, Month-End & Safety rules
│   └── AUTOMATION-SCHEDULING.md               # Cron, n8n, systemd, and agent runner examples
├── prompts/
│   ├── 01-task-cadence-generator.md           # Prompt for agents to build Daily/Weekly/Monthly lists
│   ├── 02-eight-oclock-reporter.md            # Prompt for 2000 evening report generation
│   ├── 03-overnight-watch-worker.md           # Prompt for 2000-0600 autonomous subagent execution
│   └── 04-muster-report-compiler.md           # Prompt for 0630 EA morning Muster Brief
├── single-company/
│   ├── README.md                              # Single-company setup guide
│   ├── workspace/
│   │   ├── Operations/
│   │   │   └── Task-Cadence.template.md       # Daily / Weekly / Monthly checklist template
│   │   ├── Daily-Reports/
│   │   │   └── YYYY-MM-DD.template.md         # 2000 Eight O'Clock Report template
│   │   ├── Overnight-Logs/
│   │   │   └── YYYY-MM-DD.template.md         # Overnight subagent execution log
│   │   └── Muster-Reports/
│   │       └── YYYY-MM-DD.template.md         # 0630 Morning Muster Brief template
│   └── examples/
│       └── sample-cycle.md                    # End-to-end example (2000 -> Overnight -> 0630)
└── multi-company/
    ├── README.md                              # Multi-company portfolio setup guide
    ├── workspace/
    │   ├── executive-assistant/
    │   │   ├── Muster-Reports/
    │   │   │   └── YYYY-MM-DD.template.md     # Cross-entity 0630 Muster Brief template
    │   │   └── Escalations/
    │   │       └── IT-Infra-Tickets.template.md
    │   └── entities/
    │       ├── entity-alpha/
    │       │   ├── Operations/
    │       │   │   └── Task-Cadence.template.md
    │       │   ├── Daily-Reports/
    │       │   │   └── YYYY-MM-DD.template.md
    │       │   └── Overnight-Logs/
    │       │       └── YYYY-MM-DD.template.md
    │       └── entity-beta/
    │           ├── Operations/
    │           │   └── Task-Cadence.template.md
    │           ├── Daily-Reports/
    │           │   └── YYYY-MM-DD.template.md
    │           └── Overnight-Logs/
    │               └── YYYY-MM-DD.template.md
    └── examples/
        └── sample-portfolio-cycle.md          # Multi-entity example (2 entities + EA Muster)
```

---

## Quick Start (15 Minutes)

1. **Pick Your Edition:** Copy either `single-company/workspace/` or `multi-company/workspace/` into your agent workspace directory (e.g., `/opt/data/AgentOps/` or `./workspace/`).
2. **Ground Your Agents in Reality:** Place your company's Business Plan, SOPs, or project docs in each entity's `Docs/` folder, then run [`prompts/01-task-cadence-generator.md`](prompts/01-task-cadence-generator.md) so each agent drafts its own realistic `Task-Cadence.md`.
3. **Configure Agent Instructions:** Append the role rules from [`prompts/02-eight-oclock-reporter.md`](prompts/02-eight-oclock-reporter.md), [`prompts/03-overnight-watch-worker.md`](prompts/03-overnight-watch-worker.md), and [`prompts/04-muster-report-compiler.md`](prompts/04-muster-report-compiler.md) into your agents' system prompts (`SOUL.md`, `CLAUDE.md`, `AGENTS.md`, or crew definitions).
4. **Schedule the Watch Cycle:** Wire up three cron/n8n triggers using [`docs/AUTOMATION-SCHEDULING.md`](docs/AUTOMATION-SCHEDULING.md):
   - **`20:00` (8:00 PM):** Operational agents write their Eight O'Clock Reports.
   - **`20:15 – 05:45`:** Overnight subagents execute queued low-risk tasks and log results.
   - **`06:30` (6:30 AM):** EA agent compiles and delivers your **Muster Report**.

---

## Framework Compatibility

Because **Eight O'Clock Agent Ops** uses plain Markdown files, deterministic folder paths, and role-based prompts, it works with any local or cloud agent stack:
- **Hermes Agent** (`SOUL.md` + isolated profiles + cron/subagents)
- **Claude Code / Cursor / Windsurf** (`CLAUDE.md` / `.cursorrules` + scheduled CLI tasks)
- **n8n / Activepieces / Make** (cron triggers calling local Ollama/LocalAI or cloud LLMs)
- **CrewAI / LangGraph / AutoGen / OpenClaw** (file-backed state handoffs between crews)

---

## Contributing & License

Pull requests for additional automation adapters (n8n JSON workflows, systemd timers, GitHub Actions, or OpenClaw/Hermes skill wrappers) are welcome. Licensed under the [MIT License](LICENSE).
