# Firestore Document Model — Class UML Diagram

This class diagram summarizes the Firestore document shapes inferred from the
application and Cloud Functions source. Firestore is a NoSQL document database:
the diagram shows embedded objects and application-managed ID references, not
relational tables, foreign keys, or database-enforced relationships. It is not
a live export or a validation schema; optional and legacy fields may differ.

```mermaid
classDiagram
    direction TB

    class UserDocument {
        uid: string
        email: string
        name: string
        role: string
        accountType: string
        customAttributes: map
        profileImageNotifications: array
        twoFactorEnabled: boolean
        status: string
    }

    class SuperUserDocument {
        uid: string
        email: string
        name: string
        role: string
        twoFactorEnabled: boolean
        status: string
    }

    class ReservationDocument {
        reservationId: string
        refNo: string
        userId: string
        userRole: string
        eventName: string
        eventDate: string
        endDate: string
        startTime: string
        endTime: string
        facilities: array~string~
        selectedEquip: map
        selectedUtilities: array
        status: string
        createdAt: string
        updatedAt: string
    }

    class ScheduleEntry {
        date: string
        startTime: string
        endTime: string
        facilityId: string
    }

    class ApprovalEntry {
        roleKey: string
        status: string
        approverUid: string
        decisionAt: string
        remark: string
    }

    class HistoryEntry {
        actorUid: string
        role: string
        action: string
        occurredAt: string
        remark: string
    }

    class ArchiveDocument {
        reservationId: string
        refNo: string
        userId: string
        eventName: string
        eventDate: string
        status: string
        archivedAt: string
        expiredAt: string
    }

    class FacilityDocument {
        facilityId: string
        name: string
        code: string
        minCapacity: number
        maxCapacity: number
        remainingCap: number
        status: string
    }

    class EquipmentDocument {
        equipmentId: string
        name: string
        sku: string
        totalCount: number
        availableCount: number
        status: string
    }

    class UtilityDocument {
        utilityId: string
        name: string
        sku: string
        status: string
    }

    class UnavailableDateDocument {
        date: string
        remark: string
        updatedBy: string
        updatedAt: string
    }

    class PendingProfileDocument {
        requestId: string
        userId: string
        status: string
        requestedAvatarUrl: string
        requestedBannerUrl: string
        submittedAt: timestamp
    }

    class SignupOptionsDocument {
        accountTypes: array
        dropdownTypes: array
    }

    ReservationDocument *-- "0..*" ScheduleEntry : embeds schedule
    ReservationDocument *-- "0..*" ApprovalEntry : embeds approvals
    ReservationDocument *-- "0..*" HistoryEntry : embeds historyLogs
    ArchiveDocument ..> ReservationDocument : archived copy of
    ReservationDocument ..> UserDocument : userId reference
    ReservationDocument ..> FacilityDocument : facility IDs
    ReservationDocument ..> EquipmentDocument : equipment IDs
    ReservationDocument ..> UtilityDocument : utility IDs
    PendingProfileDocument ..> UserDocument : userId reference
    UnavailableDateDocument ..> UserDocument : updatedBy reference
```

## Reading the model

- `users/{uid}` and `super_users/{uid}` are separate profile-document
  collections. Firebase Authentication uses the same UID for account identity.
- `reservations/{reservationId}` is the active request. Schedule entries,
  approval records, history, and resource selections are embedded in it.
- When a request is archived, its data is copied to
  `archive/{reservationId}` and the active reservation document is deleted.
- IDs such as `userId`, facility IDs, and equipment IDs are application-level
  references; Firestore does not enforce them as foreign keys.
- Profile documents store image URLs; image files are uploaded to Cloudinary.
- Dates use mixed string and Firestore timestamp representations in the current
  code. Consumers should account for optional and legacy field variations.
