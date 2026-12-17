# AI Receipt & PDF Archive to IRS Schedule C Ledger (n8n v1.x — 25 Active Nodes)

![2027 SMB Finance AI Automation Suite](./cover_n8n_finance_pack.png)

[![n8n v1.x](https://img.shields.io/badge/n8n-v1.x%20Compatible-EA4B71?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io)
[![Active Nodes](https://img.shields.io/badge/Workflow-25%20Nodes%20%2B%206%20Sticky%20Notes-2563EB?style=flat-square)](#workflow-architecture)
[![IRS Schedule C](https://img.shields.io/badge/IRS-Schedule%20C%20(2027)-1D4ED8?style=flat-square)](https://www.irs.gov/forms-pubs/about-schedule-c-form-1040)
[![Zero SaaS Fees](https://img.shields.io/badge/SaaS%20Fees-%240%2Fmo-16A34A?style=flat-square)](#3-minute-quickstart)
[![MIT License](https://img.shields.io/badge/License-MIT-0F172A?style=flat-square)](./LICENSE)

A production-grade, self-hostable **n8n v1.x** workflow (**25 active nodes + 6 color-coded canvas Sticky Notes**) that automatically turns incoming Gmail receipts and PDF invoices into an audit-ready **IRS Schedule C (Form 1040)** Google Sheets ledger — complete with **Google Drive PDF archiving**, **deterministic IRS Line 24b 50% Meals math**, **AI confidence gating**, **FNV-1a deduplication**, **high-value (`>= $500`) CPA Slack audit alerts**, a **Monday 8 AM Weekly Tax Digest**, and **diagnostic error monitoring**.

**Why build this?** Most US freelancers, solo consultants, and single-member LLCs pay `$20–$40/month` for receipt-scanning SaaS just to categorize 30–100 email receipts a month. With `gpt-4o-mini` (or Google Gemini) on your own n8n instance, the same pipeline costs **less than `$0.001` per receipt**, keeps your financial records in your own Google Drive & Google Sheets, and never locks your books behind a recurring subscription.

---

## Workflow Architecture

```mermaid
flowchart LR
    A["Gmail Receipt Trigger<br/>(with PDF attachments)"] --> B{"IF Has PDF?"}
    B -- Yes --> C["Extract PDF Text"] --> D["Archive PDF to Google Drive"] --> F["Merge Payload"]
    B -- No --> E["Normalize Email Body"] --> F
    F --> G["OpenAI Structured Extractor<br/>(gpt-4o-mini JSON Mode)"] --> H["IRS 50% Meals & FNV-1a<br/>Dedup Engine (JS Code)"]
    H --> I{"Confidence < 0.80?"}
    I -- Yes --> J["Manual_Review_Queue<br/>+ Slack Alert"]
    I -- No --> K["Lookup Dedup Fingerprint<br/>in Google Sheets"] --> L{"Duplicate?"}
    L -- Yes --> M["Skip Duplicate"]
    L -- No --> N["Append 13-Col Row to<br/>Schedule_C_Ledger"] --> O{">= $500?"}
    O -- Yes --> P["Slack CPA Audit Alert<br/>+ Drive Link"]
    Q["Monday 8 AM Trigger"] --> R["Aggregate 7-Day Spend &<br/>Est. 28% Tax Savings"] --> S["Weekly Digest Email"]
    T["Error Trigger"] --> U["Format Diagnostics"] --> V["Email + Slack Alerts"]
```

### What Makes This Production-Ready (Not a Toy Demo)
1. **Dual Email + PDF Ingestion & 7-Year Drive Archiving**: Automatically extracts text from attached PDF invoices, archives the original PDF to Google Drive (`YYYY-MM-DD_subject.pdf`), and saves the direct archive URL right inside your tax ledger.
2. **Deterministic IRS Line 24b 50% Meals Math (Zero LLM Arithmetic)**: Pure JavaScript normalizes ISO dates, computes fiscal quarters (`Q1`–`Q4`), and enforces the 50% IRS Line 24b Meals deduction cap cleanly (`Math.round(grossUsd * 0.5 * 100) / 100`).
3. **AI Confidence Quarantine (`< 0.80`)**: Ambiguous or promotional emails are routed to a separate `Manual_Review_Queue` tab + Slack alert instead of polluting your Schedule C books.
4. **64-Bit FNV-1a Composite Deduplication**: Blocks re-forwarded receipts or duplicate vendor confirmations so you never double-claim a tax deduction.
5. **High-Value (`>= $500`) CPA Audit Watchdog + Monday 8 AM Tax Digest**: Instant Slack notification for capital/high-value expenses, plus an automated Monday morning email summarizing trailing 7-day spend and estimated 28% tax savings.
6. **Diagnostic Error Branch**: Built-in `Error Trigger` classifies OAuth expiry, API `429` limits, missing tabs, or JSON errors with fix hints to Email & Slack.

---

## Repository Contents

| File | Description |
| --- | --- |
| [`ai-gmail-receipt-to-schedule-c-free.json`](./ai-gmail-receipt-to-schedule-c-free.json) | Ready-to-import n8n v1.x workflow JSON (**25 active nodes + 6 color-coded Sticky Notes**, zero hardcoded credentials). |
| [`Schedule_C_Ledger_Starter.csv`](./Schedule_C_Ledger_Starter.csv) | Ready-to-import 13-column Google Sheets starter CSV + 3 sample 2027 rows (showing IRS Line 24b 50% Meals & `$500+` audit flag). |
| [`cover_n8n_finance_pack.png`](./cover_n8n_finance_pack.png) | Workflow suite overview visual. |
| [`LICENSE`](./LICENSE) | MIT License. |

---

## 3-Minute Quickstart

### Step 1 — Import the n8n Workflow JSON
1. Open your self-hosted **n8n v1.x** or **n8n Cloud** workspace.
2. Create a new workflow, click the top-right **`...`** menu, and select **Import from File**.
3. Upload [`ai-gmail-receipt-to-schedule-c-free.json`](./ai-gmail-receipt-to-schedule-c-free.json).

### Step 2 — Import the Starter Google Sheet CSV
1. Create a new Google Sheet (e.g., `2027 Schedule C Tax Ledger`).
2. Go to **File → Import → Upload** and select [`Schedule_C_Ledger_Starter.csv`](./Schedule_C_Ledger_Starter.csv).
3. Rename the worksheet tab to **`Schedule_C_Ledger`** (exact spelling), and add a second tab named **`Manual_Review_Queue`** with Row 1 headers:
   `Date | Vendor | Gross USD | Schedule C Line | Confidence | Audit Notes | Source Ref | Drive Archive Link | Status`
4. Create a Google Drive archive folder (e.g., `IRS_Receipts_Archive`) and copy its folder ID.

### Step 3 — Connect Credentials & Activate
1. Connect **Gmail OAuth2**, **Google Drive OAuth2**, **OpenAI API** *(swappable to Google Gemini/Claude)*, **Google Sheets OAuth2**, and optional **Slack Bot Token**.
2. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_GOOGLE_DRIVE_ARCHIVE_FOLDER_ID`, `YOUR_FINANCE_EMAIL`, `YOUR_ALERT_EMAIL`, and Slack channel placeholders.
3. Click **Test Workflow** with a sample receipt email, verify the new row in `Schedule_C_Ledger`, delete the 3 sample rows, and toggle **Active**.

---

## Free Open-Source Workflow vs. Full 3-Workflow SMB Finance AI Pro Suite ($49 One-Time)

This MIT repository gives you our full 25-node receipt & Schedule C automation for free. If you run an active US LLC, agency, or consultancy and want the **complete 3-workflow finance operations stack** (adding automated **Stripe + PayPal Monthly P&L CFO Watchdog** and **3-Stage Overdue Client Invoice Chaser** + full setup manual), grab the Pro Suite:

| Capability | Free Open-Source Repo (MIT) | 2027 SMB Finance AI Pro Suite ($49 One-Time) |
| --- | :---: | :---: |
| Gmail + PDF Receipt Extraction & Drive Archiving | Included | Included |
| IRS Schedule C Line 24b 50% Meals + FNV-1a Dedup + Weekly Digest | Included | Included |
| **Workflow 02: Stripe + PayPal Monthly P&L Watchdog** (parallel revenue/fee/refund reconciliation + AI CFO margin-drop & >5% refund-spike alerts) | — | **Included** |
| **Workflow 03: 3-Stage Overdue Invoice Smart Follow-Up Agent** (tone-calibrated Day+3 / Day+10 / Day+21 AI payment reminders + Slack escalation) | — | **Included** |
| Complete Buyer Setup & Troubleshooting Manual + v1.x Updates | README Quickstart | **Full Manual Included** |
| **Price** | **Free (MIT)** | **[$49 One-Time (Instant ZIP Download)](https://www.creem.io/product/prod_6a2LydRfBrPitvNpvg2LMZ)** |

**[Get the Complete 3-Workflow 2027 SMB Finance AI Pro Suite ($49 One-Time — Zero Subscriptions) →](https://www.creem.io/product/prod_6a2LydRfBrPitvNpvg2LMZ)**

---

## Disclaimer

This workflow is an automated bookkeeping aid for organizing Schedule C records and does not constitute licensed CPA, legal, or tax advice. Always review your final ledger with a qualified tax professional before filing Form 1040 / Schedule C.

---

## More One-Time-Purchase Tools by TaxSnap Tools

Zero recurring subscriptions, 100% local privacy:
- **[TaxSnap 2027 — Free Chrome Extension](https://chromewebstore.google.com/detail/gehdmofddcggbokjgepaimkaikabglem)** ([Pro Season Pass $9.99](https://www.creem.io/product/prod_3gtXfpfN5beBrUK0IKm2HB)) — 100% local Chrome extension exporting web receipts & bank CSVs into IRS Schedule C spreadsheets.
- **[TableSnap Pro — Free Chrome Extension](https://chromewebstore.google.com/detail/gkdlnamndfinmabmgomnhjiplbonckck)** ([Lifetime Pro $12.90](https://www.creem.io/product/prod_18Mp5OCYcdDWGoBYEScPYQ)) — One-click HTML table & CSS grid exporter to Excel (.xlsx), CSV, JSON, and Markdown.
- **[EAA Audit Pro for Figma ($24 Lifetime)](https://www.creem.io/product/prod_46vGFRvCKkzfptiXSebUch)** — Offline WCAG 2.2 & European Accessibility Act compliance auditor + client PDF reports inside Figma.
- **[TokenShip AI for Figma ($19 Lifetime)](https://www.creem.io/product/prod_6KpIqnyzGLZXa4L5yXQ96q)** — Export Figma Auto-Layout frames to Tailwind CSS v4 `@theme`, W3C Design Tokens, and Cursor/Claude prompts.
- **[LocaleGuard Pro for Figma ($19 Lifetime)](https://www.creem.io/product/prod_4UoXf2S8kByQ8li2VECfeX)** — Test German/French/Spanish UI text overflow & round-trip JSON/CSV translations inside Figma.
