# Role change effective dates and permission recalculation

## Purpose
Review the lifecycle of role changes and their effect on access. This guide describes expected controls, not existing implementation.

## Required behavior
A role change should have an actor, target user, old and new role, effective date, reason, and approval evidence where policy requires it. Define whether a future-dated change is scheduled or immediately active.

## Security considerations
- Recalculate authorization from trusted persisted state.
- Invalidate or refresh stale sessions and cached permissions after a change.
- Prevent users from granting themselves higher privileges.
- Keep role assignment separate from ordinary profile editing.
- Preserve an auditable history rather than silently overwriting prior assignments.

## Test matrix
Check immediate changes, future effective dates, expired assignments, concurrent admin edits, disabled accounts, and active sessions after downgrade.

## Acceptance criteria
A user cannot continue using revoked privileges through a stale token or cached session beyond the documented revocation window.

## Open decisions
Specify approval requirements, effective-time timezone, session invalidation strategy, and rollback procedure.