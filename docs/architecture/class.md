
# Class Diagram — Web-Based Boarding House Finder

**Project:** Web-Based Boarding House Finder  
**Team:** Fourward Devs  
**Block:** BSIS 4-1  
**School:** Sorsogon State University (SorSU), Bulan Campus

## Scope

This class diagram presents the core domain classes of the Web-Based Boarding House Finder, including user roles, boarding-house information, address details, and listing verification records.

```mermaid
classDiagram
    direction TB

    class User {
        +String uid
        +String fullName
        +String email
        +UserRole role
        +Timestamp createdAt
    }

    class BoardingHouse {
        +String listingId
        +String ownerId
        +String name
        +String barangay
        +String address
        +Number monthlyPrice
        +int totalRooms
        +int availableRooms
        +AvailabilityStatus availability
        +String description
        +List~String~ amenities
        +String houseRules
        +String imageUrl
        +PhotoGallery photoGallery
        +ListingStatus status
        +String reviewNotes
        +String reviewedBy
        +Timestamp reviewedAt
        +Timestamp createdAt
        +Timestamp updatedAt
    }

    class PropertyContact {
        +String listingId
        +String ownerId
        +String ownerName
        +String contactNumber
        +String contactEmail
    }

    class PhotoGallery {
        +String bedroom
        +String kitchen
        +String bathroom
        +String study
        +String laundry
        +String other
    }

    class ListingReview {
        +String reviewId
        +String listingId
        +String administratorId
        +VerificationDecision decision
        +String notes
        +Timestamp reviewedAt
    }

    class UserRole {
        <<enumeration>>
        student
        owner
        admin
    }

    class AvailabilityStatus {
        <<enumeration>>
        Available
        Limited
        Fully Occupied
    }

    class ListingStatus {
        <<enumeration>>
        pending
        approved
        needs_correction
        inactive
        verified
    }

    class VerificationDecision {
        <<enumeration>>
        approved
        needs_correction
    }

    User "1" --> "0..*" BoardingHouse : owns or manages
    User "1" --> "0..*" ListingReview : reviews as administrator

    BoardingHouse "1" *-- "1" PropertyContact : has contact details
    BoardingHouse "1" *-- "0..1" PhotoGallery : contains photos
    BoardingHouse "1" --> "0..*" ListingReview : has review history

    User ..> UserRole : uses
    BoardingHouse ..> AvailabilityStatus : uses
    BoardingHouse ..> ListingStatus : uses
    ListingReview ..> VerificationDecision : uses
```

## Design Constraints

- Only users with the `ADMINISTRATOR` role may create listing reviews.
- Each boarding house has one owner or manager and one address.
- A boarding house may have multiple listing reviews over time.
- The enumerations define the allowed user roles, availability values, listing statuses, and verification decisions.

## Intended Audience

Project developers, system designers, database designers, and project evaluators who need to understand the system's core domain entities, attributes, relationships, and allowed status values.

## Risk Reduced

This view helps reduce ambiguity about the system's data model, the relationships between users and boarding houses, the recording of listing verification history, and the allowed values for roles and statuses.

## View Note

This is a proposed conceptual design. The class attributes, associations, and constraints should be checked against the team's agreed requirements and actual implementation. The administrator-only review rule is a role constraint that must be enforced by the application.
