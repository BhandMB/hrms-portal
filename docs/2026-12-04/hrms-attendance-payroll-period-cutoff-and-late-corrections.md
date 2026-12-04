# Attendance payroll cutoff and late corrections

## Goal
Define how attendance changes are handled when a payroll period is being reviewed or has already closed.

## Period states
Use explicit OPEN, REVIEW, LOCKED, and CLOSED states. Define who may move a period between states and which attendance actions remain available at each stage.

## Late correction workflow
A correction submitted after lock should create a pending adjustment linked to the original attendance event and payroll period. Do not silently rewrite a finalized payroll snapshot. Approved late corrections should flow into a documented adjustment or next-period process.

## Reconciliation
Compare approved attendance totals with the payroll snapshot before approval. Surface unresolved corrections and missing punches as review items.

## Acceptance checks
- Locked periods reject ordinary attendance edits.
- Late corrections retain original event evidence.
- Payroll reviewers can identify unresolved attendance items.
- Approved corrections create a traceable adjustment.
- Re-running reconciliation does not duplicate adjustment entries.
