# Leave Request Overlap and Holiday Calendar Validation

## Purpose

Define validation for leave requests that cross weekends, holidays, shifts, or existing requests.

## Calendar model

Specify the employee's assigned work calendar, timezone, weekly rest days, public holidays, and shift schedule. Do not assume every employee follows the same Monday-to-Friday calendar.

## Overlap rules

Define whether partial-day leave is supported and how overlapping approved, pending, cancelled, or rejected requests are treated. Validate overlaps transactionally so concurrent submissions cannot both reserve the same leave interval unintentionally.

## Duration calculation

Document inclusive/exclusive date boundaries, half-day representation, shift crossing midnight, and treatment of non-working days. Keep calculation rules consistent between request preview, approval, balance deduction, and payroll integration.

## Verification scenarios

- Request leave spanning a weekend and public holiday.
- Submit overlapping requests concurrently.
- Request a partial day on a scheduled shift.
- Change an employee calendar after a request is submitted.
- Cancel an approved request and verify the balance ledger is reversed once.

## Acceptance criteria

Calendar ownership, overlap semantics, duration calculation, and concurrency controls are explicit. Tests cover timezone, holidays, partial days, and repeated submissions.
