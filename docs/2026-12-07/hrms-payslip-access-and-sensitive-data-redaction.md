# Payslip access and sensitive-data redaction

Employees may access only their own payslips. HR and payroll roles require explicit scope and business justification. Every download must re-check authorization at request time.

Display only fields required to explain payment. Mask bank and identity details. Avoid embedding sensitive values in filenames, URLs, analytics events, or logs.

Use private storage and short-lived authorized download links where applicable. Prevent shared-cache storage of authenticated payslips and set appropriate response headers.

Record actor, employee, pay period, document reference, timestamp, and outcome. Do not log document contents or credentials.

Test cross-employee access, expired links, browser cache reuse, role removal during a session, and unauthorized re-download.