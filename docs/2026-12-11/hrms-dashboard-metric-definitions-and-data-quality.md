# HRMS dashboard metric definitions and data quality

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Create a metric dictionary for headcount, active employees, departments, pending leave, attendance, and payroll summaries. Define inclusion rules, effective-date semantics, source tables, refresh expectations, and reconciliation queries. Warn against mixing historical and current snapshots or counting soft-deleted records.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
