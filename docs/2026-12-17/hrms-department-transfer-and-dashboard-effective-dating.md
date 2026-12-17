# Department Transfer and Dashboard Effective Dating

## Purpose

Specify how department transfers affect historical and current reporting. Store transfer effective dates and preserve prior assignments so historical reports attribute employees to the correct department for the selected date. Define how same-day transfers, backdated corrections, and overlapping assignments are handled. Dashboard totals should use the same effective-date logic as exports and employee history. Access checks must evaluate the caller's permitted organizational scope for the requested period. Acceptance tests should compare current headcount with historical snapshots, include transfers on period boundaries, and verify that unauthorized departments cannot be queried.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
