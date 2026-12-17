# Leave Accrual Calendar Boundaries and Rounding

## Purpose

Establish explicit rules for leave accrual across calendar boundaries. Document the accrual frequency, employee eligibility date, proration rules, carry-forward limits, rounding precision, and treatment of unpaid leave. Use a consistent timezone and effective-date convention. Recalculations should be traceable and must not silently rewrite approved historical transactions. Provide examples for mid-month joining, separation during a period, leap years, and policy changes. Before implementation, confirm local policy and the existing leave balance model. QA should compare calculated balances with independently reviewed examples and verify idempotent reruns.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
