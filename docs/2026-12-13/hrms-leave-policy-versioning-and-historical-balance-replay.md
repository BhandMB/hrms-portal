# HRMS leave policy versioning and historical balance replay

**Date:** 2026-12-13  
**Document type:** Engineering design and review note

## Objective

Design versioned leave policies with effective dates, accrual rules, carry-forward, expiry, and adjustment events. Explain how historical balances can be reproduced without silently applying today's policy to prior periods. Include migration and reconciliation checks.

## Review checklist

- [ ] Confirm the proposal against the current repository structure and implemented behavior.
- [ ] Identify security, privacy, data-integrity, and operational failure modes.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Document observability and recovery expectations where relevant.
- [ ] Update implementation status only after code and tests provide evidence.

## Scope note

This document is design guidance. It does not claim that the described capability is already implemented, tested, or deployed.
