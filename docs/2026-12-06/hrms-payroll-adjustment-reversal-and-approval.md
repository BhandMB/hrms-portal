# Payroll adjustment, reversal, and approval workflow

## Purpose
Correct payroll errors without silently changing a previously approved or posted payroll run.

## Adjustment model
An adjustment references the original employee, pay period, payroll run, affected component, amount, currency, reason, and supporting evidence. It must identify whether it is a positive correction, deduction, or reversal.

## Workflow
Draft → submitted → reviewed → approved → posted. The requester must not approve their own adjustment. Approval revalidates the source run and prevents duplicate posting.

## Reversal
A reversal creates a compensating entry linked to the original transaction. It does not delete the original payroll evidence. Reversal permissions and approval thresholds should be explicit.

## Verification
Test duplicate submissions, approval by requester, adjustment after period close, reversal of a posted item, currency rounding, and audit linkage.