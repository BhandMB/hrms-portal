# Payroll Rounding, Currency, and Calculation Precision

## Purpose

Make payroll calculations deterministic and auditable across components and reporting formats. Final rules must be confirmed against applicable law, contracts, and the organization's approved payroll policy.

## Numeric representation

Avoid binary floating-point for monetary values. Use decimal arithmetic with explicit scale and rounding mode. Store currency code alongside amounts and define supported minor-unit precision.

## Calculation sequence

Document when rounding occurs: per earning line, per deduction, per employee total, or at final net pay. Changing the order can change the result. Keep the sequence stable and versioned.

## Rules to specify

- Currency and minor-unit scale
- Rounding mode and tie behavior
- Precision for intermediate calculations
- Treatment of negative adjustments and reversals
- Exchange-rate source and effective date, if multiple currencies apply
- Display formatting versus stored calculation precision

## Verification scenarios

Use values exactly at half-unit boundaries, very small fractions, large totals, negative corrections, and repeated adjustments. Verify that recalculation produces the same result and that exported totals reconcile with payslips and ledgers.

## Acceptance criteria

The payroll policy identifies arithmetic precision, rounding points, currency handling, and versioning. Automated tests use approved reference examples and verify deterministic results.
