# Attendance Regularization Cutoff and Evidence Review

> Proposed design and review guidance. This document does not claim the capability is already implemented.

## Purpose

Provide a focused review baseline for attendance regularization.

## Recommended rules

- Define submission deadlines and permitted exceptions for attendance corrections.
- Require a reason and appropriate supporting evidence category for each correction request.
- Separate employee submission, manager decision, and payroll-impacting finalization states.
- Retain original punch data and link approved adjustments to the source attendance date.

## Review workflow

1. Inspect current source code, persistence models, and API or UI contracts before changing behavior.
2. Identify the responsible service and all authorization boundaries.
3. Document normal, boundary, invalid-input, retry, and unauthorized scenarios.
4. Define audit, reconciliation, and rollback expectations for persisted changes.
5. Add focused automated tests and update documentation after implementation is verified.

## Acceptance checklist

- [ ] Business rules and state transitions are explicit.
- [ ] Validation and authorization are enforced server-side where applicable.
- [ ] Repeated requests cannot create duplicate or inconsistent records.
- [ ] Audit evidence supports review without exposing secrets or unnecessary personal data.
- [ ] Boundary and failure cases have focused test coverage.
- [ ] Documentation distinguishes proposed behavior from verified implementation.

## Verification evidence

For a completed change, record relevant test names, representative scenarios, and concise manual verification steps. Until then, use this document as a proposal and review checklist only.
