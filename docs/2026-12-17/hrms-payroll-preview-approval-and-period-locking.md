# Payroll Preview, Approval, and Period Locking

## Purpose

Define a payroll period lifecycle: draft, calculated, reviewed, approved, and locked. A preview should identify the input snapshot and calculation version used so reviewers can reproduce totals. Approval should require the configured role and separation of duties. Once locked, changes should flow through a documented adjustment process rather than silently changing the closed period. Record totals and exceptions for reconciliation, protect compensation data, and avoid logging sensitive amounts unnecessarily. QA should cover recalculation, concurrent approvals, duplicate lock requests, adjustments after close, and unauthorized access. Verify actual payroll scope and legal requirements before implementation.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
