# Payroll separation of duties and approval matrix

## Objective
Prevent one user from controlling every sensitive step in a payroll cycle.

## Proposed responsibilities
Separate payroll preparation, calculation review, approval, payment-file generation, and reconciliation. Define which roles may perform each action and whether a second approver is required above configured thresholds.

## Enforcement
Validate permissions in backend services for every state transition and export. Hiding a button is not authorization. Prevent self-approval where policy requires independent review, and record any emergency override with reason and elevated audit detail.

## Evidence
Persist run ID, pay period, actor, action, timestamp, approval decision, and reference to the calculation snapshot. Do not store bank credentials or full payment secrets in audit records.

## Acceptance checks
- A preparer cannot approve their own run when separation is required.
- An unapproved run cannot generate a payment file.
- Rejected runs cannot be marked paid.
- Overrides require explicit authorization and a reason.
- The approval history is immutable through ordinary application APIs.
