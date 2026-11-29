# Payroll adjustment and reversal approval workflow

## Purpose
Correct finalized payroll outcomes without silently rewriting the original approved run.

## Request data
Capture payroll period, employee, original transaction reference, adjustment amount/type, reason, requester, and supporting evidence reference. Validate that the requested correction does not exceed policy limits.

## Approval
Separate request, review, and execution permissions where required. Prevent self-approval and duplicate processing. Revalidate the source payroll state at approval time because it may have changed since submission.

## Posting
Create a linked adjustment or reversal entry and preserve the original payroll snapshot. Use idempotency protection so retries cannot post the same correction twice.

## Tests
Unauthorized request, self-approval, stale source run, duplicate approval, partial reversal boundary, and reconciliation of adjusted totals.
