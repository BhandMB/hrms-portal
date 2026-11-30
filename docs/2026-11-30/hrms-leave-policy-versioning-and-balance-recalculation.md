# Leave Policy Versioning and Balance Recalculation

## Purpose

Ensure leave balances remain explainable when policy rules change. This design does not claim that versioned policies or recalculation are currently implemented.

## Policy version model

Each policy version should have an immutable identifier, effective-from date, applicable employee group, accrual rules, carry-forward rules, rounding behavior, and approval metadata. Avoid editing a policy version already used for posted transactions.

## Applying a new version

- Validate the effective date and affected employee population.
- Preview the expected balance impact.
- Obtain approval from the designated policy owner.
- Activate the new version without rewriting prior approved leave transactions.
- Preserve the previous version for historical reconstruction.

## Recalculation rules

Recalculate only the affected period and employee population. Distinguish projected balance from posted balance. A recalculation should be repeatable and should not duplicate accrual ledger entries. If a correction is required, post a compensating adjustment with a reason and approval.

## Employee communication

Explain the policy version and effective date in employee-facing balance details. Do not expose internal reviewer notes or other employees' data.

## Verification scenarios

- A policy change effective next quarter does not alter prior-quarter balances.
- Re-running the same accrual job does not double-credit leave.
- A carry-forward rule change is applied only to eligible employees.
- A policy correction creates a traceable adjustment.
- Historical balances can be reconstructed using the policy version active at the time.

## Acceptance criteria

Policy versions are immutable after use, effective dates are explicit, recalculation is idempotent, and corrections are auditable. Tests cover version boundaries, repeat execution, eligibility, and historical reconstruction.
