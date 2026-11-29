# Attendance shift boundary and midnight calculation

## Problem
Overnight shifts and timezone transitions can produce incorrect work durations when attendance is calculated using calendar dates alone.

## Rules to define
- Store timestamps consistently, preferably as instants, while retaining the relevant workplace timezone.
- Associate each punch with the intended shift or attendance date.
- Define grace periods, overnight rollover, missing punches, and maximum shift duration.
- Define daylight-saving behavior for locations that observe it.
- Prevent duplicate or out-of-order punch events from creating negative or inflated durations.

## Verification
Test shifts crossing midnight, month/year boundaries, daylight-saving transitions where applicable, late punches, missing checkout, duplicate events, and manual corrections. Reconcile calculated duration with the approved timesheet.
