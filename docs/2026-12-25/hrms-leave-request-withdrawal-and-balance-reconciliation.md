# Leave Request Withdrawal and Balance Reconciliation

## Purpose

Describe expected behavior when an employee withdraws a leave request. This is a design and QA reference, not evidence that the workflow is already implemented in the application.

## State expectations

A request may be withdrawn only while its current status and policy permit withdrawal. A pending request should be distinguishable from an approved request whose leave dates are approaching or have already passed. The system should not silently treat withdrawal as deletion.

## Workflow

1. Authenticate the employee and verify that the request belongs to their employee account.
2. Load the latest request status and applicable leave policy.
3. Reject withdrawal if the request is already rejected, cancelled, or otherwise in a terminal state.
4. For a pending request, record the withdrawal and notify the assigned approver.
5. For an approved request, apply the configured policy for employee withdrawal and any required manager approval.
6. Recalculate the affected leave balance from the authoritative transactions rather than applying an untraceable manual increment.
7. Record the actor, timestamp, reason, previous status, resulting status, and balance adjustment reference.

## Consistency safeguards

- Make repeated withdrawal submissions idempotent.
- Prevent a stale browser session from overwriting a newer approval decision.
- Keep request status and balance-ledger changes consistent.
- Do not restore leave days twice when a request is retried.
- Preserve a traceable adjustment entry for audit and support.

## QA scenarios

| Scenario | Expected result |
| --- | --- |
| Employee withdraws own pending request | Request moves to the configured withdrawn state |
| Employee attempts to withdraw another employee's request | Access is denied |
| Employee retries an already completed withdrawal | No duplicate balance adjustment |
| Manager approves while employee withdrawal is being submitted | One valid state transition wins; conflict is reported |
| Approved leave is withdrawn under a policy requiring approval | Withdrawal remains pending until authorized |
| Balance recalculation detects inconsistent ledger data | Operation is stopped and flagged for review |

## Operational notes

Show a clear confirmation before withdrawal and explain whether manager approval is required. Keep notifications aligned with the committed state so users are not told that a withdrawal succeeded when the transaction failed.
