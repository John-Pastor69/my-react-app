# Sequence Diagrams — Level 2

These diagrams expand the Level 1 feature interactions into their main
application steps. They describe behavior, not normalized data structures or
database-enforced relationships.

## Sign-in and profile update

```mermaid
sequenceDiagram
    actor User
    participant Login
    participant Auth as Firebase Authentication
    participant App
    participant DB as Cloud Firestore
    participant ImageHost as Cloudinary

    User->>Login: Submit credentials
    Login->>Auth: Authenticate account
    Auth-->>Login: UID and authentication result
    Login->>App: Continue authenticated session
    App->>DB: Resolve profile and role
    DB-->>App: Profile and permissions
    opt Account has two-factor authentication enabled
        App-->>User: Request TOTP code
        User->>App: Submit TOTP code
        App->>App: Verify code
    end
    opt User changes profile image
        User->>App: Select image
        App->>ImageHost: Upload image
        ImageHost-->>App: Hosted image URL
        App->>DB: Save profile URL or pending review
    end
    App-->>User: Show role-based routes
```

## Request, approval, and archive

```mermaid
sequenceDiagram
    actor Requestor
    actor Approver
    participant Form as Reservation form
    participant Workflow as Approval workflow
    participant DB as Cloud Firestore
    participant Email as EmailJS

    Requestor->>Form: Enter event, schedule, and resources
    Form->>DB: Read profile, facilities, settings, and bookings
    DB-->>Form: Reference and availability data
    Form->>Form: Validate required fields and conflicts
    Form->>DB: Create reservation document
    DB-->>Form: Reservation ID
    Form->>Workflow: Determine first active approval step
    Workflow-->>Form: Active approver role
    Form->>Email: Send approval notice
    Email-->>Approver: Review request
    Approver->>Workflow: Submit decision and remark
    Workflow->>DB: Update embedded approval and history fields
    alt More approval steps remain
        Workflow->>Email: Notify next active step
    else Request is rejected, cancelled, or archived
        Workflow->>DB: Copy to archive/{reservationId}
        Workflow->>DB: Delete reservations/{reservationId}
    else Approved workflow is complete
        Workflow->>Email: Send outcome notice to requestor
    end
```

## Availability and capacity recalculation

```mermaid
sequenceDiagram
    actor User
    participant App
    participant DB as Cloud Firestore
    participant Trigger as Cloud Function

    User->>App: Select facility and schedule
    App->>DB: Read active reservations and facility limits
    App->>DB: Read unavailable dates and resource records
    DB-->>App: Availability data
    App->>App: Check conflicts and participant capacity
    App-->>User: Show validation result
    opt Reservation or facility data changes
        DB-->>Trigger: Document write event
        Trigger->>DB: Read affected active allocations
        Trigger->>Trigger: Recalculate remaining capacity
        Trigger->>DB: Update facility remainingCap
    end
```

## Notes

- Reservation data and its schedule, approvals, and history are written as
  document fields; the workflow does not rely on relational joins.
- The archive operation copies a closed reservation and removes its active
  document.
