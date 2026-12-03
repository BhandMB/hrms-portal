# Payroll run snapshot and recalculation policy

## Purpose
Ensure a payroll run remains explainable after employee, attendance, or compensation data changes.

## Snapshot boundary
At payroll calculation time, capture effective employee compensation inputs, approved attendance totals, applicable leave adjustments, pay period, currency, and calculation-rule version. The snapshot should reference source record IDs and effective dates rather than relying on mutable current values.

## Recalculation
A recalculation creates a new run version linked to the previous version. It must not silently overwrite an approved or paid run. Require a reason, actor, timestamp, and approval according to the configured separation-of-duties policy.

## Monetary rules
Use decimal arithmetic with an explicit currency scale and rounding mode. Define whether rounding occurs per earning component or only at the final net-pay step. Avoid binary floating-point for money.

## State model
Suggested states: DRAFT, CALCULATED, REVIEWED, APPROVED, PAID, and VOIDED. Enforce legal transitions in the service layer and persist transition evidence.

## Acceptance checks
- Changing an employee's salary after calculation does not mutate an existing snapshot.
- A recalculation records the rule version and reason.
- An approved run cannot be edited in place.
- Totals reconcile from component lines to gross, deductions, and net pay.
- Repeated calculation requests with the same run key do not duplicate payroll runs.

## Operational note
Restrict payroll exports and log who generated each export, for which period, and under which permission.
