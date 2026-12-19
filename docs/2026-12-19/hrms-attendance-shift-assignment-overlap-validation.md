# Attendance Shift Assignment Overlap Validation

## Purpose

Specify validation for employee shift assignments. Define allowed overlap rules, overnight shifts, breaks, effective dates, and timezone treatment. Reject conflicting assignments unless an explicitly approved exception applies. Ensure attendance calculations use the shift version applicable on the business date rather than only the current assignment. Test overnight boundaries, daylight-saving transitions, concurrent edits, backdated changes, and employees transferring between departments.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
