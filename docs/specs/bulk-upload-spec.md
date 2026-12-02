# Bulk Upload
**ID**: US-03
**Version**: 1.0
**Status**: Draft
**Type**: Feature

## Overview & Purpose
This feature provides a robust, asynchronous bulk upload mechanism to create onboarding-related records (Account, Contact, Address, Contract Price) from CSV files. By replacing manual data entry with an automated batch process, it accelerates the onboarding workflow. It ensures data integrity by processing records in isolated batches, providing real-time status polling, and generating explicit row-level error logs for any failed records.

## Goals
*   Enable users to mass-create Account, Contact, Address, and Contract Price records via CSV uploads.
*   Ensure system stability and adherence to Salesforce governor limits by processing data asynchronously using Batch Apex.
*   Provide clear, actionable feedback to users through real-time UI polling and downloadable error reports for failed rows.

## Target Users
*   **Onboarding Specialists**: Primary users who receive data from new clients and need to upload it into Salesforce.
*   **System Administrators**: Users who may need to troubleshoot failed batches or update the static resource CSV templates.

## Stakeholders
*   Sales Operations
*   Customer Success / Onboarding Leadership

## Scope (In / Out)
**In Scope**:
*   Lightning Component Tab named "Bulk Upload".
*   LWC `bulkUpload` handling file parsing, preview, upload initiation, status polling, and error downloading.
*   CSV templates for Account, Contact, Address, and Contract Price stored as Salesforce Static Resources.
*   Apex Controller `OnboardingController` with methods `createBatch` and `getBatchStatus`.
*   Apex Batch class `OnboardingStagingBatch` executing with a scope size of 200.
*   Integration with existing `OnboardingService` for actual record creation.
*   Tracking batch progress and results via the `Onboarding_Batch__c` custom object.

**Out of Scope**:
*   Support for file formats other than CSV (e.g., `.xlsx`, `.xml`).
*   Cross-object relational inserts within a single CSV file (each file maps to one specific template/object).
*   Synchronous processing of files.

## MoSCoW
*   **Must Have**: CSV template downloads, client-side CSV parsing, asynchronous Batch Apex processing (scope 200), `Onboarding_Batch__c` tracking, row-level error reporting.
*   **Should Have**: Client-side data preview before submission, real-time UI polling for batch status.
*   **Could Have**: Drag-and-drop file upload interface.
*   **Won't Have**: Automated data transformation or cleansing beyond standard field mapping.

## Functional Requirements
*   **FR-01: CSV Template Access**: The system must provide download links for predefined CSV templates (Account, Contact, Address, Contract Price) sourced from Static Resources.
*   **FR-02: File Parsing & Preview**: The LWC must parse the selected CSV file client-side and display a tabular preview of the first 5-10 rows to the user before upload.
*   **FR-03: Batch Initiation**: Upon user confirmation, the LWC must call `OnboardingController.createBatch` to create an `Onboarding_Batch__c` record and enqueue `OnboardingStagingBatch`.
*   **FR-04: Asynchronous Processing**: `OnboardingStagingBatch` must process the data in chunks of 200, delegating the actual DML operations to `OnboardingService`.
*   **FR-05: Status Polling**: The LWC must periodically call `OnboardingController.getBatchStatus` to update the UI with the current processing status (Queued, Processing, Completed, Failed) and record counts.
*   **FR-06: Error Handling & Logging**: If any rows fail during `OnboardingService` execution, the batch must update `Onboarding_Batch__c` with error counts and generate a downloadable error log (CSV format) containing the original row data and the specific error message.

## UI & Screens

### Bulk Upload Tab
**Layout**:
*   Standard Lightning page layout (single column).
*   **Header**: Page title area at the top.
*   **Content Column**: 
    *   Top section: Template download links.
    *   Middle section: File upload input and Preview data table.
    *   Bottom section: Status indicator, Progress metrics, and Action buttons.

**Components**:
*   **Heading**: "Bulk Upload" (SLDS text-heading_large).
*   **Text**: "Download a template to get started:"
*   **Links**: "Account Template", "Contact Template", "Address Template", "Contract Price Template".
*   **Input**: `lightning-file-upload` component with label "Upload CSV File" and accepted formats `.csv`.
*   **Data Table**: `lightning-datatable` showing parsed CSV columns and rows (visible only during Preview state).
*   **Button**: "Upload" (Brand variant, text: "Upload").
*   **Progress Indicator**: `lightning-spinner` or custom progress bar showing batch status.
*   **Text (Metrics)**: "Total Rows: [X] | Success: [Y] | Errors: [Z]" (visible during and after processing).
*   **Button**: "Download Errors" (Destructive or Neutral variant, text: "Download Errors", visible only if Errors > 0).

**Visual Style as observed**:
*   Follows Salesforce Lightning Design System (SLDS).
*   Standard SLDS card styling (`slds-card`) with white background, standard borders, and rounded corners.
*   Brand color (approx. `#0176D3`) for primary actions ("Upload").
*   Typography hierarchy uses standard SLDS font weights and sizes.

**States**:
*   **Empty**: Only templates and file upload input are visible.
*   **Preview**: File selected; data table displays parsed rows; "Upload" button is enabled.
*   **Loading/Polling**: "Upload" button disabled; spinner active; status text updates dynamically.
*   **Success**: Spinner hidden; metrics show Total Rows = Success; "Download Errors" button hidden.
*   **Partial Success / Error**: Spinner hidden; metrics show Errors > 0; "Download Errors" button visible.

## User Stories

*   **US-01: Download Templates**
    *   *As an* Onboarding Specialist
    *   *I want* to download CSV templates for different objects
    *   *So that* I can format my data correctly before uploading.
*   **US-02: Preview Data**
    *   *As an* Onboarding Specialist
    *   *I want* to preview the parsed CSV data in the browser
    *   *So that* I can visually verify the columns and data map correctly before committing the upload.
*   **US-03: Process Data Asynchronously**
    *   *As an* Onboarding Specialist
    *   *I want* the system to process my uploaded file in the background while showing me the progress
    *   *So that* I can upload large files without the browser timing out or freezing.
*   **US-04: Handle Row-Level Errors**
    *   *As an* Onboarding Specialist
    *   *I want* to see exactly which rows failed and download an error report
    *   *So that* I can fix the specific bad data and re-upload only the failed records.

## Inputs, Outputs & Data Flow
**Inputs**:
*   User-provided `.csv` files matching the static resource templates.

**Outputs**:
*   Created records in Salesforce (Account, Contact, Address, Contract Price).
*   `Onboarding_Batch__c` record tracking the job.
*   Error CSV file (generated dynamically or stored as a Salesforce File linked to the batch).

**Data Flow**:
1.  User selects CSV in LWC `bulkUpload`.
2.  LWC parses CSV client-side (using a library like PapaParse or custom JS).
3.  User clicks Upload; LWC sends JSON string or ContentDocumentId to `OnboardingController.createBatch`.
4.  Controller creates `Onboarding_Batch__c` (Status = 'Queued') and calls `Database.executeBatch(new OnboardingStagingBatch(...), 200)`.
5.  LWC initiates polling via `OnboardingController.getBatchStatus`.
6.  `OnboardingStagingBatch.execute` passes chunks of 200 to `OnboardingService`.
7.  `OnboardingService` performs `Database.insert(records, false)` to allow partial success.
8.  Batch updates `Onboarding_Batch__c` with success/error counts and appends error details.
9.  LWC polling detects 'Completed' status, stops polling, and displays final counts and error download button if applicable.

## Flows

```mermaid
flowchart TD
    A[Bulk Upload Tab] --> B[Template Download]
    A --> C[File Selection & Preview]
    C --> D[Upload & Batch Initiation]
    D --> E[Status Polling]
    E --> F[Results & Error Download]
```

### Upload & Batch Initiation
```mermaid
flowchart TD
    A[User clicks Upload] --> B{Is data valid client-side?}
    B -- No --> C[Show UI Error]
    B -- Yes --> D[Call OnboardingController.createBatch]
    D --> E[Create Onboarding_Batch__c record]
    E --> F[Enqueue OnboardingStagingBatch]
    F --> G[Return Batch ID to LWC]
    G --> H[Start Polling]
```

### Asynchronous Processing & Error Handling
```mermaid
flowchart TD
    A[Batch Execute Method] --> B[Pass 200 rows to OnboardingService]
    B --> C[Attempt DML Insert]
    C --> D{Any failures?}
    D -- Yes --> E[Log errors to Onboarding_Batch__c]
    D -- No --> F[Increment Success Count]
    E --> G[Increment Error Count]
    F --> H[Batch Finish Method]
    G --> H
    H --> I[Mark Onboarding_Batch__c as Completed]
```

## Edge Cases & Error States
*   **File Size Exceeds Limits**: If the CSV is too large for client-side parsing or Apex heap limits, the LWC must catch this immediately and display an error: "File size exceeds maximum allowed limit. Please split the file."
*   **Invalid CSV Format**: If the uploaded file lacks required headers matching the template, the LWC preview must fail gracefully and prompt the user to use the provided templates.
*   **Total Batch Failure**: If `OnboardingService` throws an unhandled exception, the batch `finish` method must catch it, mark `Onboarding_Batch__c` as 'Failed', and the LWC must display a system error message.
*   **Network Disconnect During Polling**: If the user's browser loses connection, the LWC should display a warning ("Connection lost. Batch is still processing in the background.") but the Apex batch must continue processing uninterrupted.

## Acceptance Criteria

**Given** the user is on the Bulk Upload tab
**When** they click a template link (e.g., Account Template)
**Then** a CSV file with the correct headers is downloaded to their local machine.
*(Validates FR-01, US-01)*

**Given** the user has selected a valid CSV file
**When** the file is loaded into the `bulkUpload` LWC
**Then** a data table appears showing a preview of the parsed rows and columns.
*(Validates FR-02, US-02, Bulk Upload Tab - Preview State)*

**Given** a user uploads a 20-row CSV file where 18 rows are valid and 2 rows contain invalid data (e.g., missing required fields)
**When** the batch processing completes
**Then** exactly 18 records are created in the database,
**And** the `Onboarding_Batch__c` record is updated to show 18 successes and 2 errors,
**And** the UI displays 2 clear errors and provides a "Download Errors" button.
*(Validates FR-04, FR-05, FR-06, US-04, Bulk Upload Tab - Partial Success State)*

**Given** the user clicks "Download Errors" after a partially successful batch
**When** the file is generated
**Then** the downloaded CSV contains the 2 failed rows along with an appended column detailing the specific Salesforce DML error message for each row.
*(Validates FR-06, US-04)*

## Non-Functional Requirements
*   **Performance**: The system must handle CSV files up to standard Salesforce heap/file limits by utilizing Batch Apex with a scope of 200 to strictly avoid CPU time and DML governor limits.
*   **Usability**: The UI must strictly adhere to the Salesforce Lightning Design System (SLDS) for a native look and feel.
*   **Security**: Apex controllers and services must enforce Object-Level Security (CRUD) and Field-Level Security (FLS) using `WITH SECURITY_ENFORCED` or equivalent checks before performing DML.

## Assumptions
*   **Platform**: The solution is built natively on Salesforce utilizing Lightning Web Components (LWC) and Apex.
*   **Object Definitions**: `Address` refers to either a custom `Address__c` object or standard `ContactPointAddress` (as standard Account/Contact compound address fields cannot be inserted directly as standalone records). `Contract Price` refers to a custom object (e.g., `Contract_Price__c`).
*   **Service Layer**: The `OnboardingService` class already exists, is bulkified, and returns a list of `Database.SaveResult` or custom wrapper objects that allow the batch class to identify exactly which rows failed.
*   **Error Storage**: Errors are stored either as a JSON string in a Long Text Area on `Onboarding_Batch__c` or as a Salesforce File (ContentDocument) attached to the batch record, which the LWC retrieves to generate the error CSV.

## Dependencies
*   Availability and bulkification of the `OnboardingService` Apex class.
*   Creation of the `Onboarding_Batch__c` custom object with appropriate tracking fields (Total_Rows__c, Success_Count__c, Error_Count__c, Status__c).
*   Creation of the four CSV templates as Static Resources.

## Open Questions
*   What is the maximum expected file size (in MB or row count) for a single upload? (This determines if we can pass data directly to the controller or if we must upload as a `ContentVersion` first).
*   Should the error log be stored permanently as a Salesforce File attached to `Onboarding_Batch__c` for auditing, or generated on-the-fly in the client and discarded?
*   Are there any specific duplicate matching rules that `OnboardingService` needs to bypass or enforce during this bulk upload?

## Success Metrics
*   **Error Resolution**: 100% of failed rows generate an accurate, downloadable error message.
*   **Efficiency**: 50% reduction in time spent by Onboarding Specialists entering data compared to manual UI entry.
*   **System Stability**: 0 governor limit exceptions thrown during batch processing of files up to the agreed maximum size.