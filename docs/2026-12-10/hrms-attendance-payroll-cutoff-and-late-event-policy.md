# HRMS attendance payroll cutoff and late-event policy

## Cutoff definition
Document the payroll cutoff timezone, included work dates, treatment of overnight shifts, and handling of events received after cutoff. Distinguish the time an event occurred from the time it was recorded or corrected.

## Late events
Define whether late punches enter a supplemental adjustment, a controlled payroll rerun, or the next eligible period. Require evidence and approval for manual corrections. Never silently rewrite a finalized payroll input snapshot.

## Verification
Test events around midnight, timezone boundaries, delayed device synchronization, corrections after approval, and duplicate punches. Confirm the resulting payroll period and adjustment trail are deterministic and explainable.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
