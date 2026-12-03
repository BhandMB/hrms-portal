# Leave balance ledger and reconciliation

## Purpose
Provide an explainable leave balance that can be reconstructed from dated transactions.

## Ledger approach
Represent grants, accruals, approved usage, cancellations, expiry, carry-forward, and manual adjustments as separate signed ledger entries. Do not treat a mutable balance column as the only source of truth. Each entry should identify leave type, employee, effective date, source request or policy, actor, and reason where applicable.

## Invariants
- Approved leave usage cannot exceed the available balance unless policy explicitly permits it.
- Cancellation reverses the original usage with a linked reversal entry.
- Reprocessing an accrual period must be idempotent.
- Manual adjustments require a reason and appropriate approval.
- A closed period is corrected through compensating entries, not silent historical edits.

## Reconciliation
A scheduled or administrative reconciliation should compare the projected balance with the sum of ledger entries, identify missing or duplicate accruals, and report discrepancies without automatically changing balances. Resolution should create a traceable adjustment.

## Acceptance checks
Test accrual boundaries, carry-forward caps, negative-balance policy, cancellation after payroll close, employee transfer, and leap-year/date boundaries. Verify concurrent leave approvals cannot overspend the same balance.

## Employee display
Show available, pending, and booked amounts separately. Explain the effective date and policy basis for any balance adjustment.
