# HRMS Role and Permission Matrix Review Checklist

## Purpose
A security review aid, not proof that every rule is currently enforced.

## Review dimensions
For employees, departments, attendance, leave, payroll, reports, and settings, distinguish read, create, update, approve, export, and delete permissions. Avoid vague permissions such as "manage."

## Procedure
1. Inventory routes, controller methods, service operations, and navigation.
2. Map each operation to an explicit permission.
3. Verify object-level scope, not just page visibility.
4. Test direct API calls for every role.
5. Review exports and bulk operations separately.
6. Verify disabled accounts cannot reuse active sessions.
7. Record exceptions, owners, and remediation priority.

## Negative tests
Employees cannot read another employee's restricted data. HR access to employee profiles must not imply administrative settings access. Hidden buttons are not a substitute for server-side authorization.