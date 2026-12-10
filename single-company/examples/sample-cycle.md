# Sample Cycle: Single-Company Edition (Acme Roast Co.)

## Step 1: `20:00` Eight O'Clock Report (`Daily-Reports/2026-12-10.md`)

```markdown
# Eight O'Clock Report — Acme Roast Co.
- **Date:** 2026-12-10 | **Time:** 20:00 | **Reporting Agent:** OpsLead
- **Condition:** `AMBER`

## 1. Day Watch Summary (Completed Today)
- Processed 6 DTC Shopify orders ($184.94 gross); all 6 synced cleanly to fulfillment.
- Answered 2 routine tracking inquiries using approved templates.

## 2. Operational & Financial Snapshot
- **New Orders / Leads / Tickets Today:** 6 orders ($184.94) | 1 wholesale inquiry
- **Month-to-Date (MTD) Revenue / Key Metric:** $1,940.00 (64 orders)
- **System / Storefront / Pipeline Health:** Nominal; 1 SKU low-stock warning on House Blend 2lb label.

## 3. Overnight Watch Orders (20:15 – 05:45 Subagent Queue)
- **[ISSUE-01]:** Research wholesale prospect "Northwoods Outfitters" and draft a custom bulk pricing reply.
  - **Overnight Action:** Check their store profile and draft a 3-tier wholesale reply using our approved wholesale margin sheet. Do not send.
  - **Output Path:** `Drafts/2026-12-10-northwoods-wholesale-reply.md`
- **[ISSUE-02]:** Audit MTD unit profit margins across all 8 active SKUs.
  - **Overnight Action:** Calculate net margin after fulfillment fees and update `Operations/MTD-Margin-Ledger.md`.
  - **Output Path:** `Operations/MTD-Margin-Ledger.md`

## 4. Weekend Watch Queue (Friday 20:00 Only)
- `N/A (Thursday)`

## 5. Human Unblock Queue (For 06:30 Muster Report)
- **[BLOCKER-01]:** Approve whether to offer Net-15 terms to Northwoods Outfitters if they order 25+ bags.
```

---

## Step 2: `06:30` Morning Muster Report (`Muster-Reports/2026-12-11.md`)

```markdown
# Morning Muster Report — Acme Roast Co.
- **Date:** 2026-12-11 | **Time:** 06:30 | **Prepared By:** OpsLead
- **Overall Condition:** `AMBER` | **20:00 Report Received:** `Yes`

## 1. Human Unblock Queue (Handle First Today)
- **[UNBLOCK-01]:** Decide on Net-15 payment terms for Northwoods Outfitters (25+ bag wholesale tier) so the drafted reply in `Drafts/2026-12-10-northwoods-wholesale-reply.md` can be sent today.

## 2. Resolved Overnight (20:15 – 05:45)
- **[ISSUE-01]:** Researched Northwoods Outfitters (3 retail locations) and drafted wholesale pricing email -> `Drafts/2026-12-10-northwoods-wholesale-reply.md`.
- **[ISSUE-02]:** Reconciled MTD SKU margins ($1,012.40 net profit across 64 orders; 52.2% net margin) -> `Operations/MTD-Margin-Ledger.md`.

## 3. Operational Snapshot & Today's Focus
- **Yesterday's Metrics:** 6 orders ($184.94 gross) | MTD: $1,940.00 gross / $1,012.40 net
- **Top Priority Today:** Review wholesale draft, confirm Net-15 policy, and send quote to Northwoods Outfitters.
```
