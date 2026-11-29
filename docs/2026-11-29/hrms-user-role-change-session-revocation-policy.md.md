# HRMS user role change and session revocation policy

## Security objective
A role downgrade or account deactivation must not leave an existing session with permissions that are no longer authorized.

## Policy
- Record role changes with actor, target, reason, and effective time.
- Define whether permissions are reloaded on each request or cached in a session/token.
- Revoke or refresh active sessions when privilege changes require immediate effect.
- Recheck authorization at the service/API boundary.
- Prevent users from changing their own privileged role unless an explicit administrative workflow permits it.

## Tests
Promote, downgrade, deactivate, change role during an active session, replay an old token, and access a previously permitted endpoint. Confirm stale privileges are rejected within the documented revocation window.
