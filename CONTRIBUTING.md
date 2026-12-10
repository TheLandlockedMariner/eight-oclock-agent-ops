# Contributing to Eight O'Clock Agent Ops

Thank you for helping improve **Eight O'Clock Agent Ops**! Whether you are adding an automation adapter, refining an agent prompt, or sharing an anonymized workflow example, contributions are welcome.

## What We Are Looking For
- **Automation Adapters:** Ready-to-import n8n JSON workflows, `systemd` service/timer units, Docker Compose examples, or Python/shell runner scripts.
- **Framework Integrations:** Setup guides or skill wrappers for Hermes Agent, Claude Code, CrewAI, AutoGen, LangGraph, or OpenClaw.
- **Template & Prompt Improvements:** Clearer guardrails, tighter formatting, or edge-case fixes for weekend/month-end cadences.
- **Anonymized Examples:** Real-world single-company or multi-company cycle examples (with all private business/client data removed).

## Ground Rules for Pull Requests
1. **Keep It Framework-Agnostic:** Core templates and prompts in `prompts/`, `single-company/`, and `multi-company/` should remain plain Markdown with zero vendor lock-in. Place tool-specific scripts or JSON flows under `docs/adapters/` or a clearly labeled subfolder.
2. **Preserve Entity Isolation:** Any multi-company additions must maintain strict separation between entities (no shared client lists, ledgers, or cross-entity data leakage).
3. **Never Commit Private Data:** Do not include real API keys, personal names, private business plans, or live financial records in examples or commits.
4. **Keep Guardrails Intact:** Overnight and weekend subagent prompts must always prohibit autonomous external sending, spending, or contract execution.

## How to Submit a Change
1. **Fork** the repository and create a new branch (`git checkout -b feat/your-feature-name`).
2. **Test** your prompt, template, or script locally to verify Markdown formatting and file paths.
3. **Commit** your changes with a clear, concise commit message.
4. **Open a Pull Request** describing what you added or improved and why it helps operators.

## Reporting Issues
Have an idea or found a flaw in the schedule or templates? Open a GitHub Issue describing the scenario, which edition (`single-company` or `multi-company`) you are using, and your suggested improvement.
