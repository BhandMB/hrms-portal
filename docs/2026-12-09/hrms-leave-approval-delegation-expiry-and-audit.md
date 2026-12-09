# HRMS leave approval delegation expiry and audit

## Delegation contract
A delegation must identify delegator, delegate, scope, start/end instants, and permitted actions. It must expire automatically and must not grant broader permissions than the delegator holds. Prevent self-delegation and conflicting active delegations where policy disallows them.

## Approval integrity
Record whether an action was taken directly or under delegation. Re-check current authorization at approval time, not only when the request was opened. Define how revocation affects in-flight approvals and notifications.

## Verification
Test expired and revoked delegation, out-of-scope employee requests, nested delegation, self-approval, and concurrent revocation during approval. Ensure audit records identify both the delegator and acting user.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
