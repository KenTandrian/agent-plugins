---
name: sure-checkup
description: Run a freshness-first financial checkup in Sure before quoting balances, net worth, cashflow, holdings, or budgets. Use whenever the user asks about their current financial snapshot, spending trends, portfolio, or "anything I should know about my finances?".
---

# Sure Freshness & Reporting Checkup

Always verify ledger freshness and check for known cross-tool reporting traps before presenting Sure numbers as current truth.

## Procedure

1. **Verify account list and freshness first:**
   - Call `get_accounts` to get exact account UUIDs, balances, currencies, and borrowing terms.
   - For primary depository and credit card accounts, call `get_transactions(account_ids=["<id>"], sort_by="date", order="desc", page_size=1)` to find the latest recorded transaction date.
   - **Stale-ledger rule:** If an account's latest transaction is older than ~30 days (or missing the most recently closed statement month), state that upfront before quoting its balance or spending totals, and flag any accounts the user mentions that are missing from `get_accounts`.
   - Note: `get_statement_coverage` tracks uploaded PDFs in the Statement Vault, **not** ledger transaction freshness — an account can have `missing` statement coverage while still having imported transactions.

2. **Surface proactive signals (`get_insights`, `get_bill_audit`):**
   - Call `get_insights` for nightly computed alerts (bank fees, idle cash, spending anomalies, subscription audits).
   - Call `get_bill_audit` for overdue bills and `undeclared_candidates` (detected recurring charges not yet tracked as bills).

3. **Guard against known reporting traps:**
   - **Sparse prior periods (`get_income_statement`):** Never interpret a `0.00` prior period in `compare_previous_period: true` as zero spending — verify whether transactions were actually imported for that period first.
   - **Liability sign flip (`get_balance_sheet`):** `liabilities.current` is returned **positive**, whereas `liabilities.monthly_history.values` are **negative**. Normalize signs before computing deltas.
   - **Holdings weight & cost basis (`get_holdings`):** `weight` is **per-account** (including cash), not % of total portfolio. Inspect `lots` before quoting unrealized gains — zero-cost lots (e.g., RSUs or missing cost basis) pull `average_cost` down artificially.
   - **Budget payload size (`get_budget`):** Default to `prior_months: 0` unless the user explicitly asks for multi-month budget trends (larger `prior_months` payloads can overflow context).
