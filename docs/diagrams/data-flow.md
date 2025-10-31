# Data Flow Diagrams

## Admin Panel Data Flow

```mermaid
flowchart TD
    subgraph "Data Sources"
        A[agents_catalog.json] --> B[Initial Load]
        C[LocalStorage Draft] --> D[Draft Recovery]
        E[File Upload] --> F[JSON Import]
    end

    subgraph "State Management"
        B --> G[useAgents.loadAgents]
        D --> H[useCatalogEditor.loadDraft]
        F --> I[useCatalogEditor.importCatalog]

        G --> J[Original Catalog State]
        H --> K[Working Copy State]
        I --> K

        K --> L[Reactive Groups Array]
        K --> M[Reactive Agents Array]
        K --> N[Validation State]
    end

    subgraph "User Operations"
        L --> O[Group CRUD Operations]
        M --> P[Agent CRUD Operations]
        K --> Q[Reorder Operations]
        K --> R[Export Operations]
    end

    subgraph "Validation & Persistence"
        O --> S[catalogSchema.validateGroup]
        P --> T[catalogSchema.validateAgent]
        Q --> U[catalogSchema.validateStructure]
        R --> V[JSON Export Generation]

        S --> W[Validation Results]
        T --> W
        U --> W
        V --> X[File Download]
    end

    subgraph "UI Feedback"
        W --> Y[Form Validation Messages]
        W --> Z[Error Alerts]
        K --> AA[Real-time Preview]
        K --> BB[Change Indicators]
    end

    subgraph "Preview Integration"
        AA --> CC[Main Catalog View]
        CC --> DD[useAgents Override]
    end

    classDef source fill:#4caf50,color:#fff
    classDef process fill:#2196f3,color:#fff
    classDef storage fill:#ff9800,color:#000
    classDef validation fill:#f44336,color:#fff
    classDef ui fill:#9c27b0,color:#fff

    class A,C,E source
    class B,D,F,G,H,I process
    class J,K,L,M,N storage
    class O,P,Q,R process
    class S,T,U,V validation
    class Y,Z,AA,BB ui
    class CC,DD process
```

## CRUD Operation Flow

```mermaid
flowchart LR
    subgraph "Create Operation"
        A[User Clicks Add] --> B[Open Form Dialog]
        B --> C[User Fills Form]
        C --> D[Form Validation]
        D --> E{Valid?}
        E -->|Yes| F[Call CRUD Function]
        E -->|No| G[Show Errors]
        F --> H[Update Working Copy]
        H --> I[Persist to LocalStorage]
        I --> J[Update UI]
    end

    subgraph "Update Operation"
        K[User Selects Item] --> L[Load into Form]
        L --> M[User Modifies]
        M --> D
    end

    subgraph "Delete Operation"
        N[User Confirms Delete] --> O[Show Confirmation]
        O --> P{Confirmed?}
        P -->|Yes| Q[Call Delete Function]
        P -->|No| R[Cancel]
        Q --> S[Remove from Working Copy]
        S --> I
    end

    classDef user fill:#4caf50,color:#fff
    classDef process fill:#2196f3,color:#fff
    classDef validation fill:#ff9800,color:#000
    classDef storage fill:#9c27b0,color:#fff

    class A,C,K,M,N user
    class B,G,L,O,R process
    class D,E validation
    class F,Q,S process
    class H,I,J storage
```

## Import/Export Flow

```mermaid
flowchart TD
    subgraph "Import Process"
        A[User Selects File] --> B[File Validation]
        B --> C{Valid JSON?}
        C -->|No| D[Show Error]
        C -->|Yes| E[Parse JSON]
        E --> F[Schema Validation]
        F --> G{Valid Schema?}
        G -->|No| H[Show Validation Errors]
        G -->|Yes| I[Replace Working Copy]
        I --> J[Update UI State]
        J --> K[Persist Draft]
    end

    subgraph "Export Process"
        L[User Clicks Export] --> M[Serialize Working Copy]
        M --> N[Create Download Link]
        N --> O[Trigger Download]
        O --> P[Show Success Message]
    end

    classDef input fill:#4caf50,color:#fff
    classDef process fill:#2196f3,color:#fff
    classDef validation fill:#ff9800,color:#000
    classDef output fill:#9c27b0,color:#fff

    class A input
    class B,E,F,M process
    class C,G validation
    class D,H output
    class I,J,K,L,N,O,P process
```

## State Persistence Flow

```mermaid
stateDiagram-v2
    [*] --> NoData
    NoData --> Loading: loadAgents()
    Loading --> OriginalData: Success
    Loading --> Error: Failure

    OriginalData --> WorkingCopy: edit operations
    Error --> OriginalData: retry

    WorkingCopy --> DraftSaved: saveDraft()
    DraftSaved --> WorkingCopy: loadDraft()

    WorkingCopy --> Exported: exportCatalog()
    Exported --> [*]: deployment

    WorkingCopy --> PreviewMode: enable preview
    PreviewMode --> WorkingCopy: disable preview

    note right of DraftSaved
        Persisted to LocalStorage
    end note

    note right of Exported
        Downloaded as JSON file
    end note
```
