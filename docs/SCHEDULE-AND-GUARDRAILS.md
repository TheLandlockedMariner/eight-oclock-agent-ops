# Schedule Cadence & Operational Guardrails

## 1. Standard Operating Rhythm

| Window | Event | Owner | Purpose |
| :--- | :--- | :--- | :--- |
| **Daily `20:00`** | Eight O'Clock Report | Operations / Entity Lead | Audit Daily checklist, log metrics, queue overnight subagent tasks, flag human blockers. |
| **Nightly `20:15–05:45`** | Overnight Watch | Overnight Subagents | Execute low-risk asynchronous tasks (drafts, research, ledgers, data cleanup, IT tickets). |
| **Daily `06:30`** | Morning Muster Report | EA / Operations Lead | Deliver consolidated morning brief highlighting overnight fixes and human unblock items. |
| **Friday `20:00`** | Friday Eight O'Clock + Weekend Queue | Operations / Entity Lead | Batch weekly preparatory items from `Task-Cadence.md` for the Weekend Watch. |
| **Sat–Sun** | Weekend Watch | Overnight/Weekend Subagents | Execute asynchronous weekly prep (content drafts, vendor research, catalog checks) without touching live customer or financial actions. |
| **Last Business Day of Month** | Next-Month Baseline Draft | Operations / Entity Lead | Draft next month's baseline task list so Day 1 begins with zero gap. |
| **Days `1–3` of New Month** | 3-Day Post-Close Audit | Operations / Entity Lead + EA | Reconcile prior month's final numbers (orders, payouts, expenses, charitable accruals) and adjust active monthly targets. |

---

## 2. Hard Guardrails for Autonomous Overnight & Weekend Work

To prevent runaway API costs, hallucinated commitments, or compliance violations while you sleep, enforce these four rules across all agent system prompts:

1. **Green-Light (Autonomous Overnight/Weekend) Actions:**
   - Primary-source research, web/document lookups, and competitor/vendor comparisons.
   - Drafting newsletters, social copy, scripts, SOPs, and email replies *saved as local drafts* (never auto-sent externally).
   - Reconciling spreadsheets/ledgers, calculating unit margins, and verifying SKU/catalog metadata.
   - Local file organization, Markdown formatting, and internal health/webhook checks.
2. **Red-Light (Human Approval Required — Never Auto-Execute):**
   - Spending money, changing ad budgets, issuing refunds, or modifying live pricing.
   - Signing contracts, making legal/regulatory claims, or altering compliance boundaries.
   - Publishing live posts, sending external emails/DMs, or pushing unreviewed code to production.
3. **Strict Entity Separation (Multi-Company Edition):**
   - Agents must never mix customer lists, bank/ledger figures, brand voices, or vendor agreements across separate LLCs or projects.
4. **No Invented Metrics:**
   - If live API/storefront data is unavailable, agents must record `DATA UNAVAILABLE` or `[PENDING VERIFICATION]` rather than estimating or fabricating numbers.
