# Payroll payslip correction and superseded-version controls

## Purpose
Define a review process for correcting an issued payslip. This is a proposed workflow, not a claim that payroll correction is implemented.

## Correction principles
Never silently overwrite an issued payslip. Record the original period, correction reason, initiator, approver, and resulting version. Distinguish a corrected payslip from a new payroll run.

## Suggested workflow
1. Identify the affected employee and payroll period.
2. Compare source inputs and calculated components.
3. Require authorized review of the proposed difference.
4. Generate a new version with a clear supersedes reference.
5. Preserve the prior version for authorized audit access.
6. Notify the employee without exposing other employees' payroll data.

## Validation
Reconcile gross pay, deductions, net pay, and rounding. Ensure the correction does not duplicate payment or reverse an unrelated transaction.

## Test scenarios
Test no-op corrections, negative adjustments, multiple corrections, rejected approvals, and downloads of superseded versions.

## Decisions
Confirm statutory retention, employee notification wording, and approval separation of duties.