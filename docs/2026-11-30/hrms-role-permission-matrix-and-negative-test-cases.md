# HRMS Role Permission Matrix and Negative Test Cases

## Purpose

Create a reviewable baseline for role-based access across HRMS modules. Confirm the final matrix against product requirements before implementation or release.

## Permission dimensions

Review access separately for viewing, creating, editing, approving, exporting, deleting, and administering. A role that can edit a record should not automatically gain export or approval rights.

## Example baseline

| Capability | ADMIN | HR | EMPLOYEE |
|---|---|---|---|
| Manage user roles | Yes | No | No |
| View employee directory | Policy-defined | Policy-defined | Limited |
| Edit employee profile | Yes | Authorized scope | Own permitted fields |
| Approve leave | Policy-defined | Assigned scope | No |
| View own payslip | Yes, if authorized | Assigned scope | Own only |
| Export payroll | Explicit permission | Explicit permission | No |
| Delete audit history | No | No | No |

This table is illustrative. Replace policy-defined entries with explicit product decisions.

## Negative tests

- Employee requests another employee's profile by changing an ID.
- HR attempts to grant ADMIN to a user.
- A user with read-only access calls a write endpoint directly.
- A user without export permission invokes an export URL.
- A disabled account reuses an old session.
- A manager accesses a record outside their assigned scope.
- A client hides a button but still submits the underlying API request.

## Implementation guidance

Enforce authorization on the server for every endpoint and object lookup. Treat UI visibility as usability only, never as a security boundary. Prefer centralized permission checks and consistent denial responses.

## Release gate

Require a role/action matrix, endpoint-to-permission mapping, negative integration tests, and review of privileged actions. Log authorization failures without exposing sensitive record contents.
