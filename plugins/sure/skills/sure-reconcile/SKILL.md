---
name: sure-reconcile
description: Run a monthly close, statement import, or transaction backfill in Sure. Use when importing bank or credit card PDFs/CSVs, linking internal transfers, resolving spending skew, or reconciling balances to zero against statements.
---

# Sure Monthly Reconciliation & Import Workflow

Execute statement backfills and monthly closes cleanly in one pass with minimal user round-trips.

## 1. Choose the Right Ingestion Path
- **Statement Vault (`upload_account_statement`):** Archives primary-source PDF/CSV/XLSX (SHA-256 deduplicated) so `get_statement_coverage` tracks documents. Has **no `password` parameter** — decrypt password-protected PDFs locally first. Does not import transactions on its own.
- **Sure AI PDF Extraction (`import_bank_statement`):** Extracts from an already-uploaded unencrypted PDF (`pdf_import_id`) into a **draft import only** — there is no `publish_import` MCP tool, so the user must review and publish in the Sure UI.
- **Deterministic Backfill (`create_transaction`):** Best for encrypted bank/CC PDFs, exact `0.00` reconciliation, or structured parsed statements. Always pass a deterministic `external_id` (e.g., `<account_slug>:<YYYY-MM>:<row_index>:<amount>:<hash_prefix>`) plus a consistent `source` (e.g., `"statement_pdf"`) so retries are idempotent.

## 2. Single-Source & Reference Discipline
- **Statements over alerts:** Never mix email/SMS card alerts with monthly statements for the same account and period (alerts include pending holds, reversals, and inconsistent IDs).
- **Pre-fetch IDs once:** Call `get_accounts`, `get_categories`, `get_merchants`, and `get_rules` once at the start of the session and reuse those IDs throughout.

## 3. Link Internal Transfers Immediately
- Identify all payments moving between the user's own accounts (credit card repayments, savings/checking moves, e-wallet top-ups, brokerage/FX transfers) **before** summarizing spend.
- Link them immediately with `match_transfer` (`counterpart_transaction_id` from `get_transfer_match_candidates`, or `target_account_id` for a manual counterpart account) rather than leaving them as expenses that skew monthly totals.

## 4. Batch Unknown Payees & Reconcile to Zero
- **Batch questions:** Group all unrecognized payees into a single compact table (payee, count, total, suggested category) so the user can classify them in one reply instead of per-transaction interruptions.
- **Credit card cycles:** Credit card statement cutoffs rarely match calendar month-end. Reconcile against the **statement closing balance** on the cutoff date first, and clearly distinguish statement-verified balances from derived calendar month-end estimates.
- **Reconcile-to-zero gate:** Preview any opening-balance fix with `set_opening_balance(..., dry_run: true)` before applying. Do not declare a period closed while any unexplained variance remains against the statement closing balance.
