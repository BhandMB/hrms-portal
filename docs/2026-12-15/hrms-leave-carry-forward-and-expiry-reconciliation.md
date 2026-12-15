# Leave Carry-Forward and Expiry Reconciliation

## Purpose
Specify a repeatable process for carrying unused leave balances into a new leave year and expiring balances according to policy.

## Policy inputs
For each leave type, version the carry-forward cap, eligible employee groups, expiry date, rounding rule, and treatment of pending requests. Store the policy version used for each calculation.

## Reconciliation workflow
1. Freeze the source-period balance snapshot.
2. Calculate eligible unused balance using approved transactions only.
3. Apply cap and expiry rules in a deterministic order.
4. Write carry-forward and expiry ledger entries with source references.
5. Compare opening balance, earned leave, usage, adjustments, carry-forward, expiry, and closing balance.
6. Route variances above the configured tolerance to HR review.

## Controls
Do not overwrite balances directly. Use append-only adjustment entries with reason and approver. Re-running the same period should not duplicate ledger entries; use a stable calculation key and idempotency control.

## Acceptance criteria
- Every closing balance can be reconstructed from ledger entries.
- Policy changes do not retroactively alter already finalized periods without an approved adjustment.
- Pending leave requests are handled according to a documented rule.
- Exceptions are visible in a reconciliation report before period sign-off.