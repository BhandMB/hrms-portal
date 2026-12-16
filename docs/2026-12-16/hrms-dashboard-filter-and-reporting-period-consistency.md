# Dashboard Filter and Reporting Period Consistency

## Purpose

Specify rules for keeping HRMS dashboard cards, charts, and tabular reports consistent when users change date ranges or organizational filters. This is a design and QA reference, not a claim that the behaviour is already implemented.

## Shared filter contract

Dashboard components should derive their results from one normalized filter model:

- reporting period start and end dates;
- optional department identifier;
- optional employment status;
- an explicitly documented timezone.

The API should validate that the start date is not after the end date and should reject unknown or unauthorized department identifiers.

## Metric definitions

Each metric needs a written definition before it is displayed. For example:

- **Active employees:** employees whose effective employment period overlaps the selected reporting date.
- **New joiners:** employees whose joining date falls within the selected period.
- **Departures:** employees whose separation date falls within the selected period.
- **Attendance summary:** attendance records whose business date falls within the selected period.

Do not mix current-state totals with period-based totals without labelling the distinction.

## Consistency requirements

1. Cards, charts, and downloadable reports must use the same normalized filters.
2. All date boundaries should have a documented inclusive/exclusive convention.
3. Department filtering should use stable identifiers, not display names.
4. Empty results should render as zero or an explicit empty state, not stale values from a previous request.
5. A failed request must not leave a mixture of old and new metrics on screen.
6. Refreshing or sharing a dashboard URL should preserve supported filter values.

## API and implementation guidance

- Prefer a shared filter DTO and validation rules.
- Keep date conversion and timezone handling in one service boundary.
- Use parameterized database queries.
- Avoid separate, subtly different date logic in each dashboard widget.
- Return the applied filter range with the response so clients can label the result accurately.

## QA scenarios

- Same filter produces matching totals across cards and report export.
- Start date equal to end date behaves according to the documented boundary rule.
- Reversed dates are rejected with a useful validation error.
- A department with no matching records shows a clear empty state.
- Switching departments does not briefly display stale values as current.
- Users without access to a department cannot retrieve its metrics by changing request parameters.

## Review checklist

Confirm the actual schema, dashboard endpoints, authorization rules, timezone policy, and export implementation before turning this guidance into code-level acceptance criteria.
