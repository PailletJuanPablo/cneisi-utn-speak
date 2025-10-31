# Component Interaction Diagrams

## Admin Panel Component Relationships

```mermaid
graph TD
    subgraph "Routing Layer"
        A[Vue Router] --> B[/admin Route]
        A --> C[/ Home Route]
    end

    subgraph "Authentication Layer"
        B --> D[AdminLoginView]
        D --> E[Secret Validation]
        E --> F{Authenticated?}
        F -->|Yes| G[AdminDashboardView]
        F -->|No| D
    end

    subgraph "Dashboard Layer"
        G --> H[v-tabs Component]
        H --> I[Groups Tab]
        H --> J[Agents Tab]
        H --> K[Import/Export Tab]
    end

    subgraph "Groups Management"
        I --> L[GroupList]
        L --> M[GroupFormDialog]
        L --> N[DragDrop Handler]
        M --> O[Form Validation]
        N --> P[Reorder Logic]
    end

    subgraph "Agents Management"
        J --> Q[AgentList]
        Q --> R[AgentFormDialog]
        Q --> S[DragDrop Handler]
        R --> T[Form Validation]
        S --> U[Reorder Logic]
    end

    subgraph "Import/Export"
        K --> V[ImportExportPanel]
        V --> W[File Input Handler]
        V --> X[Download Handler]
        W --> Y[JSON Parser]
        X --> Z[Blob Generator]
    end

    subgraph "State Management"
        AA[useCatalogEditor] --> BB[Working Copy State]
        AA --> CC[CRUD Operations]
        AA --> DD[Validation Layer]
        AA --> EE[LocalStorage Manager]
        AA --> FF[Import/Export Logic]
    end

    subgraph "Validation Layer"
        DD --> GG[catalogSchema]
        GG --> HH[Group Validation]
        GG --> II[Agent Validation]
        GG --> JJ[Structure Validation]
    end

    subgraph "UI Components"
        L --> KK[v-data-table]
        Q --> LL[v-data-table]
        M --> MM[v-form]
        R --> NN[v-form]
        V --> OO[v-file-input]
        V --> PP[v-btn]
    end

    %% Connections
    L -.->|uses| AA
    Q -.->|uses| AA
    V -.->|uses| AA
    M -.->|validates with| GG
    R -.->|validates with| GG
    Y -.->|validates with| GG
    Z -.->|uses| BB

    classDef routing fill:#1976d2,color:#fff
    classDef auth fill:#f44336,color:#fff
    classDef dashboard fill:#4caf50,color:#fff
    classDef crud fill:#ff9800,color:#000
    classDef state fill:#9c27b0,color:#fff
    classDef validation fill:#795548,color:#fff
    classDef ui fill:#607d8b,color:#fff

    class A,B,C routing
    class D,E,F auth
    class G,H,I,J,K dashboard
    class L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z crud
    class AA,BB,CC,DD,EE,FF state
    class GG,HH,II,JJ validation
    class KK,LL,MM,NN,OO,PP ui
```

## Data Flow Interactions

```mermaid
graph LR
    subgraph "User Input"
        A[User Actions] --> B[Form Inputs]
        A --> C[Button Clicks]
        A --> D[File Uploads]
        A --> E[Drag Operations]
    end

    subgraph "Event Handling"
        B --> F[Input Handlers]
        C --> G[Click Handlers]
        D --> H[File Handlers]
        E --> I[Drag Handlers]
    end

    subgraph "Validation Layer"
        F --> J[Field Validation]
        G --> K[Action Validation]
        H --> L[File Validation]
        I --> M[Operation Validation]
    end

    subgraph "State Updates"
        J --> N[Form State]
        K --> O[UI State]
        L --> P[Import State]
        M --> Q[Working Copy]
    end

    subgraph "Persistence"
        Q --> R[LocalStorage]
        Q --> S[Export File]
    end

    subgraph "UI Updates"
        N --> T[Form Feedback]
        O --> U[Component Re-render]
        P --> V[Success Messages]
        R --> W[Draft Recovery]
    end

    classDef input fill:#4caf50,color:#fff
    classDef event fill:#2196f3,color:#fff
    classDef validation fill:#ff9800,color:#000
    classDef state fill:#9c27b0,color:#fff
    classDef persistence fill:#795548,color:#fff
    classDef ui fill:#f44336,color:#fff

    class A,B,C,D,E input
    class F,G,H,I event
    class J,K,L,M validation
    class N,O,P,Q state
    class R,S persistence
    class T,U,V,W ui
```

## Component Communication Patterns

```mermaid
graph TD
    subgraph "Parent-Child Communication"
        A[AdminDashboardView] -->|props| B[GroupList]
        A -->|props| C[AgentList]
        A -->|props| D[ImportExportPanel]

        B -->|emits| A
        C -->|emits| A
        D -->|emits| A
    end

    subgraph "Composable Injection"
        E[useCatalogEditor] -->|reactive state| A
        E -->|CRUD methods| B
        E -->|CRUD methods| C
        E -->|import/export| D

        F[catalogSchema] -->|validation| E
        G[LocalStorage] -->|persistence| E
    end

    subgraph "Dialog Management"
        B -->|v-model| H[GroupFormDialog]
        C -->|v-model| I[AgentFormDialog]

        H -->|emits| B
        I -->|emits| C
    end

    subgraph "Event Bubbling"
        J[AgentCard] -->|view-details| K[AgentsGrid]
        K -->|change-agent| L[HomeView]

        M[GroupFormDialog] -->|saved| B
        N[AgentFormDialog] -->|saved| C
    end

    subgraph "Cross-Component Updates"
        E -->|reactive updates| A
        A -->|force update| B
        A -->|force update| C
        A -->|force update| D
    end

    classDef parent fill:#1976d2,color:#fff
    classDef child fill:#4caf50,color:#fff
    classDef composable fill:#9c27b0,color:#fff
    classDef dialog fill:#ff9800,color:#000
    classDef event fill:#f44336,color:#fff
    classDef reactive fill:#795548,color:#fff

    class A parent
    class B,C,D child
    class E,F,G composable
    class H,I dialog
    class J,K,L,M,N event
```

## Error Handling Flow

```mermaid
graph TD
    subgraph "Error Sources"
        A[Network Errors] --> B[Error Handler]
        C[Validation Errors] --> B
        D[File Errors] --> B
        E[State Errors] --> B
    end

    subgraph "Error Processing"
        B --> F{Error Type?}
        F -->|Network| G[Retry Logic]
        F -->|Validation| H[User Feedback]
        F -->|File| I[File Validation]
        F -->|State| J[State Recovery]
    end

    subgraph "Error Presentation"
        G --> K[Loading States]
        H --> L[Form Errors]
        I --> M[Alert Messages]
        J --> N[Draft Recovery]
    end

    subgraph "Recovery Actions"
        K --> O[Retry Button]
        L --> P[Field Highlighting]
        M --> Q[Error Dialogs]
        N --> R[Restore Draft]
    end

    classDef source fill:#f44336,color:#fff
    classDef process fill:#ff9800,color:#000
    classDef presentation fill:#9c27b0,color:#fff
    classDef recovery fill:#4caf50,color:#fff

    class A,C,D,E source
    class B,F process
    class G,H,I,J presentation
    class K,L,M,N recovery
    class O,P,Q,R presentation
```

## Performance Optimization Interactions

```mermaid
graph TD
    subgraph "Optimization Strategies"
        A[Reactive Optimization] --> B[Computed Properties]
        A --> C[Watch Effects]
        A --> D[Shallow Refs]

        E[Render Optimization] --> F[v-memo]
        E --> G[Key Management]
        E --> H[Conditional Rendering]

        I[State Optimization] --> J[Debounced Saves]
        I --> K[Lazy Loading]
        I --> L[Memory Cleanup]
    end

    subgraph "Component Level"
        B --> M[Filtered Agents]
        C --> N[Validation Triggers]
        D --> O[Working Copy Updates]

        F --> P[List Items]
        G --> Q[Dynamic Keys]
        H --> R[Tab Content]
    end

    subgraph "Composable Level"
        J --> S[LocalStorage Saves]
        K --> T[Catalog Loading]
        L --> U[Event Listeners]
    end

    subgraph "Performance Monitoring"
        V[Performance Metrics] --> W[Bundle Size]
        V --> X[Render Time]
        V --> Y[Memory Usage]

        W --> Z[Code Splitting]
        X --> AA[Virtual Scrolling]
        Y --> BB[Object Cleanup]
    end

    classDef strategy fill:#1976d2,color:#fff
    classDef component fill:#4caf50,color:#fff
    classDef composable fill:#9c27b0,color:#fff
    classDef monitoring fill:#f44336,color:#fff

    class A,E,I strategy
    class B,C,D,F,G,H,J,K,L component
    class M,N,O,P,Q,R composable
    class S,T,U monitoring
    class V,W,X,Y,Z,AA,BB component
```
