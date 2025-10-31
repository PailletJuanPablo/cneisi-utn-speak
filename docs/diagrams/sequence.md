# Sequence Diagrams

## Admin Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as Router
    participant L as AdminLoginView
    participant E as Environment
    participant D as AdminDashboardView

    U->>R: Navigate to /admin
    R->>L: Load AdminLoginView
    L->>L: Render login form
    U->>L: Enter secret key
    L->>E: Compare with VITE_ADMIN_SECRET
    alt Secret matches
        E-->>L: Authentication success
        L->>D: Navigate to dashboard
        D->>D: Load AdminDashboardView
        D-->>U: Show admin interface
    else Secret doesn't match
        E-->>L: Authentication failure
        L-->>U: Show error message
    end
```

## CRUD Operation Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant C as Admin Component
    participant V as Validator
    participant E as useCatalogEditor
    participant S as LocalStorage

    U->>C: Click Add/Edit/Delete
    alt Create/Edit
        C->>C: Open form dialog
        U->>C: Fill/modify form data
        C->>V: Validate input
        V-->>C: Validation result
        alt Valid
            C->>E: Call CRUD function
            E->>E: Update working copy
            E->>S: Persist draft (optional)
            E-->>C: Operation success
            C-->>U: Update UI & close dialog
        else Invalid
            V-->>C: Validation errors
            C-->>U: Show error messages
        end
    else Delete
        C->>C: Show confirmation dialog
        U->>C: Confirm deletion
        C->>E: Call delete function
        E->>E: Remove from working copy
        E->>S: Update draft
        E-->>C: Deletion success
        C-->>U: Update UI
    end
```

## Import/Export Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant I as ImportExportPanel
    participant V as Validator
    participant E as useCatalogEditor
    participant F as FileAPI

    U->>I: Click Import
    I->>I: Open file picker
    U->>I: Select JSON file
    I->>I: Read file content
    I->>V: Validate JSON structure
    V-->>I: Validation result
    alt Valid JSON
        I->>E: Import catalog
        E->>E: Replace working copy
        E->>E: Clear existing drafts
        E-->>I: Import success
        I-->>U: Show success & update UI
    else Invalid JSON
        V-->>I: Validation errors
        I-->>U: Show error messages
    end

    U->>I: Click Export
    I->>E: Request current catalog
    E-->>I: Working copy data
    I->>I: Serialize to JSON
    I->>F: Create download blob
    F->>U: Trigger file download
    I-->>U: Show export success
```

## Component Lifecycle Sequence

```mermaid
sequenceDiagram
    participant A as App
    participant R as Router
    participant V as AdminDashboardView
    participant C as useCatalogEditor
    participant S as LocalStorage
    participant L as GroupList/AgentList

    A->>R: App initialization
    R->>V: Route to /admin (authenticated)
    V->>V: Mount dashboard
    V->>C: Initialize composable
    C->>C: Load original catalog
    C->>S: Check for saved drafts
    alt Draft exists
        S-->>C: Load draft data
        C->>C: Restore working copy
    else No draft
        C->>C: Use original data
    end
    C-->>V: Provide reactive state

    V->>L: Render lists
    L->>C: Subscribe to state changes

    loop User interactions
        L->>V: User action (CRUD/reorder)
        V->>C: Execute operation
        C->>C: Update working copy
        C->>S: Save draft (debounced)
        C-->>V: State updated
        V-->>L: Re-render with changes
    end
```

## Validation Flow Sequence

```mermaid
sequenceDiagram
    participant F as Form Component
    participant V as catalogSchema
    participant U as User
    participant E as useCatalogEditor

    U->>F: Enter/modify data
    F->>F: Watch input changes
    F->>V: Validate field
    V->>V: Run validation rules
    alt Valid
        V-->>F: Field valid
        F->>F: Clear error state
        F-->>U: Visual feedback (green)
    else Invalid
        V-->>F: Validation errors
        F->>F: Set error state
        F-->>U: Show error messages
    end

    U->>F: Submit form
    F->>V: Validate entire form
    V->>V: Run all validations
    alt All valid
        V-->>F: Form valid
        F->>E: Execute CRUD operation
        E-->>F: Operation success
        F-->>U: Close dialog & refresh
    else Some invalid
        V-->>F: Form errors
        F->>F: Focus first error
        F-->>U: Show validation summary
    end
```

## Preview Mode Sequence

```mermaid
sequenceDiagram
    participant A as Admin View
    participant M as Main Catalog View
    participant C as useCatalogEditor
    participant U as useAgents

    A->>C: Enable preview mode
    C->>C: Mark working copy as active
    C-->>A: Preview enabled

    M->>U: Request agents data
    U->>U: Check for working copy override
    alt Preview enabled
        U->>C: Request working copy data
        C-->>U: Current working copy
        U->>U: Transform to expected format
    else Preview disabled
        U->>U: Load from static JSON
    end
    U-->>M: Agents data (original or working copy)

    loop Admin changes
        A->>C: Modify catalog
        C->>C: Update working copy
        C-->>M: Reactive update triggers
        M->>U: Re-request data
        U->>C: Get updated working copy
        C-->>U: Latest changes
        U-->>M: Updated data
        M-->>M: Re-render with changes
    end

    A->>C: Disable preview mode
    C->>C: Clear preview flag
    C-->>A: Preview disabled
    M->>U: Next data request
    U->>U: Fall back to static JSON
```
