# Leave overlap and holiday calendar validation

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Document validation rules for overlapping leave requests, weekends, public holidays, half-days, and date boundaries. Explain how policy calendars are selected and versioned, how conflicts are communicated, and which cases require HR review. Guidance only; implementation must be verified separately.

## Review checklist

- Confirm the current application behavior and repository evidence before treating any recommendation as implemented.
- Define the responsible role and required authorization for each sensitive action.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context without exposing credentials or unnecessary personal data.
- Record unresolved assumptions and follow-up work explicitly.

## Verification notes

- Review the relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual API and user interface as they evolve.
