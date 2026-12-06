# Attendance shift boundaries and time-zone policy

## Canonical time handling
Persist event instants consistently and retain the employee or workplace time-zone identifier needed to interpret local shift rules. Do not rely on the server's default time zone.

## Shift calculation
Define how overnight shifts, grace periods, breaks, missing punches, and daylight-saving transitions are handled. A shift belongs to a business date according to the configured workplace policy, not necessarily the UTC calendar date.

## Corrections
Attendance corrections retain original events and record the approver, reason, and corrected interpretation. Payroll cutoff rules determine whether a correction affects the current or next pay period.

## Tests
Cover shifts crossing midnight, time-zone changes, ambiguous/nonexistent local times, daylight-saving transitions, missing punches, and late corrections.