# BoardCompare for monday.com — Installation & User Guide

**BoardCompare** is a native, client-side cross-board visual diff, schema drift auditor, and AI reconciliation analyst built for **monday.com** Operations, RevOps, Finance, and PMO teams.

- **Hosted 100% natively on `monday code` CDN** — zero external backend servers.
- **Powered by native `monday AI`** (`run_prompt` GraphQL API `2026-10`, `MONDAY_STANDARD`) — zero external AI API keys required.
- **Demo Video (MP4):** [Download / Watch `boardcompare-demo.mp4`](./boardcompare-demo.mp4)

---

## 1. Quick Installation (2 Steps)

1. Install **BoardCompare** into your monday.com account using the official monday.com installation link and approve the minimal permissions (`boards:read`, `boards:write`, `AI:Consume`).
2. Open any monday.com board, click **`+` (Add View)** → **Apps** → select **`BoardCompare`**.

---

## 2. How to Use BoardCompare

### Step 1: Select Board A, Board B, and Match Strategy
- Your current board automatically loads as **Board A (Source)**.
- Select any second accessible board as **Board B (Target)** (for example: *CRM Closed Deals* vs. *Finance Invoicing*, or *Master Template* vs. *Client Project Board*).
- Choose your matching key (**Item Name** or any shared column such as `Deal ID`, `SKU`, or `Email`) and matching mode:
  - **Exact:** Strict string match.
  - **Smart:** Case-insensitive, whitespace- and punctuation-normalized match.
  - **Fuzzy:** Typo-tolerant similarity matching (e.g., `Acme Corp` ↔ `ACME Corp.`).

### Step 2: Inspect Cell-by-Cell Row Reconciliation
- View your overall **Sync Health Score (%)**, changed rows, missing items (`Only in Board A` / `Only in Board B`), and automatic **numeric variance deltas** (e.g., `-2,500`, `+4,000`).
- Click any item name to open its native monday.com item card.
- For records missing in Board B, click **`Copy to B`** to explicitly copy scalar fields into the matching group on Board B (strictly user-initiated; BoardCompare never auto-modifies your data).

### Step 3: Audit Schema & Status Label Drift
- Open the **Schema & Status Drift** tab to flag missing columns, column type mismatches (`numbers` vs `text` that break rollups/automations), renamed or missing **Status labels**, and group structure differences.

### Step 4: Analyze Drift with Native `monday AI`
- Open the **AI Analyst** tab (or click **`AI Drift Brief`** in the top bar) and run **`Analyze Drift with monday AI`**.
- BoardCompare sends a compact, structured comparison digest to monday.com's native **`run_prompt`** AI Gateway (`MONDAY_STANDARD`) to return:
  - **Executive Summary & Risk Level** (`High` / `Medium` / `Low`)
  - **Diagnosed Root Causes**
  - **Prioritized Remediation Plan**
  - **Semantic Alignment Suggestions** (e.g., `"Invoiced" -> "Billed"`)
- Use quick prompts or **Ask monday AI** to ask follow-up questions or draft ready-to-send Finance/RevOps follow-up messages, and copy the formatted **AI Executive Brief** in one click.

### Step 5: Check Duplicate Keys & Export Audit Reports
- Review **Duplicates & Saved Pairs** to catch duplicate key collisions before totaling numbers, and save frequently compared board pairs via `monday.storage.instance`.
- Export Excel-ready UTF-8 **CSV** or structured **Markdown (`.md`)** audit reports anytime.

---

## 3. OAuth Scopes & Security Justification

| Scope | Why It Is Required |
| :--- | :--- |
| `boards:read` | Reads board schemas, status label definitions, groups, and paginated items (`items_page`) inside your authenticated browser session to compute comparisons. |
| `boards:write` | Used strictly when a user explicitly clicks **Copy to B** on a missing record (`create_item` with `create_labels_if_missing: false`). |
| `AI:Consume` | Calls monday.com's native `run_prompt` AI Gateway (`API 2026-10`, `MONDAY_STANDARD`) when the user clicks **Analyze Drift with monday AI** or asks an AI follow-up question. |

---

## 4. Support & Legal

- **Support Email:** `haramkr7@gmail.com` (Target response SLA: within 2 business days)
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md)
- **Terms of Service:** [TERMS.md](./TERMS.md)
