# Leave Accrual Effective Dates and Balance Ledger

> Design and review guidance. This document describes recommended behavior and acceptance criteria; it does not claim that the capability is already implemented.

## Purpose

This note captures a focused review area for HRMS leave balances. Use it when planning changes, reviewing a pull request, or preparing a reproducible demonstration.

## Recommended rules

- Define accrual frequency, eligibility start date, proration, carry-forward, and expiry as versioned policy inputs.
- Represent grants, usage, reversals, and adjustments as ledger entries instead of relying only on a mutable balance field.
- Make recalculation repeatable and idempotent for a given employee, policy version, and accrual period.
- Provide a reconciliation report for negative balances, expired credits, and unexplained differences.

## Review workflow

1. Confirm the current behavior from the source code, API contract, and existing tests before changing anything.
2. Identify the responsible controller, service, persistence model, and authorization boundary.
3. Document normal, boundary, invalid-input, retry, and unauthorized scenarios.
4. Implement the smallest coherent change and update API or user-facing documentation where behavior changes.
5. Add focused automated tests for the rules above and run the relevant build and test suite.

## Acceptance checklist

- [ ] Business rules and state transitions are explicit and consistent.
- [ ] Validation occurs at the application boundary and is repeated where integrity requires it.
- [ ] Authorization is enforced server-side for every protected operation.
- [ ] Failure and retry behavior cannot create duplicate or partially committed records.
- [ ] Audit information is sufficient for review without exposing secrets or unnecessary personal data.
- [ ] Documentation and examples match verified implementation behavior.

## Operational considerations

Review migration and backward-compatibility impact before changing persisted data or response contracts. Prefer observable, reversible changes and record any unresolved assumptions as follow-up work.

## Verification evidence

For a completed implementation, attach the relevant test names, sample request/response, and a concise manual verification note. Until that evidence exists, treat this document as a proposal and review checklist only.
