# Leave calendar timezone and daylight-saving boundaries

## Purpose
Provide a consistent model for leave dates and calendar rendering. This is a proposed design checklist.

## Date model
Leave is usually a calendar-date concept rather than a timestamp. Persist start and end dates as date-only values where possible. Avoid converting a leave date through a server timezone in a way that shifts it to the previous or next day.

## Calendar behavior
- Establish the organization's authoritative holiday calendar and timezone.
- Define inclusive versus exclusive end-date semantics.
- Handle half-day leave with an explicit period value rather than inferred clock times.
- Keep display formatting separate from stored values.
- Document how cross-location employees inherit calendars.

## Acceptance scenarios
Test month and year boundaries, leap days, users in different timezones, daylight-saving transitions, weekends, holidays, and half-day combinations.

## API review
Ensure request and response formats state whether fields are date-only or timestamp values. Reject invalid ranges and ambiguous date-time strings.

## Decisions
Confirm organization timezone policy, location-based holiday rules, and whether historical leave records retain the calendar version used at approval.