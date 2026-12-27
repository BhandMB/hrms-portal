# Attendance Shift Assignment and Effective-Date Review

## Purpose
Describe how shift assignments should be reviewed when an employee changes schedules. This is guidance and does not claim shift scheduling is implemented.

## Assignment requirements
A shift definition should identify its timezone, start and end boundaries, break rules, and applicable workdays. Assignments should have effective dates and should not overlap ambiguously.

## Change controls
Validate that the employee and shift are active. Preserve prior assignments for historical attendance interpretation. For a shift change that crosses an attendance period, define which assignment governs each work date. Require authorized approval for retrospective changes.

## QA scenarios
Test overnight shifts, daylight-saving transitions where applicable, future-dated changes, overlapping assignments, employee transfers, and missing shift configuration. Confirm that historical attendance is not reinterpreted silently after a schedule update.