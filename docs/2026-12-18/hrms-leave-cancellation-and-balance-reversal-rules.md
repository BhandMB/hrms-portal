# Leave Cancellation and Balance Reversal Rules

## Purpose

Specify leave cancellation rules for pending, approved, partially consumed, and historical requests. Define who may cancel each state, whether manager approval is required, and how the balance is restored. Preserve the original request and append a cancellation or reversal event rather than deleting history. Prevent duplicate reversals when clients retry. Define behaviour after payroll or attendance periods are closed and route exceptional changes through an adjustment process. Test cancellation at date boundaries, overlapping requests, partial consumption, unauthorized actors, and repeated cancellation attempts.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
