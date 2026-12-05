# Leave overlap and balance ledger rules

## Validation
Reject overlapping active requests for the same employee and leave category unless an explicitly configured policy permits them. Define whether date ranges are inclusive and how weekends, holidays, half-days, and time zones are treated.

## Balance model
Represent balance changes as ledger entries: accrual, reservation, approval consumption, cancellation release, expiry, and administrative correction. Do not rely only on a mutable balance field as the source of truth.

## Request lifecycle
Draft → submitted → approved/rejected/cancelled. Approval must re-check balance and overlap within a transaction to handle concurrent requests. A cancellation after approval creates a compensating ledger entry rather than deleting history.

## Audit and authorization
Employees may manage only their own requests. Managers may act only within their assigned reporting scope. Administrative adjustments require a reason and actor identity.

## Test matrix
Cover adjacent dates, same-day overlap, leap day, holiday calendars, concurrent submissions, cancellation after approval, insufficient balance, and manager scope violations.