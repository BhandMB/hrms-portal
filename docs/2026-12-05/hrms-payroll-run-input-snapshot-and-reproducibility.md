# Payroll input snapshot and reproducibility

## Goal
A payroll run must be explainable and reproducible even when attendance, salary, or leave data changes later.

## Snapshot contents
At calculation time, capture the employee set, salary components, effective-dated compensation, approved attendance totals, payable leave adjustments, applicable policy version, tax/configuration version, and calculation timestamp.

## Lifecycle
Draft → calculated → reviewed → approved → posted. Recalculation creates a new version and must not overwrite an approved or posted result. Changes after approval require a controlled adjustment or reversal workflow.

## Controls
Separate calculation from approval and posting. Enforce period boundaries, currency precision, and deterministic rounding rules. Prevent duplicate posting with a unique run/period idempotency key.

## Evidence
Store the input snapshot reference, calculation version, reviewer, approver, timestamps, and adjustment links. Restrict payslip access to the employee and authorized payroll roles.

## Acceptance checks
- Re-running the same snapshot and calculation version yields the same totals.
- A policy change does not mutate a historical posted run.
- A second posting attempt cannot duplicate ledger entries.
- Reversal entries reference the original posting.