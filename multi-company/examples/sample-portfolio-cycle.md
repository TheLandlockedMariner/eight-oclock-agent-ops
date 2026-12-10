# Sample Portfolio Cycle: Multi-Company Edition

This example shows how two completely separate single-member LLCs—**Harbor Press, LLC** (publishing/consulting) and **Apex Gear & Supply, LLC** (e-commerce)—file independent `20:00` Eight O'Clock Reports, execute scoped overnight tasks, and roll up into a single `06:30` Portfolio Muster Report.

---

## 1. `20:00` Report — Harbor Press, LLC (`entities/harbor-press/Daily-Reports/2026-12-10.md`)

```markdown
# Eight O'Clock Report — Harbor Press, LLC
- **Date:** 2026-12-10 | **Time:** 20:00 | **Coordinator:** Clara
- **Condition:** `GREEN`

## 1. Day Watch Summary
- Logged 14 new newsletter subscribers and verified KDP listing metadata for two active titles.
- Organized 3 archival source notes for next week's essay.

## 2. Entity Operational & Financial Snapshot
- **Today's Activity:** 4 book units sold | 1 documentary research inquiry
- **MTD Revenue / Key Metrics:** $412.50 KDP royalties (est.) | 1,280 active subscribers
- **Compliance & Scope Check:** Nominal; strictly scoped to publishing & research IP.

## 3. Overnight Watch Orders (20:15 – 05:45)
- **[ISSUE-01]:** Outline next week's 1,200-word historical dispatch from today's 3 archival source notes.
  - **Overnight Action:** Compile primary-source citations and draft outline in `entities/harbor-press/Drafts/2026-12-11-dispatch-outline.md`.

## 4. Weekend Watch Queue (Friday 20:00 Only)
- `N/A (Thursday)`

## 5. Human Unblock Queue
- **[BLOCKER-01]:** Confirm hourly consulting rate ($125/hr vs. flat project fee) for incoming documentary inquiry before Clara drafts a proposal.
```

---

## 2. `20:00` Report — Apex Gear & Supply, LLC (`entities/apex-gear/Daily-Reports/2026-12-10.md`)

```markdown
# Eight O'Clock Report — Apex Gear & Supply, LLC
- **Date:** 2026-12-10 | **Time:** 20:00 | **Coordinator:** Marcus
- **Condition:** `AMBER`

## 1. Day Watch Summary
- Processed 9 storefront orders ($318.00 gross); 8 synced cleanly, 1 flagged a webhook timeout.
- Updated daily net profit and giveback accrual ledger.

## 2. Entity Operational & Financial Snapshot
- **Today's Orders / Bookings / Leads:** 9 orders ($318.00 gross)
- **MTD Revenue / Net Margin / Accruals:** $2,890.00 gross | $1,420.00 net | $92.00 giveback accrued
- **Vendor / Fulfillment Health:** 1 webhook retry queued for IT check.

## 3. Overnight Watch Orders (20:15 – 05:45)
- **[ISSUE-01]:** Route order #1084 webhook timeout to IT agent (`IT-001`) to verify fulfillment sync.
  - **Overnight Action:** Log ticket in `executive-assistant/Escalations/IT-Infra-Tickets.md` and verify order status after retry.
- **[ISSUE-02]:** Compare 3 print-on-demand vendor quotes for Q1 graphic tee launch.
  - **Overnight Action:** Build unit-margin comparison table in `entities/apex-gear/Operations/2026-12-10-pod-vendor-comparison.md`.

## 4. Weekend Watch Queue (Friday 20:00 Only)
- `N/A (Thursday)`

## 5. Human Unblock Queue
- **[BLOCKER-01]:** Select preferred POD vendor from overnight comparison table so sample order can be placed.
```

---

## 3. `06:30` Portfolio Muster Report (`executive-assistant/Muster-Reports/2026-12-11.md`)

```markdown
# Portfolio Morning Muster Report — Vanguard Holdings
- **Date:** 2026-12-11 | **Time:** 06:30 | **Prepared By:** Elena (EA)
- **Reports Received:** `2 / 2` Entities | **Portfolio Posture:** `GREEN` (Webhook fixed overnight)

## 1. Human Unblock Queue (Decisions Needed From Owner Today)
- **[Harbor Press — Clara]:** Confirm whether to quote $125/hr or a flat project fee for the documentary research inquiry.
- **[Apex Gear & Supply — Marcus]:** Review `entities/apex-gear/Operations/2026-12-10-pod-vendor-comparison.md` and approve sample order vendor.

## 2. Resolved Overnight (20:15 – 05:45 Subagent Completions)
- **[Harbor Press]:** Drafted 1,200-word dispatch outline with primary citations -> `entities/harbor-press/Drafts/2026-12-11-dispatch-outline.md`.
- **[Apex Gear & Supply]:** Built 3-vendor POD margin comparison -> `entities/apex-gear/Operations/2026-12-10-pod-vendor-comparison.md`.
- **[IT / Infrastructure]:** Ticket `IT-001` resolved; order #1084 webhook retried and confirmed synced with fulfillment.

## 3. Entity Readiness & Financial Snapshot
| Entity | Coordinator | Condition | Yesterday Activity | MTD Key Metric | Today's Top Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Harbor Press, LLC** | Clara | `GREEN` | 4 book sales, 1 inquiry | $412.50 est. royalties | Scope documentary inquiry once rate is confirmed |
| **Apex Gear & Supply, LLC** | Marcus | `GREEN` | 9 orders ($318.00) | $2,890.00 gross / $1,420.00 net | Place Q1 shirt sample order upon vendor approval |

## 4. Cadence & Missing Report Alerts
- **Missing Reports:** None (`2 / 2` received on time)
- **Active Cadence Window:** Standard Weekday Watch
```
