# State Diagrams

## Catalog Editor State Machine

```mermaid
stateDiagram-v2
    [*] --> Uninitialized

    Uninitialized --> LoadingOriginal: loadAgents()
    LoadingOriginal --> OriginalLoaded: Success
    LoadingOriginal --> LoadError: Network Failure

    LoadError --> LoadingOriginal: retryLoad()
    LoadError --> [*]: Give up

    OriginalLoaded --> WorkingCopy: createWorkingCopy()
    WorkingCopy --> DraftLoaded: loadDraft()

    DraftLoaded --> WorkingCopy: mergeDraft()
    WorkingCopy --> DraftSaved: saveDraft()

    WorkingCopy --> Validating: validateOperation()
    Validating --> Valid: Validation Success
    Validating --> Invalid: Validation Failure

    Valid --> OperationApplied: applyOperation()
    Invalid --> WorkingCopy: Show Errors

    OperationApplied --> WorkingCopy: Update State

    WorkingCopy --> Exporting: exportCatalog()
    Exporting --> Exported: Download Success
    Exporting --> ExportError: Download Failure

    ExportError --> WorkingCopy: Retry Export

    WorkingCopy --> Importing: importCatalog()
    Importing --> ImportValidating: Parse JSON
    ImportValidating --> ImportValid: Schema Valid
    ImportValidating --> ImportInvalid: Schema Invalid

    ImportValid --> Imported: Replace Working Copy
    ImportInvalid --> WorkingCopy: Show Errors

    Imported --> WorkingCopy: Clear Drafts

    WorkingCopy --> PreviewEnabled: enablePreview()
    PreviewEnabled --> PreviewDisabled: disablePreview()
    PreviewDisabled --> WorkingCopy

    DraftSaved --> WorkingCopy
    Exported --> WorkingCopy
    Imported --> WorkingCopy

    note right of DraftSaved
        Auto-save every 5 seconds
        or after operations
    end note

    note right of PreviewEnabled
        Main catalog shows working copy
        instead of original JSON
    end note

    note right of Exported
        Triggers file download
        Shows success message
    end note
```

## Authentication State Machine

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated

    Unauthenticated --> CheckingAuth: Route to /admin
    CheckingAuth --> Authenticated: Valid secret in session
    CheckingAuth --> Unauthenticated: No valid session

    Unauthenticated --> Authenticating: Submit secret
    Authenticating --> Authenticated: Secret matches VITE_ADMIN_SECRET
    Authenticating --> AuthenticationFailed: Secret doesn't match

    AuthenticationFailed --> Unauthenticated: Clear form
    Authenticated --> Authorized: Load dashboard

    Authorized --> Unauthenticated: Logout / Session expiry
    Authorized --> [*]: Navigate away

    note right of Authenticated
        Store session token
        Redirect to dashboard
    end note

    note right of AuthenticationFailed
        Show error message
        Keep form open for retry
    end note

    note right of Authorized
        Full admin access
        Maintain session
    end note
```

## Form Validation State Machine

```mermaid
stateDiagram-v2
    [*] --> EmptyForm

    EmptyForm --> Filling: User input
    Filling --> FieldValidating: Field blur/change
    Filling --> Submitting: Submit attempt

    FieldValidating --> FieldValid: Validation passes
    FieldValidating --> FieldInvalid: Validation fails

    FieldValid --> Filling
    FieldInvalid --> Filling: Show field error

    Submitting --> FormValidating: Check all fields
    FormValidating --> FormValid: All validations pass
    FormValidating --> FormInvalid: Some validations fail

    FormValid --> SubmittingCRUD: Call CRUD operation
    FormInvalid --> Filling: Focus first error

    SubmittingCRUD --> SubmitSuccess: Operation succeeds
    SubmittingCRUD --> SubmitError: Operation fails

    SubmitSuccess --> [*]: Close dialog & refresh
    SubmitError --> Filling: Show operation error

    Filling --> EmptyForm: Reset form
    FieldInvalid --> EmptyForm: Cancel operation

    note right of FieldValidating
        Real-time validation
        Debounced for performance
    end note

    note right of FormValidating
        Comprehensive validation
        Cross-field rules
    end note

    note right of SubmittingCRUD
        Async operation
        Loading states shown
    end note
```

## Component Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> Unmounted

    Unmounted --> Mounting: Route navigation
    Mounting --> Mounted: Component created

    Mounted --> Loading: Data initialization
    Loading --> Loaded: Data fetched successfully
    Loading --> LoadFailed: Data fetch failed

    Loaded --> Idle: Ready for interaction
    LoadFailed --> Retrying: Retry loading
    Retrying --> Loaded: Retry success
    Retrying --> LoadFailed: Retry failed

    Idle --> Editing: User interaction
    Editing --> Validating: Save attempt
    Validating --> Saved: Validation & save success
    Validating --> ValidationFailed: Validation failed

    Saved --> Idle: Reset state
    ValidationFailed --> Editing: Show errors

    Idle --> Unmounting: Route change
    Editing --> Unmounting: Route change
    Loaded --> Unmounting: Route change
    LoadFailed --> Unmounting: Route change

    Unmounting --> Unmounted: Cleanup complete

    note right of Loading
        Show loading indicators
        Disable user interactions
    end note

    note right of Editing
        Enable form controls
        Track unsaved changes
    end note

    note right of Validating
        Show validation feedback
        Prevent multiple submissions
    end note
```

## Import/Export Operation States

```mermaid
stateDiagram-v2
    [*] --> Ready

    Ready --> FileSelecting: Click import
    FileSelecting --> FileSelected: File chosen
    FileSelected --> FileReading: Read file content

    FileReading --> FileRead: Read success
    FileReading --> FileReadError: Read failure

    FileRead --> ParsingJSON: Parse content
    ParsingJSON --> ParseSuccess: Valid JSON
    ParsingJSON --> ParseError: Invalid JSON

    ParseSuccess --> ValidatingSchema: Schema validation
    ValidatingSchema --> SchemaValid: Passes validation
    ValidatingSchema --> SchemaInvalid: Fails validation

    SchemaValid --> Importing: Replace working copy
    Importing --> ImportSuccess: Import complete

    ImportSuccess --> Ready: Reset state

    FileReadError --> Ready: Show error
    ParseError --> Ready: Show error
    SchemaInvalid --> Ready: Show validation errors

    Ready --> Exporting: Click export
    Exporting --> Serializing: Create JSON string
    Serializing --> Serialized: Serialization complete

    Serialized --> CreatingBlob: Create download blob
    CreatingBlob --> BlobCreated: Blob ready

    BlobCreated --> Downloading: Trigger download
    Downloading --> DownloadSuccess: Download complete

    DownloadSuccess --> Ready: Show success

    CreatingBlob --> BlobError: Blob creation failed
    BlobError --> Ready: Show error

    note right of FileReading
        Async file reading
        Progress indication
    end note

    note right of ValidatingSchema
        Against catalogSchema
        Detailed error reporting
    end note

    note right of Importing
        Atomic operation
        Backup previous state
    end note
```

## Application State Hierarchy

```mermaid
stateDiagram-v2
    [*] --> Application

    state Application as "Application State" as A
    state Authentication as "Auth State" as Auth
    state Catalog as "Catalog State" as Cat
    state UI as "UI State" as UI

    A --> Auth
    A --> Cat
    A --> UI

    state Auth {
        [*] --> Unauthenticated
        Unauthenticated --> Authenticating: login attempt
        Authenticating --> Authenticated: success
        Authenticating --> Unauthenticated: failure
        Authenticated --> Unauthenticated: logout

        Authenticated --> [*]
    }

    state Cat {
        [*] --> NoData
        NoData --> Loading: load catalog
        Loading --> Original: load success
        Loading --> Error: load failure

        Original --> Working: create working copy
        Working --> Modified: user edits
        Modified --> Validated: validation passes
        Modified --> Invalid: validation fails

        Validated --> Exported: export operation
        Exported --> Working

        Invalid --> Working: fix errors
        Error --> Original: retry

        Working --> [*]
        Modified --> [*]
        Validated --> [*]
        Invalid --> [*]
        Exported --> [*]
    }

    state UI {
        [*] --> Idle
        Idle --> Loading: async operation
        Loading --> Success: operation success
        Loading --> Error: operation failure

        Idle --> Editing: user interaction
        Editing --> Validating: save attempt
        Validating --> Saved: save success
        Validating --> ValidationError: validation failure

        Success --> Idle
        Error --> Idle
        Saved --> Idle
        ValidationError --> Editing

        Editing --> [*]
        Loading --> [*]
        Validating --> [*]
    }

    note right of A
        Top-level application state
        Manages auth, catalog, and UI states
    end note

    note right of Auth
        Session management
        Route protection
    end note

    note right of Cat
        Data persistence
        Validation state
        Working copy management
    end note

    note right of UI
        User feedback
        Loading states
        Error handling
    end note
```
