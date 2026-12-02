# Payroll Recalculation Versioning and Approval Evidence

## Purpose

Define how recalculations are represented after payroll inputs or rules change, preserving approved historical results.

## Version model

Each calculation should identify the payroll period, input snapshot, rules version, calculation version, and creation timestamp. An approved version must remain immutable; a recalculation creates a new candidate version.

## Approval workflow

Display the difference between the currently approved result and the proposed recalculation. Require the configured reviewer to approve or reject the new version. Separate calculation, approval, and posting permissions where practical.

## Posting and reconciliation

Only one version should be designated as the active approved result for a period under the defined policy. Reconcile employee totals, deductions, adjustments, and ledger postings before close. Repeated posting requests must not duplicate financial entries.

## Verification scenarios

Change an input after approval, run a recalculation, reject it, approve an alternative, and retry posting. Verify historical versions and audit evidence remain available.

## Acceptance criteria

Version lineage, immutable approvals, posting idempotency, and reconciliation rules are documented and covered by integration tests.
