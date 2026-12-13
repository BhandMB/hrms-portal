# HRMS attendance shift boundaries and daylight saving policy

**Date:** 2026-12-13  
**Document type:** Engineering design and review note

## Objective

Specify attendance calculations for overnight shifts, grace periods, breaks, timezone conversion, daylight-saving transitions, and local calendar dates. Define storage conventions and deterministic test cases around midnight, month boundaries, and ambiguous or nonexistent local times.

## Review checklist

- [ ] Confirm the proposal against the current repository structure and implemented behavior.
- [ ] Identify security, privacy, data-integrity, and operational failure modes.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Document observability and recovery expectations where relevant.
- [ ] Update implementation status only after code and tests provide evidence.

## Scope note

This document is design guidance. It does not claim that the described capability is already implemented, tested, or deployed.
