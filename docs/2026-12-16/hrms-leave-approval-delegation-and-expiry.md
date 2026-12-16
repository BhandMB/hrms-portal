# Leave Approval Delegation and Expiry

## Objective
Ensure leave requests remain actionable when an approver is unavailable, without creating ambiguous or permanent delegated authority.

## Delegation record
Capture delegator, delegate, scope, start and end dates, creation reason, and revocation status. Limit delegation to the relevant approval types and organizational scope. Do not allow a delegate to approve their own request.

## Processing rules
- Apply delegation only during its effective window.
- Preserve the original approver and identify the delegate who made the decision.
- Define whether pending requests are reassigned or merely made actionable by the delegate.
- Expire delegation automatically at the end date.
- Support early revocation with an audit event.

## Security
A delegate receives only the minimum approval access required. Delegation must not grant general access to the delegator's employee records, compensation, or unrelated HR functions.

## Acceptance criteria
- Expired delegations cannot approve new requests.
- Self-approval is prevented.
- The decision trail identifies both the intended approver and actual actor.
- Revocation takes effect consistently across active sessions and queued workflows.