# Privacy Policy — BoardCompare for monday.com

**Effective Date:** December 31, 2026

## 1. Zero External Backend & Native Infrastructure
**BoardCompare** is a 100% client-side monday.com application hosted natively on monday.com's managed CDN (`monday code`). All board schemas, item names, and column values are retrieved directly through the official monday.com GraphQL API inside your authenticated browser session. **BoardCompare does not operate external backend servers and never transmits, logs, or stores your workspace data outside monday.com.**

## 2. Native `monday AI` Processing (`AI:Consume`)
When you explicitly invoke the **AI Reconciliation Analyst** (`Analyze Drift with monday AI` or `Ask AI`), BoardCompare submits a compact comparison summary directly to monday.com's built-in **`run_prompt`** AI Gateway (`API 2026-10`, `MONDAY_STANDARD`) within monday.com's own infrastructure. No third-party LLM API keys or external AI endpoints are used, and prompts are never stored by the developer.

## 3. OAuth Permissions Requested
- **`boards:read`** — Read board columns, status settings, groups, and items in-memory to compute diffs and schema audits.
- **`boards:write`** — Execute explicit user-triggered **Copy to B** actions for missing items.
- **`AI:Consume`** — Invoke monday.com's native `run_prompt` AI Gateway on explicit user action.

## 4. Storage, PII & Data Deletion
- **No PII or Token Storage:** BoardCompare does not collect, log, sell, or store Personally Identifiable Information (PII), OAuth tokens, or board item contents on any external database.
- **Instance Presets:** Optional bookmarked board-pair presets (containing board IDs and match-key column titles only — never item values or PII) are stored exclusively inside monday.com's native `monday.storage.instance` API.
- **Immediate Deletion:** Users can remove saved presets at any time or uninstall BoardCompare from their monday.com account settings to delete all instance storage immediately.

## 5. Third-Party Trackers & Analytics
BoardCompare contains zero third-party advertising trackers, behavioral analytics SDKs, or external telemetry services.

## 6. Privacy & Support Contact
For privacy inquiries, data questions, or security disclosures, contact:
- **Email:** `haramkr7@gmail.com`
- **Terms of Service:** [TERMS.md](./TERMS.md)
- **Documentation:** [BOARDCOMPARE.md](./BOARDCOMPARE.md)
