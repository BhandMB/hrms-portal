# Employee Manager Hierarchy Cycle Prevention

## Purpose

Specify validation for manager assignments. Reject self-management and any update that would create a cycle in the reporting hierarchy. Define treatment of inactive managers, temporary acting managers, transfers, and historical effective dates. Validate the full proposed relationship on the server within a safe transaction boundary. Avoid relying only on UI dropdown filtering. Test direct and indirect cycles, concurrent manager changes, inactive manager assignment, and historical reporting after a transfer.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
