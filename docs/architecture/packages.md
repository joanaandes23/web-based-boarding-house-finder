
# Package Diagram — Web-Based Boarding House Finder

**Project:** Web-Based Boarding House Finder  
**Team:** Fourward Devs  
**Block:** BSIS 4-1  
**School:** Sorsogon State University (SorSU), Bulan Campus

## Scope

This package diagram presents the proposed folder structure and dependencies of the Web-Based Boarding House Finder. It separates presentation, application logic, domain rules, infrastructure, and shared utilities to support maintainability and clear responsibility boundaries.

## Package Diagram

```mermaid
flowchart TB

    subgraph PRESENTATION["Presentation Layer"]
        direction LR
        PAGES["React Application<br/>App.jsx"]
        COMPONENTS["Reusable UI Components<br/>Forms, Cards and Navigation"]
        STYLES["UI Styles and Assets<br/>App.css, index.css, assets/"]
    end

    subgraph APPLICATION["Application Layer"]
        direction LR
        AUTH["Authentication<br/>Registration, Login and Profile"]
        STUDENT["Student Functions<br/>Search, Filter and Compare"]
        OWNER["Owner Functions<br/>Listing and Availability Management"]
        ADMIN["Administrator Functions<br/>Listing Review and Approval"]
    end

    subgraph DOMAIN["Domain Layer"]
        direction LR
        MODELS["Data Structures<br/>User, BoardingHouse,<br/>PropertyContact and ListingReview"]
        RULES["Business Rules<br/>Listing Status, Room Availability<br/>and Role-Based Permissions"]
    end

    subgraph INFRASTRUCTURE["Infrastructure Layer"]
        direction LR
        FIREBASE["Firebase Configuration<br/>firebase.js"]
        AUTH_SERVICE["Firebase Authentication"]
        DATABASE["Cloud Firestore"]
        SECURITY["Firestore Security Rules"]
        IMAGE_SERVICE["Image Upload Service<br/>imageUpload.js"]
        API["Vercel Serverless API<br/>api/upload-image.js"]
        CLOUDINARY["Cloudinary<br/>Property Image Storage"]
    end

    subgraph SHARED["Shared Utilities"]
        direction LR
        VALIDATION["Input and Image Validation"]
        CONSTANTS["Shared Constants<br/>Roles, Statuses and Filters"]
        HELPERS["Utility Functions<br/>Formatting and Error Handling"]
    end

    PAGES --> COMPONENTS
    PAGES --> STYLES

    PAGES --> AUTH
    PAGES --> STUDENT
    PAGES --> OWNER
    PAGES --> ADMIN

    AUTH --> FIREBASE
    AUTH --> VALIDATION

    STUDENT --> MODELS
    STUDENT --> RULES
    STUDENT --> DATABASE

    OWNER --> MODELS
    OWNER --> RULES
    OWNER --> VALIDATION
    OWNER --> DATABASE
    OWNER --> IMAGE_SERVICE

    ADMIN --> MODELS
    ADMIN --> RULES
    ADMIN --> DATABASE

    RULES --> MODELS
    RULES --> CONSTANTS

    FIREBASE --> AUTH_SERVICE
    FIREBASE --> DATABASE

    DATABASE --> SECURITY

    IMAGE_SERVICE --> VALIDATION
    IMAGE_SERVICE --> API
    API --> AUTH_SERVICE
    API --> DATABASE
    API --> CLOUDINARY

    COMPONENTS --> HELPERS
    COMPONENTS --> CONSTANTS

    classDef presentation fill:#E8F1FC,stroke:#6B93C8,color:#24364B,stroke-width:1.2px
    classDef application fill:#EEE9FA,stroke:#9884C5,color:#382D55,stroke-width:1.2px
    classDef domain fill:#E3F3E8,stroke:#78A889,color:#244A32,stroke-width:1.2px
    classDef infrastructure fill:#F8EBDD,stroke:#C59A70,color:#5A3D24,stroke-width:1.2px
    classDef shared fill:#F0F1F3,stroke:#9AA1AA,color:#343A40,stroke-width:1.2px

    class PAGES,COMPONENTS,STYLES presentation
    class AUTH,STUDENT,OWNER,ADMIN application
    class MODELS,RULES domain
    class FIREBASE,AUTH_SERVICE,DATABASE,SECURITY,IMAGE_SERVICE,API,CLOUDINARY infrastructure
    class VALIDATION,CONSTANTS,HELPERS shared

    style PRESENTATION fill:#F7FAFE,stroke:#B7CAE5,stroke-width:1px
    style APPLICATION fill:#FAF8FE,stroke:#CFC3E8,stroke-width:1px
    style DOMAIN fill:#F6FBF7,stroke:#B9D8C2,stroke-width:1px
    style INFRASTRUCTURE fill:#FFFAF5,stroke:#E4C9AE,stroke-width:1px
    style SHARED fill:#FAFAFB,stroke:#D3D6DA,stroke-width:1px
```

## Package Descriptions

- **Presentation Layer:** Contains application pages, layouts, and reusable user interface components.
- **Application Layer:** Coordinates authentication and boarding-house listing use cases.
- **Domain Layer:** Defines core domain models, business rules, and repository interfaces.
- **Infrastructure Layer:** Handles repository implementations and database connectivity.
- **Shared Utilities:** Provides reusable input-validation utilities and shared types.

## Dependency Key

- **Solid arrow (`-->`):** Indicates a dependency or usage relationship between packages.
- **Dashed arrow (`-.->`):** Indicates that a repository implementation fulfills a domain repository interface.

## Layering Rule

Dependencies should point toward application and domain abstractions where appropriate. Domain rules and repository interfaces must remain independent of presentation and database implementation details.

## Design Note

This is a proposed package structure for the project. Confirm the folders, framework conventions, and dependency relationships with the team and actual implementation before treating them as the final codebase structure.

## Intended Audience

Developers, system analysts, project advisers, and team members responsible for designing and maintaining the system architecture.

## Risk Reduced

Reduces the risk of unclear module responsibilities, tightly coupled components, and inconsistent handling of business rules and database operations.

## View Note

This diagram presents a proposed logical package structure and dependency relationships. The folder names and architecture may be revised based on the team's selected framework, approved requirements, and actual implementation.
