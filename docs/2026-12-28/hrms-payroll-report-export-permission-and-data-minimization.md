# Payroll Report Export: Permission and Data Minimization

## Purpose
Set security expectations for payroll report exports. This is a review guide, not confirmation that payroll exports are implemented.

## Authorization
Require explicit export permission in addition to page access. Enforce employee or department scope on the server. Review bulk export separately from viewing a single authorized record.

## Data minimization
Include only fields required for the export's stated purpose. Avoid placing credentials, authentication data, or unrelated personal details in generated files. Define file naming, retention, and secure delivery expectations.

## Auditability
Record requester, time, report type, filters, and outcome. Avoid copying full sensitive row contents into logs. Restrict access to generated files and expire temporary artifacts according to policy.

## QA
Test unauthorized roles, cross-department filters, empty results, large exports, repeated requests, and expired download links. Verify that export totals match the authorized dataset only.