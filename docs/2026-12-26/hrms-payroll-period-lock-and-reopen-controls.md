# Payroll Period Lock and Reopen Controls

## Purpose
Define safeguards around closing and reopening payroll periods. This is a proposed control guide, not a statement that payroll processing is implemented.

## Period close
Verify employee changes, attendance, approved leave, and variable-pay inputs. Produce an exception list and require authorized sign-off.

## Locked-period behavior
Reject ordinary edits to finalized inputs. Corrections should create traceable adjustments or a formally authorized reopen event, not destructive edits.

## Reopen workflow
Require reason and authorized role; record requester and approver; identify impacted employees and reports; recalculate through a documented process; reconcile revised totals against the prior snapshot; relock after review.

## Acceptance
Unauthorized users cannot reopen a period. Retries do not duplicate actions. Every adjustment has an actor, timestamp, reason, and period reference.