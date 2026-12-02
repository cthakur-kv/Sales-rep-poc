# Title & Metadata

*   **Feature / System Name:** Onboarding wizard LWC
*   **Spec ID:** US-02
*   **Version:** 1.0
*   **Status:** Draft
*   **Task Type:** Feature
*   **Technology:** Salesforce (Lightning Web Components, Apex, SLDS)
*   **Developer Role:** Full Stack (LWC Frontend & Apex Backend Integration)

# Overview & Purpose
The Onboarding Wizard LWC provides a guided, step-by-step interface to streamline the process of onboarding a single new customer. By breaking the onboarding process into distinct steps with immediate client-side validation, the feature aims to reduce data entry errors and improve the user experience. Upon completion, the wizard submits the collected data to Salesforce via an Apex controller and seamlessly redirects the user to the newly created Account record.

# Goals
*   Provide a guided, intuitive user interface for customer onboarding.
*   Ensure data integrity through strict per-step client-side validation before allowing progression.
*   Automate the transition from data entry to record management by routing the user directly to the created Account.

# Target Users
*   **Internal Salesforce Users:** Sales Representatives, Account Executives, and Customer Success Managers responsible for creating new customer records.

# Stakeholders
*   Sales Operations
*   Customer Success Leadership
*   Salesforce Administrators

# Scope (In / Out)
**In Scope:**
*   Creation of a Lightning Component Tab named "Onboard Customer".
*   Development of the `onboardingWizard` Lightning Web Component (LWC).
*   Implementation of a 6-step progress indicator (`lightning-progress-indicator`).
*   Client-side validation logic for each of the 6 steps.
*   Aggregation of step data into a single JSON payload.
*   Integration with the existing Apex method `OnboardingController.submitOnboarding`.
*   Post-submission UI feedback (SLDS Toast notification).
*   Redirection to the newly created Account record using `lightning/navigation`.

**Out of Scope:**
*   Bulk onboarding of multiple customers simultaneously.
*   Implementation of the internal backend logic within `OnboardingController.submitOnboarding` (this spec covers the LWC-to-Apex contract only).
*   Saving draft progress if the user abandons the wizard mid-flow.

# MoSCoW
*   **Must Have:** Lightning Component Tab, 6-step wizard UI, per-step validation, JSON payload generation, Apex integration, success toast, navigation to Account.
*   **Should Have:** Graceful error handling and display of Apex callout failures.
*   **Could Have:** Loading spinners during the Apex callout to prevent duplicate submissions.
*   **Won't Have:** Save-as-draft functionality, multi-customer onboarding.

# Functional Requirements

*   **FR-01: Lightning Component Tab**
    *   The system must expose the `onboardingWizard` LWC via a Lightning Component Tab labeled "Onboard Customer".
*   **FR-02: Wizard Progress Indicator**
    *   The LWC must display a visual progress indicator representing exactly 6 sequential steps.
    *   The user must be able to see their current position within the 6 steps at all times.
*   **FR-03: Step Navigation & Validation**
    *   The LWC must provide "Next" and "Previous" navigation controls (except "Previous" on Step 1, and "Next" replaced by "Submit" on Step 6).
    *   The system must validate all required fields and input formats on the current step when the user clicks "Next".
    *   The system must block progression to the next step and display standard SLDS field-level errors if validation fails.
*   **FR-04: Payload Generation**
    *   Upon clicking "Submit" on the 6th step, the LWC must aggregate all collected data from the 6 steps into a single JSON string.
*   **FR-05: Apex Integration**
    *   The LWC must pass the generated JSON string to the `@AuraEnabled` Apex method `OnboardingController.submitOnboarding(String payload)`.
*   **FR-06: Post-Submission Actions**
    *   Upon a successful response from the Apex controller (which must return the new Account ID), the LWC must display a standard SLDS Success Toast message.
    *   Immediately following the toast, the LWC must use `NavigationMixin` to redirect the user to the standard Salesforce record view page for the newly created Account.
*   **FR-07: Error Handling**
    *   If the Apex controller returns an error or throws an `AuraHandledException`, the LWC must display an SLDS Error Toast containing the error message and remain on Step 6.

# User Stories

*   **US-02.1: Access the Onboarding Wizard**
    *   **As a** Salesforce User
    *   **I want** to click an "Onboard Customer" tab
    *   **So that** I can launch the onboarding wizard directly from my navigation menu.
*   **US-02.2: Navigate and Validate Steps**
    *   **As a** Salesforce User
    *   **I want** to fill out data across 6 validated steps
    *   **So that** I am guided through the process and prevented from submitting incomplete information.
*   **US-02.3: Submit Customer Data**
    *   **As a** Salesforce User
    *   **I want** to submit my completed data at the final step
    *   **So that** the system can provision the new customer account.
*   **US-02.4: Post-Creation Redirection**
    *   **As a** Salesforce User
    *   **I want** to be automatically redirected to the new Account record after a successful submission
    *   **So that** I can immediately review the record or continue my workflow.

# Inputs/Outputs/Data Flow
*   **Inputs:** User-entered data across the 6 wizard steps (specific fields TBD per Open Questions).
*   **Outputs:**
    *   **To Apex:** A single JSON string containing all step data.
    *   **From Apex:** A string representing the 18-character Salesforce Account ID.
*   **Data Entities Touched:** Account (created via Apex controller).

# Flows

### High-Level Feature Overview
```mermaid
flowchart TD
    A[Lightning Tab: Onboard Customer] --> B[Wizard UI & Progress Indicator]
    B --> C[Step Navigation & Validation]
    C --> D[Data Submission & Apex Integration]
    D --> E[Post-Submission Routing]
```

### Step Navigation & Validation Flow
```mermaid
flowchart TD
    A[User on Step N] --> B{Clicks Next}
    B --> C[Run Client-Side Validation]
    C -->|Pass| D[Save Step State & Advance to Step N+1]
    C -->|Fail| E[Block Navigation & Show Field Errors]
    A --> F{Clicks Previous}
    F --> G[Load State for Step N-1]
```

### Data Submission Flow
```mermaid
flowchart TD
    A[User on Step 6] --> B{Clicks Submit}
    B --> C[Validate Step 6]
    C -->|Pass| D[Show Loading Spinner]
    C -->|Fail| E[Show Field Errors]
    D --> F[Generate JSON Payload]
    F --> G[Call OnboardingController.submitOnboarding]
    G --> H{Apex Response}
    H -->|Success: Returns Account ID| I[Hide Spinner]
    I --> J[Show Success Toast]
    J --> K[NavigationMixin to Account Record]
    H -->|Error / Exception| L[Hide Spinner]
    L --> M[Show Error Toast]
    M --> N[Remain on Step 6]
```

# Edge Cases & Error States
*   **Validation Failures:** If a user attempts to proceed with invalid or missing data, the standard `lightning-input` validation mechanisms (e.g., `reportValidity()`) will trigger, highlighting the specific fields in red and blocking navigation.
*   **Apex Callout Failure:** If the Apex method fails (e.g., validation rules on the backend, network timeout, unhandled exception), the LWC catches the error, displays a descriptive Error Toast, and leaves the user on Step 6 with their data intact so they can correct it and retry.
*   **Duplicate Submission Prevention:** The "Submit" button must be disabled and a loading spinner displayed while the Apex callout is in flight to prevent the user from clicking submit multiple times.
*   **Direct Step Jumping:** The progress indicator should be read-only (or step-jumping disabled) to force the user to use the "Next" buttons, ensuring validation runs sequentially.

# Acceptance Criteria

*   **Given** the user has access to the "Onboard Customer" Lightning Component Tab
    **When** they click the tab
    **Then** the `onboardingWizard` LWC loads, displaying Step 1 of a 6-step progress indicator.
*   **Given** the user is on any step from 1 to 5
    **When** they click "Next" with invalid or missing required data
    **Then** the component displays field-level errors and does not advance to the next step.
*   **Given** the user is on any step from 1 to 5
    **When** they click "Next" with valid data
    **Then** the component advances to the next step and updates the progress indicator.
*   **Given** the user is on Step 6 with valid data
    **When** they click "Submit"
    **Then** the component disables the Submit button, shows a loading state, and sends a JSON payload to `OnboardingController.submitOnboarding`.
*   **Given** the Apex controller successfully processes the submission
    **When** it returns an Account ID
    **Then** the LWC displays a Success Toast and immediately navigates the user to the standard view page of that Account ID.
*   **Given** the Apex controller encounters an error during submission
    **When** it returns an error or throws an exception
    **Then** the LWC hides the loading state, displays an Error Toast with the failure reason, and keeps the user on Step 6.

# Non-Functional Requirements
*   **Performance:** The LWC must render within standard Salesforce Lightning performance guidelines (Time to Interact < 2 seconds).
*   **UI/UX:** The component must strictly adhere to the Salesforce Lightning Design System (SLDS) for all typography, spacing, buttons, inputs, and progress indicators.
*   **Accessibility:** All inputs must have associated labels, and error states must be readable by screen readers in accordance with WCAG 2.1 AA standards (handled natively by standard `lightning-*` base components).

# Assumptions
*   The Apex method `OnboardingController.submitOnboarding(String payload)` is already defined, or will be defined by the backend developer, and is responsible for parsing the JSON and performing the DML operations.
*   The Apex method returns a valid 18-character Salesforce Account ID upon success.
*   The user's profile has the necessary permissions to access the Apex class and the Lightning Component Tab.

# Dependencies
*   **Backend:** `OnboardingController` Apex class must be deployed to the target environment.
*   **Salesforce Platform:** `lightning/navigation` and `lightning/platformShowToastEvent` modules.

# Open Questions
*   **Step Definitions:** What are the exact fields, data types, and requirement statuses for each of the 6 steps?
*   **JSON Schema:** What is the exact expected structure/schema of the JSON payload that `OnboardingController.submitOnboarding` expects to receive?
*   **State Management:** If the user navigates away from the "Onboard Customer" tab mid-process and returns, should the wizard reset to Step 1, or is state preservation required? (Assumed reset to Step 1 for this spec).

# Success Metrics
*   **Adoption:** 100% of new customer onboardings are initiated via the "Onboard Customer" tab within 30 days of launch.
*   **Data Quality:** 0% backend validation errors or missing required fields for records created via the wizard.
*   **Efficiency:** Average time to complete the onboarding data entry is reduced compared to the legacy process.