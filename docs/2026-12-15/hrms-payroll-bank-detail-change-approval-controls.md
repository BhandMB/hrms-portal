# Payroll Bank Detail Change Approval Controls

## Risk
A bank-account change immediately before payroll can redirect salary payments. The workflow must protect employees while allowing legitimate corrections.

## Proposed controls
- Require authenticated employee self-service or an authorized HR process.
- Verify the new details through an approved verification method before they become payroll-effective.
- Apply a second-person approval for sensitive changes, with separation between requester and approver.
- Use an effective date and payroll cutoff rule; changes after cutoff apply to the next eligible cycle.
- Notify the employee through an established channel when details are changed.

## Data protection
Encrypt bank details at rest and in transit. Mask account numbers in screens and exports. Never include full details in application logs, analytics events, email, or audit descriptions.

## Payroll integration
Send only the approved, effective version to the payroll process. Preserve a reference to the change event and integration batch so a payment issue can be traced without exposing the full account number.

## Acceptance checks
- Unapproved changes cannot affect a payroll run.
- Requester and approver cannot be the same actor where dual control is required.
- Cutoff behavior is deterministic and displayed to the employee.
- Audit history records who changed and approved details, not the secret values themselves.