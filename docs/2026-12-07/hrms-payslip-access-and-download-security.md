# Payslip access and download security

## Access policy
Employees may access their own finalized payslips. Payroll and HR roles receive access only where their responsibilities and organizational scope permit it. Never rely on an opaque URL or guessed identifier as authorization.

## Generation
Generate payslips from an immutable payroll result or approved snapshot. A later salary or employee-profile change must not silently alter an issued payslip.

## Delivery
Use private storage, short-lived download authorization, safe content-disposition headers, and no public bucket access. Avoid placing personal or salary information in filenames and URLs.

## Audit and retention
Record access and download events with actor, employee reference, payslip period, timestamp, and outcome. Apply approved retention and secure deletion policies.

## Verification
Test cross-employee ID substitution, expired links, role revocation, browser caching, and access to a payslip from a closed or reversed payroll run.