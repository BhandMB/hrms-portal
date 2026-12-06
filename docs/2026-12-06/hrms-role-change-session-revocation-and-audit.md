# Role-change session revocation and audit

## Risk
A user's existing session may retain privileges after an administrator changes or removes their role.

## Required behavior
Persist role assignments centrally and evaluate authorization against current state or a versioned security context. On role change, increment a security version or revoke server-side sessions and refresh tokens. Access tokens must not retain removed privileges until an unexpectedly long expiry.

## Workflow
Authorize the administrator, validate the new role, apply the change transactionally, invalidate affected sessions, and emit an audit event. Notify the user through an approved channel where policy requires it.

## Tests
Verify role reduction during an active session, role elevation, concurrent role updates, refresh-token use after revocation, and audit completeness. Confirm the UI does not expose privileged actions as a substitute for backend enforcement.