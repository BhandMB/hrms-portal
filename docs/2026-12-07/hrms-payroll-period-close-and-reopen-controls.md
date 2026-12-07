# Payroll period close and reopen controls

## Lifecycle
A payroll period progresses through configured states such as OPEN, REVIEW, CLOSED, and POSTED. State transitions must be explicit, authorized, and auditable.

## Close requirements
Before close, validate employee coverage, attendance cutoffs, approved leave, pending corrections, and payroll calculation status. Report blockers rather than silently excluding incomplete records.

## Reopen policy
Reopening a closed period requires elevated permission, a reason, and an audit event. Reopening must not mutate an already posted payroll ledger; posted corrections use adjustment or reversal entries.

## Concurrency
Prevent a close operation from racing with a new attendance correction or payroll run. Use transactional state checks and a stable period version.

## Acceptance checks
Test close with unresolved items, duplicate close requests, unauthorized reopen, reopen after posting, and corrections submitted at the cutoff boundary.