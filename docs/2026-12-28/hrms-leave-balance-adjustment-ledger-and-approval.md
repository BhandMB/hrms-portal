# Leave Balance Adjustment Ledger and Approval

## Purpose
Define controls for manual leave balance corrections. This is a proposed control and QA guide, not evidence that a balance-ledger feature exists.

## Adjustment record
Capture employee, leave type, signed adjustment amount, reason code, supporting reference, requester, approver, and effective date. Do not overwrite the original balance without a traceable transaction.

## Approval rules
Separate requester and approver where required. Restrict adjustment permissions by role and define thresholds that require additional approval. Reject adjustments for invalid employee or leave-type references.

## Reconciliation
Calculate the displayed balance from opening balance, accruals, approved leave, carry-forward, expiry, and approved adjustments. Repeated requests must not apply the same adjustment twice.

## QA
Test positive and negative adjustments, boundary values, rejected requests, duplicate submissions, effective dates, and recalculation after policy changes. Preserve a complete history of decisions and balance movements.