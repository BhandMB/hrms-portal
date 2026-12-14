# HRMS Dashboard Empty State and Metric Reconciliation

**Date:** 2026-12-14  
**Document type:** Engineering design and review note

## Objective

Define predictable dashboard behavior when source data is missing, delayed, filtered, or inconsistent, and establish a repeatable way to reconcile displayed metrics with their underlying records.

## Proposed rules

- Distinguish a legitimate zero from unavailable, stale, or failed data.
- Give each metric a documented definition, source, filter scope, and effective-date rule.
- Apply the same authorization scope to dashboard aggregates as to the underlying records.
- Show an explicit empty state when no matching records exist; do not substitute fabricated sample values.
- Identify stale results with a last-refreshed timestamp where appropriate.
- Keep independent metric failures visible without presenting a partially loaded dashboard as fully current.

## Validation and tests

- Compare dashboard totals with database queries using the same filters and date boundaries.
- Test empty datasets, newly created records, inactive records, and records outside the user's scope.
- Verify that a failed metric request is distinguishable from a value of zero.
- Confirm that cached aggregates are invalidated after relevant mutations.
- Check that users cannot infer restricted employee or payroll information from aggregate endpoints.

## Scope note

This is design guidance. It does not claim that these dashboard controls are already implemented or deployed.
