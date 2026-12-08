# UML Use Case Diagram

```mermaid
usecase-beta
direction LR

actor Student("Student")
actor Owner("Boarding-House Owner/Manager")
actor Admin("Administrator")

systemBoundary "Web-Based Boarding House Finder"

    Register("Register")
    Login("Log In")
    Logout("Log Out")
    ResetPassword("Reset Password")
    ManageProfile("Manage Profile")

    Browse("Browse Boarding Houses")
    Search("Search and Filter Boarding Houses")
    ViewDetails("View Boarding-House Details")
    Compare("Compare Boarding Houses")
    ViewContact("View Owner Contact Information")

    ManageListings("Manage Boarding-House Listings")
    UploadPhotos("Upload Property Photos")
    UpdateAvailability("Update Room Availability")

    ReviewListings("Review Submitted Listings")
    ApproveListings("Approve Listings")
    RequestCorrections("Request Listing Corrections")
    ViewReviewHistory("View Review History")

end

Student --> Register
Student --> Login
Student --> Logout
Student --> ResetPassword
Student --> ManageProfile
Student --> Browse
Student --> Search
Student --> ViewDetails
Student --> Compare
Student --> ViewContact

Owner --> Register
Owner --> Login
Owner --> Logout
Owner --> ResetPassword
Owner --> ManageProfile
Owner --> ManageListings
Owner --> UploadPhotos
Owner --> UpdateAvailability

Admin --> Login
Admin --> Logout
Admin --> ResetPassword
Admin --> ReviewListings
Admin --> ApproveListings
Admin --> RequestCorrections
Admin --> ViewReviewHistory
```

**Diagram Type:** UML Use Case Diagram

**Scope:** This diagram identifies the primary interactions available to students, boarding-house owners or managers, and administrators within the Web-Based Boarding House Finder.

**Intended Audience:** Students, owners or managers, administrators, developers, and project evaluators.

**Risk Reduced:** This view helps reduce ambiguity about user responsibilities and the system functions expected for each role. It can also help the team identify missing or incorrectly assigned use cases.

**View Note:** The diagram focuses on the proposed system's main use cases. It does not show the sequence of steps within each use case or the internal implementation. No `include` or `extend` relationships are shown because no such dependencies have been established here.
