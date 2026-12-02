# Onboarding Apex Service Layer

**Spec ID**: SPEC-ONB-001
**Version**: 1.0
**Status**: Draft
**Task Type**: Feature

## Overview & Purpose
This specification defines a centralized Apex service layer for B2B customer onboarding in Salesforce. Currently, onboarding logic may be fragmented or prone to partial data creation. The purpose of this feature is to provide a single, robust, transactional service that creates all necessary B2B onboarding records (Accounts, Buyer Groups, Contacts, Pricing, etc.) in one operation. This service will act as the single source of truth for onboarding data creation, consumed by both the frontend UI wizard and backend bulk upload processes.

## Goals
*   Provide a single, reusable Apex service for all B2B customer onboarding.
*   Ensure 100% transactional integrity (all-or-nothing record creation) to prevent orphaned or partial customer data.
*   Enforce strict security and sharing models, ensuring users cannot modify pricing or buyer groups they do not own or have access to.

## Target Users
*   **Sales Representatives / Account Managers**: Trigger the service via the frontend Onboarding Wizard.
*   **System Administrators / Integration Users**: Trigger the service via Bulk Upload processes.

## Stakeholders
*   Sales Operations
*   B2B Commerce Administrator
*   Development Team (Frontend and Integration)

## Scope (In / Out)

**In Scope:**
*   `OnboardingRequest` Apex wrapper class.
*   `OnboardingService` Apex class declared `with sharing`.
*   `OnboardingController` Apex class with `@AuraEnabled` methods.
*   Creation and linking of: Account (and subsidiaries), BuyerAccount, BuyerGroup, WebStoreBuyerGroup, CommerceEntitlementBuyerGroup, BuyerGroupMember, ContactPointAddress, Contacts, Pricebook2, PricebookEntry, BuyerGroupPricebook.
*   Database Savepoint and Rollback logic.
*   Duplicate checking logic.
*   Security enforcement (`assertCanEdit`) utilizing `UserRecordAccess`.
*   Apex Unit Tests achieving 85%+ coverage.

**Out of Scope:**
*   Frontend UI/UX development (LWC/Aura components for the wizard).
*   External middleware configuration for the bulk upload tool.
*   Modifications to standard Salesforce object schemas or custom fields.

## MoSCoW Prioritization
*   **Must Have**: `OnboardingRequest` wrapper, `OnboardingService` with transactional rollback, `OnboardingController`, creation of all specified B2B records, `UserRecordAccess` checks, duplicate prevention, 85%+ test coverage.
*   **Should Have**: Detailed, user-friendly error messages returned to the controller upon rollback.
*   **Could Have**: Bulkified service methods accepting `List<OnboardingRequest>` to optimize bulk upload governor limits.
*   **Won't Have**: UI component development within this specific task.

## Functional Requirements

*   **FR-01: Onboarding Request Wrapper**
    The system must define an `OnboardingRequest` Apex class to encapsulate all necessary payload data (Account details, Contact details, Pricing details, Buyer Group details) required for onboarding.
*   **FR-02: AuraEnabled Controller**
    The system must provide an `OnboardingController` with `@AuraEnabled` methods that accept the `OnboardingRequest` and route it to the service layer, returning a standardized response (Success/Error).
*   **FR-03: Transaction Management**
    The `OnboardingService` must establish a database `Savepoint` before initiating DML operations. Any exception caught during the process must trigger a `Database.rollback()` to ensure no partial data is committed.
*   **FR-04: Account & Subsidiary Creation**
    The service must create the primary Account and any specified subsidiary Accounts based on the request payload.
*   **FR-05: B2B Commerce Setup**
    The service must create and link the following B2B records: `BuyerAccount`, `BuyerGroup`, and `BuyerGroupMember`. If the `BuyerGroup` is newly created, the service must also create the `WebStoreBuyerGroup` and `CommerceEntitlementBuyerGroup`.
*   **FR-06: Contact & Address Creation**
    The service must create `Contact` records and `ContactPointAddress` records, linking them correctly to the newly created Account(s).
*   **FR-07: Pricing Setup**
    The service must create a `Pricebook2` (if a new one is requested), `PricebookEntry` records, and link the pricebook to the buyer group via `BuyerGroupPricebook`.
*   **FR-08: Duplicate Checking**
    The service must perform duplicate checks (e.g., matching Account Name/Domain or Contact Email) before inserting records, throwing a handled exception if duplicates are found.
*   **FR-09: Security & Access Control**
    The `OnboardingService` must be declared `with sharing`. Before modifying any existing `BuyerGroup` or `Pricebook2` records, the service must use `UserRecordAccess` to assert that the running user has edit permissions (`assertCanEdit`).

## User Stories

*   **US-02: UI Wizard Integration**
    *As a UI Wizard component,*
    *I want to call a single Apex method with an onboarding payload,*
    *So that I can create a full B2B customer without managing multiple server calls and complex state.*
*   **US-04: Bulk Upload Integration**
    *As a Bulk Upload process,*
    *I want to use the centralized onboarding service,*
    *So that bulk imports follow the exact same validation, creation, and rollback rules as the UI.*
*   **US-06: Security and Rollback Enforcement**
    *As a System Administrator,*
    *I want the onboarding process to enforce sharing rules and roll back on any error,*
    *So that partial data is never created and non-owners are blocked from changing buyer groups or prices.*

## Inputs, Outputs & Data Flow

**Inputs:**
*   `OnboardingRequest` (Apex Object / JSON): Contains nested objects for Account, Contacts, Address, Buyer Group preferences, and Pricing requirements.

**Outputs:**
*   `OnboardingResponse` (Apex Object): Contains `isSuccess` (Boolean), `accountId` (Id), and `errorMessage` (String).

**Data Entities Touched:**
*   `Account`, `Contact`, `ContactPointAddress`
*   `BuyerAccount`, `BuyerGroup`, `WebStoreBuyerGroup`, `CommerceEntitlementBuyerGroup`, `BuyerGroupMember`
*   `Pricebook2`, `PricebookEntry`, `BuyerGroupPricebook`
*   `UserRecordAccess` (Queried for security validation)

## Flows

```mermaid
flowchart TD
    subgraph Overview["High-Level Feature Overview"]
        direction LR
        A[Entry Points<br>Wizard / Bulk] --> B[Validation & Security<br>Duplicate & Access Checks]
        B --> C[Record Creation<br>Accounts, B2B, Pricing]
        C --> D[Transaction Result<br>Commit or Rollback]
    end
```

```mermaid
flowchart TD
    subgraph ServiceFlow["OnboardingService Detailed DML Flow"]
        direction TB
        Start([Receive OnboardingRequest]) --> SP[Set Database Savepoint]
        SP --> DupCheck{Duplicates Found?}
        DupCheck -- Yes --> Rollback[Database.rollback]
        DupCheck -- No --> AccessCheck{Has Edit Access<br>to existing groups/prices?}
        AccessCheck -- No --> Rollback
        AccessCheck -- Yes --> CreateAcc[Insert Account & Subsidiaries]
        CreateAcc --> CreateContact[Insert Contacts & ContactPointAddress]
        CreateContact --> CreateBG[Insert/Update BuyerGroup & BuyerAccount]
        CreateBG --> CheckNewBG{Is BuyerGroup New?}
        CheckNewBG -- Yes --> CreateWebStoreBG[Insert WebStoreBuyerGroup & CommerceEntitlementBuyerGroup]
        CheckNewBG -- No --> CreateBGM[Insert BuyerGroupMember]
        CreateWebStoreBG --> CreateBGM
        CreateBGM --> CreatePricing[Insert Pricebook2, Entries & BuyerGroupPricebook]
        CreatePricing --> Success([Return Success Response])
        
        CreateAcc -. DML Exception .-> Rollback
        CreateContact -. DML Exception .-> Rollback
        CreateBG -. DML Exception .-> Rollback
        CreateBGM -. DML Exception .-> Rollback
        CreatePricing -. DML Exception .-> Rollback
        
        Rollback --> Error([Return Error Response])
    end
```

## Edge Cases & Error States
*   **DML Exceptions (e.g., Validation Rules):** If a standard or custom validation rule fails on *any* object (e.g., Contact missing a required custom field), the entire transaction must roll back. The specific validation error should be extracted and returned to the caller.
*   **Duplicate Records:** If the duplicate check identifies an existing Account or Contact that conflicts with the request, the process aborts, rolls back, and returns a duplicate error message.
*   **Insufficient Access:** If a user attempts to add a customer to an existing `BuyerGroup` or assign an existing `Pricebook2` for which they do not have `HasEditAccess` in `UserRecordAccess`, the transaction aborts and returns an access violation error.
*   **Missing Prerequisites:** If the system cannot locate the default `WebStoreId` or `CommerceEntitlementId` required to link a new `BuyerGroup`, the transaction must roll back and alert the administrator.

## Acceptance Criteria

*   **AC-01: Full Customer Creation (Happy Path)**
    *Given* a valid `OnboardingRequest` payload with all required data,
    *When* the `OnboardingController` method is invoked,
    *Then* the service creates the Account, Contacts, ContactPointAddress, BuyerAccount, BuyerGroup, WebStoreBuyerGroup, CommerceEntitlementBuyerGroup, BuyerGroupMember, and Pricing records in a single transaction,
    *And* returns a success response with the new Account ID.

*   **AC-02: Transactional Rollback on Failure**
    *Given* an `OnboardingRequest` where the Account data is valid but the Contact data violates a system validation rule,
    *When* the service processes the request,
    *Then* the Contact creation fails,
    *And* the database rolls back, ensuring the Account and any other records created earlier in the transaction are not saved,
    *And* an error response is returned.

*   **AC-03: Security and Access Enforcement**
    *Given* a user who is not the owner and lacks edit access to an existing `BuyerGroup`,
    *When* they submit an `OnboardingRequest` attempting to add a new customer to that `BuyerGroup`,
    *Then* the `assertCanEdit` check via `UserRecordAccess` fails,
    *And* the transaction is blocked and rolled back,
    *And* an error message regarding insufficient privileges is returned.

*   **AC-04: Code Quality and Coverage**
    *Given* the completed Apex classes (`OnboardingRequest`, `OnboardingService`, `OnboardingController`),
    *When* the Salesforce test suite is executed,
    *Then* the code coverage for these classes must be 85% or higher,
    *And* tests must include positive, negative, and bulk execution scenarios.

## Non-Functional Requirements
*   **Performance / Limits**: The service must execute within synchronous Apex governor limits (e.g., < 100 SOQL queries, < 150 DML statements) for a single request.
*   **Security**: The `OnboardingService` class must use the `with sharing` keyword to enforce the organization's sharing model.
*   **Testability**: Unit tests must utilize `System.runAs()` to explicitly test the `UserRecordAccess` and sharing rule enforcement.

## Assumptions
*   The target platform is Salesforce with B2B Commerce (Lightning) enabled.
*   The standard B2B Commerce data model (BuyerGroup, WebStore, etc.) is actively used and configured in the org.
*   "Bulk upload" refers to an external process or Apex batch that will call this service, passing data that maps to the `OnboardingRequest` structure.

## Dependencies
*   Salesforce B2B Commerce licenses must be provisioned.
*   A default `WebStore` and `CommerceEntitlementPolicy` must exist in the environment to be linked to new Buyer Groups.

## Open Questions
*   **WebStore and Entitlement Resolution**: How does the service determine which `WebStoreId` and `CommerceEntitlementId` to use when creating a new `BuyerGroup`? Are these passed in the `OnboardingRequest`, or queried based on a default configuration?
*   **Bulkification Strategy**: Will the bulk upload process pass a `List<OnboardingRequest>` to be processed in a single transaction, or will it call the service iteratively? If passed as a list, governor limits for DML statements (max 150) need careful management given the number of related records per onboarding request.

## Success Metrics
*   **Data Integrity**: 0% orphaned or partial B2B onboarding records created after deployment.
*   **Adoption**: 100% of new customer onboardings (via Wizard and Bulk) route successfully through the new `OnboardingService`.
*   **Code Quality**: >85% Apex test coverage maintained for the onboarding service layer.