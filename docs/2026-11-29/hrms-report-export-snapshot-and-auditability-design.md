# HRMS Report Export Snapshot and Auditability Design

## Purpose

Specify how report exports should remain explainable when employee, attendance, leave, or payroll data changes while an export is being generated. This document is a design proposal, not evidence that the behavior is already implemented.

## Consistency requirement

An export should represent one clearly defined data view. Avoid combining rows read at materially different points in time without telling the user.

Choose and document one strategy per report:

- **Database snapshot:** generate the report within a transaction using an isolation level that provides the required consistent view.
- **Version boundary:** capture a report cutoff timestamp or period version and query all relevant records against that boundary.
- **Materialized export job:** create a durable job record, capture its parameters and cutoff, then generate the file from that defined input set.

Payroll exports should use the approved payroll-period snapshot rather than silently recalculating historical values from current employee settings.

## Export job metadata

Record only what is needed to reproduce and audit the export:

- Unique export/job identifier
- Requesting user and their authorization context at request time
- Report type, filters, selected columns, and date/period boundaries
- Data cutoff or source version
- Creation time, completion time, and final status
- File checksum and controlled storage reference
- Retention expiry and any deletion outcome

Do not store credentials, session tokens, or unnecessary copies of personal data in job metadata.

## Authorization and delivery

1. Re-check permission when the export is requested.
2. Restrict report columns and row scope to the requester's role and assigned access.
3. Protect generated files with private storage and short-lived, authorized download links.
4. Re-check the requesting user's current access before allowing a download.
5. Prevent users from guessing another export identifier and retrieving its file.
6. Apply download limits and audit repeated failures or unusual bulk export activity.

## Failure and lifecycle states

Use explicit states such as `QUEUED`, `RUNNING`, `COMPLETED`, `FAILED`, and `EXPIRED`. A failed job must not expose a partial file as a completed export. Retries should be bounded and should not create multiple valid files for the same job unless versioned output is intentional.

## Audit events

Capture request, start, completion, failure, download, expiry, and deletion events. Include actor, export identifier, timestamp, outcome, and correlation identifier. Avoid logging exported row contents or sensitive filter values.

## Verification scenarios

- Change employee data during export generation; verify the file follows the documented snapshot boundary.
- Change payroll configuration after a period is approved; verify the historical payroll export remains tied to the approved snapshot.
- Attempt to download another user's export; verify denial and an audit event.
- Revoke a user's role after job completion but before download; verify current authorization is enforced.
- Force generation failure; verify no partial file is downloadable as completed.
- Expire an export; verify the file is inaccessible and cleanup is recorded.
- Compare export metadata and checksum with the generated artifact.

## Acceptance criteria

Each report type documents its consistency strategy, cutoff semantics, permission scope, retention, and failure behavior. Tests cover concurrent data changes, authorization changes, failed generation, download isolation, and expiry.
