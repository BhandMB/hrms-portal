# Attendance correction approval and evidence

## Goal
Make attendance corrections traceable and prevent direct edits from erasing the original punch history.

## Proposed model
Keep raw clock events immutable. Represent a correction as a separate record containing the affected employee and work date, proposed corrected time or status, reason code, free-text explanation where required, requester, reviewer, and timestamps.

## Approval controls
A requester should not approve their own correction where separation of duties applies. Reviewers should see the original event, proposed change, shift context, and any overlap or overtime impact. Approval creates an effective attendance projection while preserving original evidence.

## Edge cases
Define behavior for overnight shifts, missing punches, duplicate device events, timezone conversion, daylight-saving changes, public holidays, and corrections submitted after payroll close. Calculations should use the employee's assigned work timezone and a documented shift-day boundary.

## Acceptance checks
- Raw attendance events remain unchanged after approval.
- Rejected corrections do not affect payable attendance totals.
- Self-approval is blocked when policy prohibits it.
- An approved correction is visible in audit history.
- A correction affecting a closed payroll period triggers the documented adjustment workflow.

## Privacy
Limit access to location or device metadata. Do not expose device identifiers in general employee-facing attendance screens unless required.
