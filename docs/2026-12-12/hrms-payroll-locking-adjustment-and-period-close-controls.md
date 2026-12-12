# HRMS payroll locking adjustment and period close controls

**Date:** 2026-12-12  
**Document type:** Engineering design and review note

## Objective

Specify payroll period states, locking rules, adjustment authorization, maker-checker approval, reopening criteria, and immutable posted results. Explain reconciliation evidence, idempotent posting, and tests for duplicate adjustments and unauthorized period reopening.

## Engineering review checklist

- [ ] Validate assumptions against the repository's actual implementation and data model.
- [ ] Identify security, privacy, authorization, and operational failure modes.
- [ ] Define automated tests for expected, boundary, concurrent, and unauthorized behavior.
- [ ] Document observability, recovery, and rollback expectations where relevant.
- [ ] Keep implementation status explicit; do not describe a proposal as an existing feature.

## Scope and status

This file records design guidance for future implementation and review. It does not claim that the described controls or capabilities are currently implemented or deployed.
