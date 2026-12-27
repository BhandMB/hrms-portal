# Leave Overlap, Half-Day, and Working Calendar Rules

## Purpose
Set clear rules for leave requests that overlap existing requests, non-working days, or partial days. This is a proposed policy and QA reference, not evidence that these rules are implemented.

## Validation
- Reject overlapping active requests unless the policy explicitly supports an amendment workflow.
- Define whether weekends and holidays consume leave balance.
- Define supported half-day values and whether a half-day can be combined with full-day ranges.
- Calculate duration using the employee's applicable work calendar.
- Apply a documented timezone and date-boundary rule.

## Edge cases
Test requests spanning weekends, public holidays, policy changes, half-day start or end dates, adjacent requests, and cancellation followed by resubmission. Ensure balance calculations are derived consistently from approved leave transactions.

## Acceptance
The displayed duration, stored request duration, and balance deduction agree. Validation errors identify the conflicting dates without disclosing another employee's leave details.