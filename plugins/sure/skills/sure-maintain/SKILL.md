---
name: sure-maintain
description: Maintain Sure categorization rules and recurring bills across multiple tools. Use when automating recurring payees or own-account transfers with rules, auditing overdue or undeclared bills, or setting up subscriptions and installments.
---

# Sure Rules & Bills Maintenance

Focus on cross-tool patterns that go beyond single-tool parameter requirements (which Sure's tool schemas already enforce).

## Transaction Rules
1. **Check existing rules first (`get_rules`, `get_rule_options`):** Avoid duplicates and note Sure's built-in non-AI actions (`bayes_categorize`, `fill_similar_merchants`) before creating bespoke rules.
2. **Automate recurring internal transfers natively:** Use the `set_as_transfer_or_payment` action (targeted to an account UUID from `get_accounts`) for recurring credit card payments, savings sweeps, or e-wallet top-ups so future imports never skew spending.
3. **Protect closed periods with `effective_date`:** When adding a rule after prior months are reconciled, pass `effective_date` (YYYY-MM-DD) so `apply_rule` does not retroactively alter already-closed months unless the user explicitly wants historical reclassification.
4. **Always inspect `preview_rule` before `create_rule` → `apply_rule`:** Show the user `match_count` and any already-categorized rows in the sample that would be overwritten before activating.

## Bills, Subscriptions & Installments
1. **Start from `get_bill_audit` (not just `get_bills`):** `get_bill_audit` already computes `long_overdue`, `possible_duplicates`, `price_changes`, `upcoming_renewals`, and `undeclared_candidates` (recurring charges worth promoting to bills).
2. **Check ledger freshness before calling overdue bills unpaid:** If `long_overdue` shows bills several cycles behind, verify the underlying account's latest transaction date (`sure-checkup`) — the account may simply need a backfill rather than a bill payment.
3. **Use `bank_reference` for noisy bank labels:** When creating a bill whose bank payment note contains a stable contract/customer token (≥ 3 chars), set `bank_reference` so future payments auto-match even when amounts or dates fluctuate.
4. **Never model internal transfers as bills:** Credit card repayments and own-account transfers belong to `match_transfer` / `set_as_transfer_or_payment`, not `create_bill`.
