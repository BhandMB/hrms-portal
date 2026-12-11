# HRMS leave request overlap and balance concurrency

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Specify leave validation for date-range overlap, half-day boundaries, holidays, cancellation, and concurrent requests. Explain how to prevent two simultaneous approvals from overspending a balance using database transactions or locking, and define tests for race conditions and timezone boundaries.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
