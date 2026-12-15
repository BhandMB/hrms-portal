# Attendance Missed-Punch Correction and Approval

## Workflow
An employee may request correction when a clock-in or clock-out event is missing or incorrect. The system should preserve original evidence and record the correction separately.

## Request fields
Capture affected work date, requested time, punch type, reason, and supporting reference when policy permits. Validate that the requested time is plausible for the assigned shift and does not create an impossible sequence.

## Approval
Route the request to the designated manager or attendance administrator. The requester must not approve their own correction. Escalate overdue requests according to policy and show pending status clearly.

## Ledger and calculation
Store original punches as immutable source events. Represent approved corrections as adjustment events linked to the request and approver. Recalculate daily totals and overtime from the effective event stream, while retaining the original and corrected views.

## Edge cases
Document overnight shifts, grace periods, public holidays, timezone boundaries, duplicate submissions, and corrections after payroll close. Post-close changes should create a controlled adjustment rather than silently rewriting a finalized payroll input.

## Acceptance criteria
- Every correction has a reason and decision trail.
- Rejected requests leave original attendance unchanged.
- Duplicate submissions are idempotent.
- Approved changes are traceable into attendance summaries and payroll reconciliation.