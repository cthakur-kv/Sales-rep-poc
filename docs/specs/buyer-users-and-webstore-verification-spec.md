# Title & Metadata

*   **Feature / System Name:** Buyer users and webstore verification
*   **Spec ID:** US-05, US-06
*   **Version:** 1.0
*   **Status:** Draft
*   **Task Type:** Feature
*   **Technology:** Salesforce (B2B Commerce on Lightning Experience, Apex, Experience Cloud)

# Overview & Purpose
This feature automates the provisioning of Experience Cloud User records for B2B Contacts to grant them access to the B2B Commerce webstore. In Salesforce, creating a User (a Setup object) and updating a Contact or Account (Non-Setup objects) in the same synchronous transaction results in a Mixed DML Exception. To resolve this, user creation is delegated to an asynchronous Apex process (`BuyerUserQueueable`). 

Additionally, this feature encompasses the end-to-end verification of the buyer's webstore experience. It ensures that once the user is provisioned and site membership is configured, the buyer can log in and correctly view their entitled products, contract-specific pricing (rather than retail pricing), and their Account's billing and shipping addresses during checkout.

# Goals
*   Automate the creation of Buyer Users from flagged Contact records without encountering Mixed DML errors.
*   Automatically assign the correct Experience Cloud Profile and B2B Buyer Permission Sets to newly created users.
*   Prove the B2B Commerce data model configuration by verifying that buyers see only entitled products and contract pricing.
*   Ensure a seamless checkout experience by verifying that Contact Point Addresses (Billing and Shipping) are visible and selectable.

# Target Users
*   **B2B Buyers:** External customers who log into the Experience Cloud webstore to browse products and place orders.
*   **Salesforce Administrators / Internal Sales:** Internal users responsible for flagging Contacts to grant them webstore access and verifying that access via "Log in to Experience as User".

# Stakeholders
*   Sales Operations
*   B2B Commerce Administrator
*   Development Team

# Scope (In / Out)
**In Scope:**
*   Creation of the `BuyerUserQueueable` Apex class to handle asynchronous User insertion.
*   Automation (Apex Trigger or Record-Triggered Flow) to invoke the Queueable when a Contact is flagged.
*   Automatic assignment of the designated Buyer Profile and Permission Set(s).
*   Configuration of Experience Cloud Site Membership for the Buyer Profile / Permission Set.
*   End-to-end testing and verification of Entitlement Policies, Buyer Group Price Books, and Contact Point Addresses via the "Log in to Experience as User" feature.

**Out of Scope:**
*   Self-registration flows for external users (user creation is strictly internal-initiated).
*   Modifications to the standard B2B Commerce checkout flow UI or Lightning Web Components.
*   Integration with external ERPs for pricing or address synchronization (assumes data is already in Salesforce).

# MoSCoW
*   **Must Have:** Asynchronous User creation via Queueable, Permission Set assignment, Site Membership configuration, verification of contract pricing, verification of product entitlements, verification of checkout addresses.
*   **Should Have:** Error handling and logging if user creation fails (e.g., missing email address).
*   **Could Have:** Suppression or customization of the standard Salesforce welcome email.
*   **Won't Have:** Automated assignment of the Account to a Buyer Group (assumes the Account is already configured as a Buyer Account).

# Functional Requirements

*   **FR1: Contact Flagging Mechanism**
    The system must detect when a Contact is flagged for webstore access (e.g., `Enable_B2B_Buyer__c` is set to `true`) and enqueue the `BuyerUserQueueable` job, passing the relevant Contact ID(s).
*   **FR2: Asynchronous User Creation (`BuyerUserQueueable`)**
    The `BuyerUserQueueable` class must asynchronously create a User record for each passed Contact. The User must be assigned the designated Customer Community Plus or Commerce license and Profile.
*   **FR3: Permission Set Assignment**
    Immediately following successful User creation within the Queueable transaction, the system must assign the required B2B Buyer Permission Set(s) to the new User.
*   **FR4: Site Membership Configuration**
    The Experience Cloud workspace must be configured to include the designated Buyer Profile and/or Permission Set in its Site Membership, allowing the created users to access the site.
*   **FR5: Webstore Verification - Entitlements**
    When logged in, the Buyer User must only be able to view and search for products included in the Entitlement Policies assigned to their Account's Buyer Group.
*   **FR6: Webstore Verification - Pricing**
    When logged in, the Buyer User must see the contract prices defined in the Buyer Group Price Book associated with their Account, rather than the standard retail Price Book.
*   **FR7: Webstore Verification - Checkout Addresses**
    During the checkout flow, the Buyer User must be able to view and select both the Shipping and Billing addresses defined as Contact Point Addresses on their Account.

# User Stories

*   **US-05: Asynchronous Buyer User Creation**
    *As a Salesforce Admin,*
    *I want to flag a Contact for webstore access,*
    *So that a Buyer User is automatically created asynchronously without Mixed DML errors and assigned the correct permissions.*
*   **US-06: Webstore Access and Data Verification**
    *As a B2B Buyer (or Admin logging in as the user),*
    *I want to log into the webstore,*
    *So that I can see my company's specific entitled products, contract pricing, and checkout addresses.*

# Inputs/Outputs/Data Flow
*   **Inputs:** 
    *   Update to Contact record (Flag set to `true`).
    *   Contact details (FirstName, LastName, Email, AccountId).
*   **Outputs:** 
    *   New `User` record.
    *   New `PermissionSetAssignment` record(s).
*   **Data Entities Touched:**
    *   `Contact` (Read)
    *   `User` (Create)
    *   `PermissionSetAssignment` (Create)
    *   `NetworkMemberGroup` (Configured via Setup for Site Membership)
    *   `WebStore`, `BuyerGroup`, `EntitlementPolicy`, `Pricebook2`, `ContactPointAddress` (Read during verification).

# Flows

```mermaid
flowchart TD
    %% High-Level Overview Flow
    A[Admin Flags Contact] --> B[Async User Creation & Permissions]
    B --> C[Site Login & Membership]
    C --> D[Browse Products: Entitlements & Pricing]
    D --> E[Checkout: Address Selection]
```

```mermaid
flowchart TD
    %% Detailed Flow: Async User Creation (US-05)
    A[Contact Updated] --> B{Is Webstore Flag True?}
    B -- No --> C[End]
    B -- Yes --> D[Enqueue BuyerUserQueueable]
    D --> E[Queueable Executes]
    E --> F{Validate Contact Data}
    F -- Missing Email/Data --> G[Log Error]
    F -- Valid --> H[Insert User Record]
    H --> I[Insert PermissionSetAssignment]
    I --> J[User Provisioned]
```

```mermaid
flowchart TD
    %% Detailed Flow: Webstore Verification (US-06)
    A[Admin clicks 'Log in to Experience as User'] --> B[Experience Cloud Home Page]
    B --> C[Search / Navigate to Product]
    C --> D{Check Entitlements}
    D -- Not Entitled --> E[Product Not Visible]
    D -- Entitled --> F[Product Visible]
    F --> G{Check Pricing}
    G -- No Buyer Group Pricebook --> H[Show Retail / No Price]
    G -- Buyer Group Pricebook Active --> I[Show Contract Price]
    I --> J[Add to Cart]
    J --> K[Proceed to Checkout]
    K --> L{Check Contact Point Addresses}
    L -- Missing Addresses --> M[Prompt to enter address manually]
    L -- Addresses Exist --> N[Display Billing & Shipping Addresses for selection]
```

# Edge Cases & Error States
*   **Missing Email Address on Contact:** User creation requires an email address. If missing, the Queueable must catch the exception, prevent the crash, and ideally log an error to a custom log object.
*   **Username Already Exists:** Salesforce Usernames must be globally unique. The Queueable should append a suffix (e.g., `.b2b@company.com`) or handle `DUPLICATE_USERNAME` exceptions gracefully.
*   **Mixed DML in Subsequent Triggers:** If a User insert trigger attempts to synchronously update the parent Account, a Mixed DML error will still occur. The Queueable must isolate the User and Permission Set DML from any Account/Contact DML.
*   **Missing Buyer Group Configurations:** If the Account is not assigned to a Buyer Group, or the Buyer Group lacks an Entitlement Policy or Price Book, the user will log in but see no products or prices. This is a data configuration error, not a code failure, but must be verified during testing.
*   **Missing Contact Point Addresses:** If the Account has standard Billing/Shipping addresses but no `ContactPointAddress` records, the B2B checkout will not show the addresses.

# Acceptance Criteria

**US-05: Asynchronous Buyer User Creation**
*   **Given** a Contact record exists with a valid Email and Account,
*   **When** an Admin sets the webstore access flag to `true` and saves the record,
*   **Then** the `BuyerUserQueueable` job is enqueued,
*   **And** a User record is successfully created without Mixed DML errors,
*   **And** the User is assigned the designated Buyer Profile and B2B Buyer Permission Set.

*   **Given** a Contact record is missing an Email address,
*   **When** the webstore access flag is set to `true`,
*   **Then** the Queueable job executes but fails to create the user,
*   **And** the error is handled gracefully without surfacing a system crash to the Admin.

**US-06: Webstore Access and Data Verification**
*   **Given** a newly created Buyer User,
*   **When** an Admin navigates to the Contact and clicks "Log in to Experience as User",
*   **Then** the user is successfully authenticated into the Experience Cloud site (verifying Site Membership).

*   **Given** the logged-in Buyer User,
*   **When** the user searches for or navigates to a product category,
*   **Then** the user only sees products included in their Account's Buyer Group Entitlement Policy.

*   **Given** the logged-in Buyer User viewing an entitled product,
*   **When** the product detail page or product list page loads,
*   **Then** the price displayed is the contract price from the Buyer Group Price Book, not the standard retail price.

*   **Given** the logged-in Buyer User has added a product to the cart,
*   **When** the user proceeds to the Checkout screen,
*   **Then** the user sees both the Billing and Shipping addresses associated with their Account (via Contact Point Addresses) available for selection.

# Non-Functional Requirements
*   **Performance / Bulkification:** The `BuyerUserQueueable` must be bulkified to handle up to 200 Contact records being flagged in a single transaction (e.g., via Data Loader).
*   **Security:** The created User must have a Customer Community Plus or Commerce license, ensuring they cannot access internal Salesforce CRM data outside of their Account hierarchy and Experience Cloud site.
*   **Reliability:** The Queueable framework must ensure that if the asynchronous job fails, it does not roll back the initial Contact update that triggered it.

# Assumptions
*   The underlying platform is Salesforce B2B Commerce on Lightning Experience.
*   The organization has available Customer Community Plus or B2B Commerce external user licenses.
*   The parent Account of the Contact is already enabled as a Buyer Account and assigned to a valid Buyer Group with configured Entitlement Policies and Price Books.
*   Contact Point Address records are being generated or maintained for the Account.

# Dependencies
*   B2B Commerce data model and Experience Cloud site must be deployed and active.
*   The designated Buyer Profile and Permission Sets must exist in the target environment before the code is deployed.

# Open Questions
*   What is the exact API name of the field used to flag the Contact (e.g., `Enable_B2B_Buyer__c`)?
*   Should the standard Salesforce welcome email be triggered upon user creation, or should `Database.DMLOptions` be used to suppress it?
*   What is the exact naming convention for the generated Username (e.g., `email + '.store'`) to ensure global uniqueness?
*   Are there any custom Permission Sets beyond the standard B2B Commerce User permissions that need to be assigned in the Queueable?

# Success Metrics
*   100% success rate for User creation when valid Contacts are flagged, with 0 Mixed DML exceptions reported.
*   100% of provisioned users can successfully log in and view accurate contract pricing and checkout addresses during UAT.