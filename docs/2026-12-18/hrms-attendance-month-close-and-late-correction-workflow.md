# Attendance Month Close and Late Correction Workflow

## Purpose

Define a controlled attendance month-close process. Before close, surface unresolved missed punches, shift exceptions, and pending approvals. Record the close actor, timestamp, period, and reconciliation summary. After close, do not silently mutate finalized attendance; route corrections through a documented adjustment workflow with authorization and audit history. Ensure payroll consumers can distinguish original values from approved corrections. Test concurrent close attempts, unresolved exceptions, corrections after close, period boundary dates, and report reproducibility.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
