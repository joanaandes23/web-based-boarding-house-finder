# Activity Diagram – Web-Based Boarding House Finder

This activity diagram illustrates the workflow for submitting and verifying boarding-house listings and searching for suitable boarding houses. It includes the Boarding-House Owner/Manager, Administrator, System, and Student swimlanes.

```mermaid
flowchart TB

    subgraph Owner["1. Boarding-House Owner/Manager"]
        direction TB

        O1([Start])
        O2["Log in to owner account"]
        O3["Add or edit boarding-house details"]
        O4["Upload property photographs"]
        O5["Submit listing for review"]
        O6["Review correction notes"]
        O7["Correct listing details"]
        O8["Update room availability"]

        O1 --> O2 --> O3 --> O4 --> O5
        O6 --> O7 --> O5
    end

    subgraph Admin["2. Administrator"]
        direction TB

        A1["Log in to administrator account"]
        A2["Review submitted listing"]
        A3{"Information acceptable?"}
        A4["Approve listing"]
        A5["Provide correction notes"]

        A1 --> A2 --> A3
        A3 -->|Yes| A4
        A3 -->|No| A5
    end

    subgraph System["3. Web-Based Boarding House Finder System"]
        direction TB

        S1["Save listing as Pending"]
        S2["Set status to Needs Correction"]
        S3["Set status to Approved"]
        S4["Publish approved listing"]
        S5["Save updated room availability"]
        S6["Process search and filters"]
        S7{"Matching approved listings found?"}
        S8["Display matching listings"]
        S9["Display no matching listings"]

        S3 --> S4
        S5 --> S4
        S6 --> S7
        S7 -->|Yes| S8
        S7 -->|No| S9
    end

    subgraph Student["4. Student"]
        direction TB

        T1["Browse, search, or filter boarding houses"]
        T2["View boarding-house details"]
        T3{"Student authenticated?"}
        T4["Register or log in"]
        T5["Compare boarding houses"]
        T6["Select a suitable boarding house"]
        T7["View owner contact information"]
        T8["Adjust search filters"]
        E([End])

        T2 --> T3
        T3 -->|No| T4
        T4 --> T3
        T3 -->|Yes| T5
        T5 --> T6 --> T7 --> E
        T8 --> T1
    end

    O5 --> S1
    S1 --> A1

    A4 --> S3
    A5 --> S2
    S2 --> O6

    S4 --> O8
    O8 --> S5

    S4 --> T1
    T1 --> S6
    S8 --> T2
    S9 --> T8

    Owner ~~~ Admin
    Admin ~~~ System
    System ~~~ Student
```

**Diagram Type:** UML Activity Diagram

**Scope:** This diagram shows the listing submission, verification, correction, and student search workflows, including the decision points and loops involved in these processes.

**Intended Audience:** Students, boarding-house owners or managers, administrators, developers, and project evaluators.

**Risk Reduced:** This view helps reduce misunderstandings about the order of activities, the responsibilities of each role, and how the system handles rejected listings and searches with no matching results.

**Key:**
- **Yes:** The listing information is accurate and complete, or matching boarding houses are found.
- **No:** The listing needs correction, or no matching boarding houses are found.
- The correction loop returns the listing to the Owner/Manager for correction and resubmission.
- The search loop allows the Student to adjust filters and search again.

**View Note:** This diagram describes the intended workflow and does not specify the internal implementation of the system.
