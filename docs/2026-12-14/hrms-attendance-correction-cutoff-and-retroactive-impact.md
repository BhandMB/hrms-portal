# HRMS attendance correction cutoff and retroactive impact

**Date:** 2026-12-14  
**Document type:** Engineering design and review note

## Objective

Document attendance correction windows, approval requirements, payroll cutoff behavior, and retroactive impact analysis. Explain how late corrections are recorded without silently rewriting closed payroll periods, and include boundary and audit tests.

## Review checklist

- [ ] Verify assumptions against the current repository implementation.
- [ ] Identify security, privacy, correctness, and operational risks.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Record recovery, audit, and observability expectations where applicable.
- [ ] Keep proposed behavior distinct from implemented and verified behavior.

## Scope note

This document is engineering guidance and does not assert that the described capability is already implemented, tested, or deployed.
