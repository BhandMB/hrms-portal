# Attendance Shift, Timezone, and Daylight-Saving Boundaries

## Purpose

Prevent attendance duration errors for overnight shifts, timezone changes, and daylight-saving transitions.

## Time representation

Store event instants using an unambiguous timestamp standard and retain the applicable employee or worksite timezone for calendar interpretation. Do not infer local dates from server timezone.

## Shift rules

Define shift start and end, grace periods, breaks, cross-midnight attribution, and which work date owns an overnight shift. Document behavior when an employee changes worksite or timezone.

## Daylight-saving handling

Where applicable, specify how nonexistent and repeated local times are resolved. Distinguish elapsed duration from wall-clock duration and apply the approved payroll policy consistently.

## Verification scenarios

Test shifts crossing midnight, timezone changes, spring-forward gaps, fall-back repeated times, and events arriving late. Compare attendance totals with approved timesheet and payroll calculations.

## Acceptance criteria

Timezone ownership, shift attribution, ambiguous-time handling, and duration rules are explicit. Tests cover boundary instants and regional timezone changes.
