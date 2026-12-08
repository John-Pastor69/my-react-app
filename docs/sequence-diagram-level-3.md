# Sequence Diagrams — Level 3

These detailed sequences show selected reservation, approval, archive, and
capacity interactions. They are logical walkthroughs of the current code, not
separate deployed services or a live database trace.

## Reservation submission

```mermaid
sequenceDiagram
    actor Requestor
    participant Form as Reservation form
    participant DB as Cloud Firestore
    participant Validator as Reservation validators
    participant Workflow as Approval workflow
    participant Email as EmailJS

    Requestor->>Form: Enter request details
    Form->>DB: Load profile and signup configuration
    DB-->>Form: Requestor attributes and form options
    Form->>DB: Load facilities and unavailable dates
    DB-->>Form: Facility limits and blocked dates
    Form->>DB: Load overlapping reservations
    DB-->>Form: Current schedule records
    Form->>Validator: Check time, conflict, and capacity
    Validator-->>Form: Validation result
    alt Request is valid
        Form->>DB: Add reservations document
        DB-->>Form: New reservation ID
        Form->>Workflow: Find next eligible approval step
        Workflow-->>Form: Active step or no further step
        opt Approval step is active
            Form->>Email: Send active-step notification
        end
        Form-->>Requestor: Confirm submission
    else Request is invalid
        Form-->>Requestor: Show validation errors
    end
```

## Approval, history, and archive

```mermaid
sequenceDiagram
    actor Approver
    participant ApprovalPage
    participant Workflow as Approval workflow
    participant DB as Cloud Firestore
    participant Email as EmailJS
    actor Requestor

    ApprovalPage->>DB: Read pending reservation
    DB-->>ApprovalPage: Reservation and embedded approval history
    Approver->>ApprovalPage: Submit decision and remark
    ApprovalPage->>Workflow: Apply decision
    Workflow->>DB: Update status, approvals, and historyLogs
    Workflow->>Workflow: Find next eligible approval step
    alt Another step is pending
        Workflow->>Email: Notify the active role
    else Request is complete
        Workflow->>Email: Send outcome message
        Email-->>Requestor: Reservation status
    end
    opt Reservation is rejected, cancelled, or explicitly archived
        Workflow->>DB: Write archive/{reservationId}
        Workflow->>DB: Delete reservations/{reservationId}
    end
```

## Capacity trigger

```mermaid
sequenceDiagram
    participant DB as Cloud Firestore
    participant Trigger as Reservation write trigger
    participant Capacity as Capacity calculation

    DB-->>Trigger: Before/after reservation document
    Trigger->>Trigger: Compare status, participants, and facility IDs
    alt Relevant fields changed
        Trigger->>Capacity: Recalculate affected facilities
        Capacity->>DB: Read active reservations for each facility
        DB-->>Capacity: Current allocations
        Capacity->>Capacity: Sum active participant allocations
        Capacity->>DB: Write remainingCap to facility document
    else No relevant change
        Trigger-->>DB: No capacity update required
    end
```

## Notes

- Fields such as `schedule`, `approvals`, and `historyLogs` are embedded in
  reservation documents.
- Capacity updates are event-driven and apply only when relevant reservation
  fields change.
- These sequences intentionally focus on behavior; the Firestore document
  structure is shown in the [Class UML Diagram](./firestore-class-uml.md).
