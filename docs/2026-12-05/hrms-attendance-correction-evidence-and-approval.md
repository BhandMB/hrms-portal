# Attendance correction evidence and approval

## Purpose
Make attendance edits traceable and prevent silent changes to payroll-relevant time records.

## Correction request
Capture employee, attendance date, requested in/out values, correction reason, supporting evidence reference, and submission timestamp. Validate shift assignment and organization time zone.

## Approval
A reviewer with appropriate scope compares the original and proposed values. The requester cannot approve their own correction. Approval applies the correction atomically and records the prior values in immutable history.

## Payroll interaction
Lock corrections after payroll cutoff or route them to a subsequent-period adjustment. Never silently rewrite a posted payroll snapshot.

## Evidence handling
Store files in private storage with type/size validation and authorization checks. Avoid exposing storage paths. Define retention and deletion policy.

## Acceptance checks
Test overnight shifts, missing punches, daylight-saving transitions where relevant, duplicate requests, self-approval, post-cutoff edits, and audit trail retrieval.