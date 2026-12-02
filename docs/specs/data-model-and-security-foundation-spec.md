# Data model and security foundation

**ID:** US-04
**Version:** 1.0
**Status:** Draft
**Type:** Feature

## Overview & Purpose
This specification defines the foundational data architecture and security model required for the AS400 integration Proof of Concept (POC) and the sales onboarding process. It establishes the necessary schema extensions on standard objects, introduces custom staging objects for data synchronization, and implements a strict role-based access control (RBAC) model using Salesforce Organization-Wide Defaults (OWD), Role Hierarchies, and Permission Set Groups.

## Goals
*   Extend the Salesforce Account object to support external identification and synchronization tracking with the AS400 system.
*   Establish a secure, scalable staging environment within Salesforce for incoming/outgoing onboarding data.
*   Enforce a security model where peer Sales Reps have read-only visibility into each other's accounts, while Sales Managers retain full edit rights over their subordinates' accounts.
*   Ensure all metadata is fully deployable via Salesforce DX (SFDX).

## Target Users
*   **Sales Reps (Rep A, Rep B):** End users who own and manage Account records.
*   **Sales Managers (Manager):** Supervisors who oversee Sales Reps and require elevated access to their team's records.
*   **System Administrators / Integration Users:** Technical users and automated processes interacting with the staging objects and external IDs.

## Stakeholders
*   Sales Operations
*   IT / Integration Team
*   Security & Compliance Team

## Scope

**In Scope:**
*   Creation of custom fields on the standard Account object (`Customer_Key__c`, `Tax_Id__c`, `AS400_Sync_Status__c`).
*   Creation of custom objects for integration staging (`Onboarding_Batch__c`, `Onboarding_Staging__c`).
*   Configuration of the Salesforce Role Hierarchy (Sales Manager > Sales Rep).
*   Configuration of Organization-Wide Defaults (OWD) for Account and Contact.
*   Creation of Permission Set ("Sales Rep Onboarding") and Permission Set Group ("Sales Rep").
*   Provisioning of test users (Rep A, Rep B, Manager) to validate the security model.
*   SFDX metadata configuration for deployment.

**Out of Scope:**
*   Implementation of the actual AS400 synchronization logic, API callouts, or middleware configuration.
*   Telemarketing processes, fields, or roles.
*   Modifications to Lightning Record Pages or UI layouts (schema and security only).

## MoSCoW

*   **Must Have:** Account custom fields, Staging custom objects, Role Hierarchy setup, OWD modifications, Permission Set and Group creation, Test user provisioning.
*   **Should Have:** Master-Detail or Lookup relationship between `Onboarding_Batch__c` and `Onboarding_Staging__c`.
*   **Could Have:** Validation rules ensuring `Tax_Id__c` format.
*   **Won't Have:** Automated data population or AS400 API integration (deferred to subsequent phases).

## Functional Requirements

*   **FR-01: Account Schema Extensions**
    The system must include the following custom fields on the Account object:
    *   `Customer_Key__c`: Text field, marked as External ID, Unique (Case Insensitive).
    *   `Tax_Id__c`: Text field.
    *   `AS400_Sync_Status__c`: Picklist field (values: Pending, Synced, Failed).
*   **FR-02: Staging Objects**
    The system must include two custom objects to handle data payloads:
    *   `Onboarding_Batch__c`: To represent a synchronization event or group of records.
    *   `Onboarding_Staging__c`: To hold individual record payloads, with a relationship (Lookup or Master-Detail) to `Onboarding_Batch__c`.
*   **FR-03: Role Hierarchy**
    The system must enforce a role hierarchy where the `Sales Manager` role is the direct parent of the `Sales Rep` role.
*   **FR-04: Organization-Wide Defaults (OWD)**
    The system must enforce the following OWD sharing settings:
    *   Account: Public Read Only.
    *   Contact: Controlled by Parent.
*   **FR-05: Permission Sets and Groups**
    The system must include:
    *   A Permission Set named `Sales Rep Onboarding` granting Read/Write access to the new Account fields and Staging objects.
    *   A Permission Set Group named `Sales Rep` that includes the `Sales Rep Onboarding` Permission Set.
*   **FR-06: Test User Provisioning**
    The system must include three active test users in the POC environment:
    *   `Rep A`: Assigned to the Sales Rep role and Sales Rep Permission Set Group.
    *   `Rep B`: Assigned to the Sales Rep role and Sales Rep Permission Set Group.
    *   `Manager`: Assigned to the Sales Manager role.

## User Stories

*   **US-04.1: Deploy Schema for Integration**
    *As a System Administrator,*
    *I want to deploy the new Account fields and staging objects via SFDX,*
    *So that the Salesforce environment is structurally prepared for the AS400 integration POC.*
*   **US-04.2: Peer Record Visibility**
    *As a Sales Rep (Rep B),*
    *I want to view but not edit Accounts owned by other Sales Reps (Rep A),*
    *So that I can reference existing customer data without risking unauthorized modifications.*
*   **US-04.3: Managerial Record Access**
    *As a Sales Manager,*
    *I want to view and edit Accounts owned by my subordinate Sales Reps,*
    *So that I can assist with onboarding data correction and pipeline management.*

## Inputs, Outputs & Data Flow

**Inputs:**
*   SFDX metadata deployment commands.
*   Data entry by test users (Rep A, Rep B, Manager) during security validation.

**Outputs:**
*   Committed metadata in the source control repository (objects, fields, roles, permission sets).
*   Evaluated sharing access grants in the Salesforce backend.

**Data Entities Touched:**
*   `Account` (Standard Object)
*   `Contact` (Standard Object)
*   `Onboarding_Batch__c` (Custom Object)
*   `Onboarding_Staging__c` (Custom Object)
*   `UserRole` (Standard Object)
*   `PermissionSet` / `PermissionSetGroup` (Standard Objects)

## Flows

```mermaid
flowchart TD
    A[Setup Data Model] --> B[Configure Security & Sharing]
    B --> C[Provision Test Users]
    C --> D[Validate Record Access]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#bfb,stroke:#333,stroke-width:2px
    style D fill:#fbb,stroke:#333,stroke-width:2px
```

### Record Access Evaluation Flow

```mermaid
flowchart TD
    Start([User requests Account Edit]) --> CheckOwner{Is User the Record Owner?}
    CheckOwner -- Yes --> GrantEdit[Grant Edit Access]
    CheckOwner -- No --> CheckRole{Is User above Owner in Role Hierarchy?}
    CheckRole -- Yes --> GrantEdit
    CheckRole -- No --> CheckOWD{What is Account OWD?}
    CheckOWD -- Public Read/Write --> GrantEdit
    CheckOWD -- Public Read Only --> DenyEdit[Deny Edit / Grant Read Only]
    CheckOWD -- Private --> DenyEdit
    
    GrantEdit --> End([Action Permitted])
    DenyEdit --> End([Action Blocked - Insufficient Privileges])
```

## Edge Cases & Error States

*   **Duplicate External ID Insertion:** If an integration or user attempts to create an Account with a `Customer_Key__c` that already exists, Salesforce will throw a `DUPLICATE_VALUE` exception due to the Unique constraint.
    *   *Handling:* The system rejects the transaction; integration logs must capture the failure.
*   **Cross-Role Edit Attempt:** Rep B attempts to update the `Tax_Id__c` on an Account owned by Rep A.
    *   *Handling:* Salesforce platform natively throws an `INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY` error or displays a UI-level lock. The system must enforce this natively without custom code.
*   **Orphaned Contacts:** A user attempts to share a Contact independently of its Account.
    *   *Handling:* Prevented by the "Controlled by Parent" OWD setting. Contact access strictly follows Account access.

## Acceptance Criteria

*   **Given** the SFDX repository is configured, **When** the administrator runs `sfdx force:source:deploy`, **Then** the Account fields (`Customer_Key__c`, `Tax_Id__c`, `AS400_Sync_Status__c`), staging objects, roles, and permission sets deploy successfully without manual pre-deployment steps.
*   **Given** Rep A owns an Account record, **When** Rep B navigates to that Account, **Then** Rep B can view the record details but the Edit button/inline editing is disabled or results in an insufficient privileges error.
*   **Given** Rep A owns an Account record, **When** the Manager navigates to that Account, **Then** the Manager can successfully edit and save changes to the record.
*   **Given** a user attempts to create a new Account, **When** they input a `Customer_Key__c` that matches an existing Account, **Then** the system prevents the save and displays a duplicate value error.

## Non-Functional Requirements

*   **Deployability:** All configurations (Roles, OWD, Objects, Fields, Permission Sets) must be represented as XML metadata in the SFDX project structure. No configuration should require manual setup in the target org (except standard test user creation if not scripted).
*   **Scalability:** The `Customer_Key__c` field must be indexed (achieved automatically by marking it as an External ID) to support high-volume upsert operations during the future AS400 sync phase.
*   **Security:** The principle of least privilege must be maintained; standard profiles should have baseline access stripped, relying on the `Sales Rep` Permission Set Group to grant specific object and field-level security (FLS).

## Assumptions

*   The target Salesforce environment is Enterprise Edition or higher, supporting Role Hierarchies and custom profiles/permission sets.
*   The `AS400_Sync_Status__c` field requires standard picklist values (Pending, Synced, Failed) as inferred by standard integration patterns.
*   Test users (Rep A, Rep B, Manager) will be assigned a standard base profile (e.g., Minimum Access - Salesforce) to ensure the Permission Set Group is the sole provider of the required access.

## Dependencies

*   Salesforce CLI (SFDX) for metadata deployment and validation.
*   A Salesforce Sandbox or Scratch Org for POC development and testing.

## Open Questions

*   What are the specific field types, lengths, and relationships required for the `Onboarding_Batch__c` and `Onboarding_Staging__c` objects? (Assuming standard Name fields and a Master-Detail relationship for now).
*   Are there specific Field-Level Security (FLS) requirements for the Manager role that differ from the Sales Rep role, or do they share the same FLS via Permission Sets?
*   Should the test users be created via an Apex script/SFDX data tree during deployment, or manually provisioned in the POC environment?

## Success Metrics

*   100% successful deployment of the metadata package to a clean Scratch Org or Sandbox.
*   0 security breaches or unauthorized edits during User Acceptance Testing (UAT) of the peer-to-peer visibility rules.
*   Successful upsert of 10,000 dummy Account records using the `Customer_Key__c` External ID via Data Loader or API without locking or indexing errors.