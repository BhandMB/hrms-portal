# HRMS shift assignment effective dating and overlap

## Assignment rules
Store shift assignments with effective start and end dates and define whether end dates are inclusive. Prevent overlapping active assignments for the same employee unless the scheduling model explicitly supports split shifts. Define timezone and overnight-shift semantics.

## Change handling
A future-dated change should not rewrite historical attendance. A retroactive change requires an authorized correction with an audit reason and a clear impact assessment for payroll. Resolve assignment selection deterministically when shifts cross midnight or daylight-saving boundaries.

## Tests
Cover adjacent assignments, overlapping periods, open-ended assignments, future changes, retroactive corrections, overnight work, and timezone transitions. Verify attendance and payroll use the intended effective assignment.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
