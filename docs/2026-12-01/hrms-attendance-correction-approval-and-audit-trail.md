# Attendance Correction Approval and Audit Trail

## Purpose

Define a controlled process for correcting attendance records while preserving the original evidence and approval history.

## Request details

A correction request should identify the employee, affected date or shift, current recorded values, requested values, reason code, supporting evidence reference, requester, and submission timestamp.

## Approval workflow

Define who may request, review, approve, reject, or post a correction. Where feasible, prevent a requester from approving their own request. Manager scope and HR override permissions must be explicit.

## Record integrity

Do not overwrite the original attendance event without trace. Store the correction as an auditable event or versioned change with effective date, actor, reason, and approval reference. Repeated submission of the same request should not post duplicate corrections.

## Payroll interaction

Document whether a correction affects an open payroll period, a frozen period, or a closed period. Changes after payroll freeze should follow the late-adjustment workflow and must not silently recalculate approved payroll.

## Verification scenarios

- Employee requests a correction outside their own scope.
- Requester attempts self-approval.
- Duplicate correction is submitted concurrently.
- Approved correction changes a frozen payroll input.
- Rejected correction remains visible to authorized reviewers with its reason.
- Audit history preserves both original and corrected values.

## Acceptance criteria

The state machine, role permissions, evidence requirements, payroll interaction, and audit fields are documented. Tests cover duplicate requests, authorization, approval separation, and period boundaries.
