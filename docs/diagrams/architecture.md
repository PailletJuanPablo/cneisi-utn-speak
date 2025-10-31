# Admin Panel Architecture

## System Architecture Overview

```mermaid
graph TB
    subgraph "Vue 3 + Vuetify App"
        A[Main App] --> B[Router]
        B --> C[Home View]
        B --> D[Admin Route]

        subgraph "Home View (Public)"
            C --> E[AgentsGrid Component]
            E --> F[AgentCard Component]
            E --> G[AgentFilters Component]
            E --> H[AgentDialog Component]
        end

        subgraph "Admin Panel (Protected)"
            D --> I[AdminLoginView]
            I --> J[AdminDashboardView]

            J --> K[GroupList Component]
            J --> L[AgentList Component]
            J --> M[ImportExportPanel]

            K --> N[GroupFormDialog]
            L --> O[AgentFormDialog]
        end
    end

    subgraph "Core Services"
        P[useAgents Composable] --> Q[agents_catalog.json]
        R[useCatalogEditor Composable] --> S[Working Copy State]
        R --> T[LocalStorage Drafts]
        R --> U[Validation Layer]
        U --> V[catalogSchema Validator]
    end

    subgraph "External Dependencies"
        W[Vuetify UI Library]
        X[Vue 3 Composition API]
        Y[LocalStorage API]
        Z[File Download API]
    end

    %% Connections
    E -.->|Uses| P
    J -.->|Uses| R
    R -.->|Validates with| V
    I -.->|Compares to| AA[VITE_ADMIN_SECRET]

    classDef primary fill:#1976d2,color:#fff
    classDef secondary fill:#424242,color:#fff
    classDef external fill:#ff9800,color:#000

    class A,B,C,D primary
    class E,F,G,H,I,J,K,L,M,N,O secondary
    class P,R,U,V secondary
    class W,X,Y,Z,AA external
```

## Architecture Components

### Frontend Layers
- **Presentation Layer**: Vue components with Vuetify UI
- **Composition Layer**: Vue 3 composables for state management
- **Service Layer**: Validation utilities and data persistence

### Key Design Patterns
- **Composition API**: Reactive state management
- **Component Composition**: Modular, reusable components
- **Validation Layer**: Centralized schema validation
- **Working Copy Pattern**: Safe editing with draft persistence

### Data Flow
1. Static JSON loaded → Working copy created → User edits → Validation → Export/Download
2. Optional LocalStorage persistence for draft recovery

## Security Considerations
- Frontend-only authentication with environment variable
- Input validation at all entry points
- No sensitive data in client-side storage

## Deployment Notes
- Static hosting compatible
- JSON replacement via export/import workflow
- Environment variable configuration required
