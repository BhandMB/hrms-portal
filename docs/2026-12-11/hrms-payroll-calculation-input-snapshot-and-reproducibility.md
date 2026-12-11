# HRMS payroll calculation input snapshot and reproducibility

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Describe how payroll runs should snapshot approved attendance, leave, salary components, effective dates, and policy versions. Define deterministic calculation inputs, rounding rules, recalculation controls, approval checkpoints, and reconciliation evidence. Clearly separate calculation previews from posted payroll.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
