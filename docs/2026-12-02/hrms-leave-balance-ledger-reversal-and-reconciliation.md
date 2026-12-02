# Leave Balance Ledger, Reversal, and Reconciliation

## Purpose

Define an auditable model for leave credits, reservations, deductions, cancellations, and corrections.

## Ledger model

Represent balance changes as immutable entries with employee, leave type, effective date, source reference, amount, and event type. Derive the displayed balance from eligible ledger entries or a reconciled projection.

## Reversals

Do not edit or delete a posted entry to correct it. Create a compensating entry linked to the original transaction and require the configured authorization. Ensure reversal requests are idempotent.

## Reconciliation

Compare ledger-derived balances with any cached or materialized balance. Report mismatches with employee, leave type, and source references, while restricting access to authorized reviewers.

## Verification scenarios

Approve and cancel leave, reverse a mistaken accrual, rerun an accrual job, and simulate duplicate events. Verify the balance is correct and no transaction is applied twice.

## Acceptance criteria

Ledger invariants, reversal permissions, idempotency, and reconciliation procedures are documented and tested.
