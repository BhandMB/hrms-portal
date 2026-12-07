# Leave approval delegation: effective dates and scope

## Delegation record
Capture delegator, delegate, permitted action, organizational scope, start/end instants, reason, and revocation status. Use the organization's defined time zone when interpreting local business dates.

## Authorization
A delegate may act only within the delegator's granted scope and only while the delegation is active. Delegation must not grant broader privileges than the original approver possesses.

## Conflict rules
Define behavior for overlapping delegations, self-delegation, inactive accounts, role changes, and revocation while an approval is in progress. Re-check authorization at the moment the decision is committed.

## Audit
Record both the acting user and the principal on whose behalf they acted. Preserve the delegation reference with each approval event.

## Tests
Cover start/end boundaries, revoked delegation, overlapping periods, cross-department requests, and attempts to approve outside the delegated scope.