# Sequence Diagram – Listing Submission and Verification

This sequence diagram illustrates the submission and verification of boarding-house listings in the Web-Based Boarding House Finder. It shows how the Owner/Manager submits listing details, how the Web Application and Listing API Route validate and store the information in PostgreSQL, and how the Administrator reviews the listing. Alternative flows cover invalid details, approval, and correction with resubmission.

```mermaid
sequenceDiagram
    title Listing Submission and Verification
    autonumber

    actor Owner as Boarding-House Owner/Manager
    participant Web as React Web Application
    participant Auth as Firebase Authentication
    participant API as Image Upload API
    participant Cloud as Cloudinary
    participant DB as Cloud Firestore
    actor Admin as Administrator

    Owner->>Web: Log in to owner account
    Web->>Auth: Authenticate owner
    Auth-->>Web: Return authenticated session

    Owner->>Web: Enter listing details and select photos
    Web->>Web: Validate required fields and image files

    alt Invalid listing details
        Web-->>Owner: Display validation errors
    else Valid listing details

        Web->>API: Send images with Firebase ID token
        API->>Auth: Verify Firebase ID token
        Auth-->>API: Return verified user identity
        API->>DB: Check owner role
        DB-->>API: Return user role
        API->>Cloud: Upload validated images
        Cloud-->>API: Return image URLs
        API-->>Web: Return uploaded image URLs

        Web->>DB: Save listing and contact information
        Note over Web,DB: Firestore Security Rules enforce access permissions
        DB-->>Web: Confirm listing saved as Pending
        Web-->>Owner: Display pending review status

        Admin->>Web: Log in to administrator account
        Web->>Auth: Authenticate administrator
        Auth-->>Web: Return authenticated session

        loop Listing review and correction cycle

            Admin->>Web: Open pending listings
            Web->>DB: Retrieve pending listings
            DB-->>Web: Return listing records
            Web-->>Admin: Display pending listings

            Admin->>Web: Review listing and submit decision

            alt Listing is approved

                Web->>DB: Set listing status to Approved
                Web->>DB: Record administrator review
                DB-->>Web: Confirm database updates
                Web-->>Admin: Display approval confirmation

                Note over Web,DB: Approved listing becomes publicly searchable

            else Listing needs correction

                Web->>DB: Set status to Needs Correction
                Web->>DB: Save correction notes and review record
                DB-->>Web: Confirm database updates
                Web-->>Admin: Display correction confirmation

                Owner->>Web: Open listing dashboard
                Web->>DB: Retrieve listing and correction notes
                DB-->>Web: Return listing details and notes
                Web-->>Owner: Display required corrections

                Owner->>Web: Edit and resubmit listing
                Web->>Web: Validate corrected details

                alt Corrected details are invalid
                    Web-->>Owner: Display validation errors
                else Corrected details are valid

                    opt New property photos selected
                        Web->>API: Send new images with ID token
                        API->>Cloud: Upload validated images
                        Cloud-->>API: Return image URLs
                        API-->>Web: Return uploaded image URLs
                    end

                    Web->>DB: Update listing and contact information
                    DB-->>Web: Confirm listing saved as Pending
                    Web-->>Owner: Display resubmission confirmation

                end
            end
        end
    end
```

**Diagram Type:** UML Sequence Diagram

**Scope:** This diagram shows the interactions involved in submitting a boarding-house listing, validating its details, storing it, reviewing it, and handling approval or correction with resubmission.

**Intended Audience:** Project developers, system designers, boarding-house owners or managers, administrators, and project evaluators.

**Risk Reduced:** This view helps reduce misunderstandings about the order of system interactions, validation responses, database updates, and the handling of listings that require correction.

**Key:**
- Solid arrows (`->>`) represent requests or messages.
- Dashed arrows (`-->>`) represent replies or returned results.
- `alt` represents alternative outcomes, including invalid versus valid details and approval versus correction.
- `loop` represents the repeated review process until the listing is verified.

**Architecture Note:** The Listing API Route is modeled as an internal application component, while PostgreSQL is the database. Confirm that these match the architecture agreed upon by the team.

**View Note:** This diagram describes the intended interaction flow. It does not independently confirm that the implementation behaves exactly as shown.
