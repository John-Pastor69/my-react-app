# System Context Sequence Diagram

The sequence diagrams show the main exchanges between system users, the
reservation application, and its external services. They are inferred from the
current client and Cloud Functions code; they do not represent every screen or
deployment detail.

## Sign-in and role resolution

```mermaid
sequenceDiagram
    actor User
    participant App as Reservation app
    participant Auth as Firebase Authentication
    participant DB as Cloud Firestore

    User->>App: Submit credentials
    App->>Auth: Sign in
    Auth-->>App: Authenticated user and UID
    App->>DB: Read profile and role
    DB-->>App: User or super-user profile
    opt Two-factor authentication is enabled
        App-->>User: Request authenticator code
        User->>App: Submit code
        App->>App: Verify TOTP code
    end
    App-->>User: Open role-appropriate application
```

## Reservation and approval

```mermaid
sequenceDiagram
    actor Requestor
    actor Approver
    participant App as Reservation app
    participant DB as Cloud Firestore
    participant Email as EmailJS

    Requestor->>App: Submit reservation details
    App->>DB: Read profiles, facilities, and availability
    DB-->>App: Reference data and existing reservations
    App->>App: Validate schedule, capacity, and conflicts
    App->>DB: Create reservation document
    App->>Email: Notify active approval step
    Email-->>Approver: Approval request
    Approver->>App: Submit decision and remark
    App->>DB: Update status, approval, and history
    alt Another approval step is required
        App->>Email: Notify next active step
        Email-->>Approver: Next approval request
    else Workflow is complete
        App->>Email: Send reservation outcome
        Email-->>Requestor: Status notification
    end
```

## Capacity and profile images

```mermaid
sequenceDiagram
    actor User
    participant App as Reservation app
    participant Cloudinary
    participant DB as Cloud Firestore
    participant Function as Cloud Function

    User->>App: Upload profile image
    App->>Cloudinary: Upload image file
    Cloudinary-->>App: Hosted image URL
    App->>DB: Save URL or pending profile change

    App->>DB: Create or update reservation
    DB-->>Function: Reservation write event
    Function->>DB: Read affected reservations
    DB-->>Function: Active allocations
    Function->>DB: Update facility remaining capacity
```

## Notes

- Firestore stores operational documents; IDs in those documents are
  application-managed references rather than relational foreign keys.
- Cloud Functions recalculate facility capacity for relevant reservation or
  facility changes.
- Profile image binaries are hosted by Cloudinary; Firestore stores URLs.
