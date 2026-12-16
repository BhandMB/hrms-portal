# Payroll Period Reopen and Adjustment Approval

## Purpose
Define a controlled path for correcting payroll after a period has been finalized.

## Reopen criteria
A finalized period should remain immutable by default. Reopening requires an authorized request, a reason, supporting evidence, and approval from a separate reviewer. Prefer a supplemental adjustment in the next open period when policy permits.

## Workflow
1. Identify the affected period and impacted employees.
2. Calculate the proposed difference against the finalized snapshot.
3. Show a before/after preview and downstream payment impact.
4. Obtain required approval.
5. Record the adjustment as a new ledger event.
6. Reconcile the revised payable amount and retain the original finalized snapshot.

## Controls
Use idempotency keys for adjustment submissions. Prevent the same adjustment from being applied twice. Restrict access to payroll data and mask bank and tax identifiers in review screens.

## Acceptance criteria
- Finalized payroll is never silently overwritten.
- Reopen and adjustment actions are separately auditable.
- Requester and approver separation is enforced where required.
- Reports show original, adjustment, and resulting totals.