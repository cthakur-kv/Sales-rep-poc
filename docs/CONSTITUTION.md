# Sales Rep Onboarding POC Constitution
Version: 1.0.0

**Authority Declaration:** This constitution is the supreme engineering authority for the Sales Rep Onboarding POC project. All code, architecture decisions, and AI-generated contributions must strictly adhere to these rules.

## Mission
To provide a seamless, guided, and bulk-capable B2B customer onboarding experience for internal sales reps on the Salesforce platform, ensuring data integrity, correct B2B Commerce data model alignment, and robust error handling for bulk operations.

## Core Values
*   **Correctness over speed**
*   **Security over convenience**
*   **Simplicity over cleverness**
*   **Maintainability over shortcuts**
*   **Observability over assumptions**
*   **Explicitness over magic**
*   **Automation over manual processes**
*   **Testing over trust**

## Technology Stack (Required / Forbidden)
*   **Primary Technology:** Salesforce Core Platform (Sales Cloud + B2B Commerce)
*   **Required Technologies:** Apex, Lightning Web Components (LWC), JavaScript (ES6+), HTML, Tailwind CSS, SFDX / Salesforce CLI.
*   **Forbidden Technologies:** Plain/Unstructured JavaScript (must use strict ES6+ modules/classes), Unmaintained dependencies.
*   **Compatibility Targets:** Modern browsers supported by Salesforce Lightning Experience.

*(Assumption: Tailwind CSS requires specific static resource or Lightning Web Security configuration to work within LWC; it is assumed this build step is acceptable for the POC.)*

## Repository Structure
The project follows the standard Salesforce DX (SFDX) repository structure:
```text
force-app/main/default/
├── applications/       # Lightning Console App definitions
├── classes/            # Apex Controllers, Services, Selectors, Batch, Queueable
├── flexipages/         # Lightning Record/App Pages
├── lwc/                # Lightning Web Components
├── objects/            # Custom Objects (e.g., Staging objects)
├── permissionsets/     # Security definitions
└── triggers/           # Apex Triggers (minimal, delegating to handler classes)
```

## Language/Code Standards
*   **Apex:**
    *   Must use a Service Layer design pattern to separate business logic from controllers and triggers.
    *   All classes must be explicitly bulkified.
    *   Naming: `PascalCase` for classes/methods, `camelCase` for variables. Suffixes required (e.g., `*Service`, `*Controller`, `*Batch`).
*   **JavaScript (LWC):**
    *   Strict mode enforced.
    *   Naming: `kebab-case` for component folders/files, `camelCase` for properties and functions.
*   **Component/File Size Limits:** 300 lines target, 500 mandatory refactor.

## Frontend Standards
*   **UI Framework & Rendering Model:** Lightning Web Components (LWC) running in a Lightning Console App.
*   **State Management Preference Order:** 
    1. LWC reactive properties (`@track`, `@api`)
    2. Lightning Data Service (LDS) / `@wire` adapters
    3. Imperative Apex calls for complex state/mutations
    *(Assumption: Default React/Zustand stack replaced with idiomatic LWC state management).*
*   **Styling Approach:** Tailwind CSS combined with standard Salesforce Lightning Design System (SLDS) where native components are used.

## Backend/API & Validation Standards
*   **Architecture:** 
    *   Guided Wizard: Imperative Apex calls from LWC to a dedicated Service Layer.
    *   Bulk Upload: LWC passes CSV data to Staging Objects (`Staging_Customer__c`); Batch Apex processes staging records.
*   **API Response Contract:** All `@AuraEnabled` Apex methods must return a standardized wrapper class:
    ```java
    public class AuraResponse {
        @AuraEnabled public Boolean isSuccess;
        @AuraEnabled public Object data;
        @AuraEnabled public String errorMessage;
        @AuraEnabled public String errorCode;
    }
    ```
    *(Assumption: Default ASDF JSON envelope replaced with idiomatic Apex wrapper class).*
*   **Input/Output Validation Rules:** Validate all LWC inputs before Apex invocation. Validate all staging object records in Batch Apex before processing.
*   **Validation Library:** Native LWC JS validation and Apex Service Layer validation. *(Assumption: Zod replaced with native platform validation as Zod cannot run in Apex).*

## Error Handling
*   **Categories:** `VALIDATION_ERROR`, `AUTHENTICATION_ERROR`, `AUTHORIZATION_ERROR`, `BUSINESS_ERROR`, `EXTERNAL_SERVICE_ERROR`, `INFRASTRUCTURE_ERROR`, `UNKNOWN_ERROR`.
*   **Bulk Processing:** Batch Apex must implement `Database.Stateful` (if needed for summary) and track per-row error results on the Staging Object (e.g., `Status__c = 'Error'`, `Error_Message__c`).
*   **Mixed DML:** User creation (webstore buyer users) must be isolated in a `Queueable` Apex class to prevent Mixed DML exceptions.

## Logging
*   **Required Structured Log Fields:** `event`, `timestamp`, `requestId`, `userId`, `metadata`.
*   **Implementation:** Errors caught in Batch Apex, Queueables, or top-level Service methods must be written to a custom `Error_Log__c` object for persistence and observability.

## Security
*   **Authentication & Authorization Location:** Handled natively by Salesforce session and platform security.
*   **Data Security:** 
    *   Account OWD is Public Read Only.
    *   Reps edit only their own accounts; managers edit team accounts via Role Hierarchy.
    *   Apex must enforce ownership checks for Buyer Groups and Price Books.
    *   All `@AuraEnabled` controllers must use `with sharing`.
*   **Secrets Handling:** Use Named Credentials or Custom Metadata Types. Never commit secrets to the repository. *(Assumption: Environment variables replaced with Salesforce secure storage).*
*   **Dependency Policy:** Must pass security scan, must pass license review, must be maintained. Prefer building over adding a dependency when smaller.

## Accessibility
*   **Compliance Level:** WCAG 2.2 AA.
*   **Implementation:** Use standard `lightning-*` base components where possible, as they have built-in SLDS accessibility compliance.

## Performance
*   **Performance Budgets:** Experienced Page Time (EPT) < 2.5s for the LWC Wizard. *(Assumption: Web Vitals replaced with Salesforce EPT metric).*
*   **Data Fetching:** Use `@wire` for cacheable reads to utilize Lightning Data Service caching.

## Testing
*   **Minimum Coverage:** 85% minimum for all Apex code (overriding standard 80% default per project brief), 95% for critical business logic (Service Layer).
*   **Required Test Types:** 
    *   Apex Unit Tests (testing bulkification, positive/negative cases, and user context via `System.runAs`).
    *   LWC Jest Tests (testing component rendering and imperative Apex mocking).

## CI/CD
*   **CI Gates per PR:** 
    *   SFDX Scanner (Linting for JS/Apex)
    *   Apex Unit Tests execution
    *   LWC Jest Tests execution
    *   Successful validation deployment to a scratch org or sandbox.
    *(Assumption: Typecheck replaced with SFDX Scanner/Apex compilation).*

## Documentation
*   **Code Documentation:** ApexDoc for all public/global classes and methods. JSDoc for LWC JavaScript functions.
*   **Project Documentation:** A `README.md` detailing SFDX setup instructions, Tailwind build steps, and the B2B Commerce data model mapping used in the POC.

## Observability
*   **Requirements:** Monitor Batch Apex jobs via Salesforce Setup (Apex Jobs). Monitor custom `Error_Log__c` records for asynchronous failures. Use `System.debug` strictly for development, relying on persistent logs for POC evaluation.

## AI Development Rules
*   **AI-generated code policy:** AI code is UNTRUSTED — must be reviewed, tested, and validated before merge.
*   **Agent restrictions (each without human approval):** 
    *   May NOT deploy to production.
    *   May NOT rotate credentials.
    *   May NOT modify infrastructure or core Salesforce metadata outside the POC scope.
    *   May NOT approve pull requests.

## Prompt/MCP/RAG Standards
*   Prompts must be version-controlled, documented, and tested.
*   Prompt changes require review.
*   MCP integrations must be least-privilege, auditable, and revocable.
*   RAG sources must be trusted, versioned, and source-attributed.

## Code Review Standards
*   **Questions every PR must answer:** 
    *   What changed? 
    *   Why? 
    *   Risks? 
    *   Rollback plan? 
    *   Testing evidence?

## Git Standards
*   **Branch conventions:** `feature/*`, `bugfix/*`, `hotfix/*`, `chore/*`.
*   **Commit types:** `feat`, `fix`, `refactor`, `test`, `docs`, `perf`, `chore`.

## Dependency Rules
*   Must pass security scan.
*   Must pass license review.
*   Must be maintained.
*   Prefer building over adding a dependency when smaller.

## Definition of Done
*   Requirements implemented.
*   Apex and LWC Tests written.
*   Tests passing (85%+ Apex coverage met).
*   SFDX Scanner (Lint) passing.
*   Security review completed (Sharing and Ownership checks verified).
*   Documentation updated.
*   Accessibility validated.
*   Performance validated.
*   Code reviewed.

## Non-Negotiable Rules (NEVER / ALWAYS)
*   **NEVER** perform DML or SOQL inside a `for` loop.
*   **NEVER** use `without sharing` in an `@AuraEnabled` controller unless explicitly required and documented for a system-level bypass.
*   **ALWAYS** use a `Queueable` class for User creation to avoid Mixed DML exceptions.
*   **ALWAYS** return the standardized `AuraResponse` wrapper from LWC-facing Apex methods.
*   **ALWAYS** track per-row success/failure in Batch Apex processing CSV staging records.

## Amendment Process
Written proposal → architecture review → team approval → version increment.