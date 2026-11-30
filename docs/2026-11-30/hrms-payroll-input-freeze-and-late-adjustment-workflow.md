# Payroll Input Freeze and Late Adjustment Workflow

## Purpose

Define a controlled boundary between payroll preparation and approved payroll output. This is a workflow proposal and must be reconciled with actual payroll implementation and local statutory requirements.

## Period lifecycle

A payroll period may move through configured states such as DRAFT, INPUT_REVIEW, FROZEN, CALCULATED, APPROVED, and CLOSED. Define allowed transitions and the roles authorized to perform them. A closed period must not be silently reopened.

## Freeze boundary

At freeze time, capture the approved inputs or stable version references for attendance, leave, employee status, compensation, and applicable deductions. Record the cutoff timestamp and period identifier. Changes made after the freeze must not silently alter the frozen calculation.

## Late adjustments

1. Submit a late adjustment with reason, source evidence, affected employee, and period.
2. Validate the requester's authority and required approval level.
3. Calculate the impact against the frozen result.
4. Show before/after values and downstream effects.
5. Approve and post the adjustment as a separate auditable entry.
6. Preserve the original payroll result and adjustment history.

## Separation of duties

Where practical, the requester, approver, and payroll poster should be distinct roles. Define an exception path for small teams and record the justification.

## Reconciliation and verification

- Change attendance after freeze; verify the frozen payroll is unchanged.
- Submit an adjustment without evidence; verify it is blocked or routed for review.
- Attempt self-approval; verify policy enforcement.
- Recalculate an approved period; verify versioning and approval requirements.
- Reconcile gross pay, deductions, net pay, and adjustment totals.

## Acceptance criteria

Period states, freeze semantics, adjustment permissions, approval thresholds, and reconciliation rules are documented. Tests cover state transitions, concurrent changes, duplicate adjustment submissions, and audit completeness.
