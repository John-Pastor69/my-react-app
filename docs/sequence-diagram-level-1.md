# Sequence Diagrams — Level 1

These diagrams summarize the main application interactions at a feature level.
They replace the former Level 1 data-flow diagrams with behavioral sequences.
The interactions are inferred from the current client and Cloud Functions
source.

## Identity, profile, and administration

```mermaid
sequenceDiagram
    actor AccountHolder
    actor Admin
    participant App
    participant Auth as Firebase Authentication
    participant DB as Cloud Firestore
    participant Images as Cloudinary

    AccountHolder->>App: Sign in or create account
    App->>Auth: Authenticate
    Auth-->>App: UID and auth state
    App->>DB: Load user/super-user profile
    DB-->>App: Role and profile data
    opt Update profile image
        AccountHolder->>App: Choose image
        App->>Images: Upload image
        Images-->>App: Image URL
        App->>DB: Save URL or pending profile request
    end
    Admin->>App: Change user or signup settings
    App->>DB: Update profile or app_settings
    App->>DB: Read dashboard source records
    DB-->>App: Dashboard data
```

## Reservation and approval lifecycle

```mermaid
sequenceDiagram
    actor Requestor
    actor Approver
    participant App
    participant DB as Cloud Firestore
    participant Email as EmailJS

    Requestor->>App: Enter and submit request
    App->>DB: Read profile and reservation reference data
    DB-->>App: Roles, facilities, settings, and bookings
    App->>App: Validate request and determine approval steps
    App->>DB: Write reservation document
    App->>Email: Send notice to active approval step
    Email-->>Approver: Approval request
    Approver->>App: Approve, reject, or request changes
    App->>DB: Update reservation and embedded history
    opt Another step is active
        App->>Email: Notify next approval step
    end
    opt Request is closed or archived
        App->>DB: Copy document to archive and delete active copy
    end
```

## Resource and capacity updates

```mermaid
sequenceDiagram
    actor ResourceAdmin
    actor CalendarUser
    participant App
    participant DB as Cloud Firestore
    participant Function as Cloud Function

    ResourceAdmin->>App: Edit facility or inventory
    App->>DB: Save resource document
    CalendarUser->>App: Request schedule view
    App->>DB: Read reservations, facilities, and unavailable dates
    DB-->>App: Schedule and availability data
    App-->>CalendarUser: Render calendar or schedule
    DB-->>Function: Relevant facility/reservation write
    Function->>DB: Read active reservation allocations
    Function->>DB: Update remaining facility capacity
```

## Notes

- Reservation schedules, approval steps, history, and resource selections are
  stored as fields within Firestore reservation documents.
- Authentication is handled by Firebase Authentication; profile and
  application records are stored in Firestore.
