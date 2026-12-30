# Leave Encashment Eligibility and Approval Checklist

> Review guidance and proposed acceptance criteria. This document does not claim that the capability is implemented.

## Purpose

This guide identifies design and verification considerations for HRMS leave encashment.

## Recommended rules

- Define eligible leave categories, minimum balance, service conditions, and applicable policy version.
- Calculate eligible units from a consistent balance snapshot and document rounding rules.
- Require approval before creating a payroll-facing encashment instruction.
- Prevent duplicate encashment for the same employee and leave period through idempotent processing.

## Review steps

1. Inspect the current source, data model, API contract, and existing tests before proposing a change.
2. Identify the responsible service and all authorization boundaries.
3. Document normal, boundary, invalid-input, retry, and unauthorized scenarios.
4. Define transaction and audit behavior before changing persisted state.
5. Add focused tests and update user or API documentation when implementation is completed.

## Acceptance checklist

- [ ] Rules and state transitions are explicit and versioned where policy can change.
- [ ] Validation is performed server-side and protects data integrity.
- [ ] Access is restricted by role and record ownership where applicable.
- [ ] Retries cannot create duplicate or partially committed operations.
- [ ] Audit records support review without exposing secrets or unnecessary personal data.
- [ ] Documentation accurately distinguishes planned behavior from verified implementation.

## Verification evidence

A completed change should include relevant automated test names, representative request/response examples, and a short manual verification note. Until that evidence is available, treat this document as a review proposal only.
