<p align="center">
  <img src="https://img.shields.io/badge/Dynamics%20365-Migration%20Framework-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Dynamics 365"/>
  <img src="https://img.shields.io/badge/C%23-.NET%20Framework%204.6.2-512BD4?style=for-the-badge&logo=csharp&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/Azure%20Logic%20Apps-0089D6?style=for-the-badge&logo=azurefunctions&logoColor=white" alt="Logic Apps"/>
  <img src="https://img.shields.io/badge/ARM%20Templates-IaC-FF6F00?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="ARM"/>
  <img src="https://img.shields.io/badge/Custom%20APIs-Dataverse-742774?style=for-the-badge&logo=powerapps&logoColor=white" alt="Custom APIs"/>
</p>

<h1 align="center">Power Platform — Migration Helper Plugins</h1>

<p align="center">
  <strong>Enterprise-grade Dataverse migration framework for Activity Parties and Many-to-Many relationships — the two relationship types that cannot be migrated via standard Azure Data Factory OData operations.</strong>
</p>

<p align="center">
  <em>This is a public showcase of a private production repository. Source code is proprietary and not included.</em>
</p>

---

## Table of Contents

- [The Problem](#the-problem)
- [Solution Architecture](#solution-architecture)
- [End-to-End Data Flow](#end-to-end-data-flow)
- [Technical Deep Dive](#technical-deep-dive)
  - [Custom API Definitions](#custom-api-definitions)
  - [Plugin Architecture](#plugin-architecture)
  - [Shared Framework Layer](#shared-framework-layer)
  - [Azure Logic Apps Orchestration](#azure-logic-apps-orchestration)
  - [Infrastructure as Code](#infrastructure-as-code)
  - [Deployment Toolchain](#deployment-toolchain)
- [Data Model](#data-model)
- [Project Anatomy](#project-anatomy)
- [Design Patterns](#design-patterns)
- [Technology Stack](#technology-stack)
- [Scalability & Performance](#scalability--performance)
- [Deployment Pipeline](#deployment-pipeline)
- [Security Considerations](#security-considerations)
- [Repository Metrics](#repository-metrics)

---

## The Problem

When migrating data between Dynamics 365 / Dataverse environments using **Azure Data Factory (ADF)**, two critical relationship types **cannot be created** through standard OData `POST` / `PATCH` operations:

| Relationship Type | Why ADF Cannot Handle It | Impact |
|-------------------|--------------------------|--------|
| **Activity Parties** | Activity parties (To, From, CC, BCC, Required/Optional Attendees, etc.) are polymorphic sub-entities of `activitypointer`. They require a **collection update** on the parent activity — not a standalone create. ADF's OData connector has no mechanism for nested entity collection writes. | Emails, phone calls, appointments, and tasks lose all participant information |
| **Many-to-Many (N:N)** | N:N relationships in Dataverse are managed via the `Associate` SDK message, not OData entity creation. There is no OData endpoint to directly create intersect table records. | All N:N associations between entities are lost |

**Scale of the problem:** In a typical enterprise CRM migration, activity parties alone can number in the **tens of millions** — every email has a sender, recipients, CC, BCC; every appointment has required and optional attendees; every phone call has a caller and receivers.

---

## Solution Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        MIGRATION PIPELINE                                 │
└──────────────────────────────────────────────────────────────────────────┘

  ┌──────────────┐        ┌───────────────────┐        ┌────────────────┐
  │  Azure Data  │        │  Dataverse         │        │  Azure Logic   │
  │  Factory     │───────▶│  Staging Tables    │◀───────│  Apps          │
  │              │  Bulk  │                    │  Query  │  (Consumption) │
  │  Extract     │  Load  │  • ActivityParty   │  + Call │                │
  │  Transform   │        │    Migration       │  API   │  • Parallel    │
  │  Load        │        │  • ManyToMany      │        │    execution   │
  │              │        │    Migration       │        │  • Data split  │
  └──────────────┘        └───────────────────┘        │  • Error       │
                                   │                    │    handling    │
                                   │ Status Update      └───────┬────────┘
                                   │ (Success/Failed)           │
                                   ▼                            │
                          ┌─────────────────┐                   │
                          │  Tracking        │                   │
                          │                  │                   │
                          │  Pending  → 1    │                   │
                          │  Success  → 2    │                   │
                          │  Failed   → 3    │                   │
                          └─────────────────┘                   │
                                                                │
                                   ┌────────────────────────────┘
                                   │ Call Custom API (per record)
                                   ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                  DATAVERSE CUSTOM API PLUGINS                        │
  │                                                                      │
  │  ┌─────────────────────────────┐  ┌──────────────────────────────┐  │
  │  │  CreateActivityParties      │  │  CreateManyToManyRelation    │  │
  │  │  CustomAPI                  │  │  RecordsCustomAPI            │  │
  │  │                             │  │                              │  │
  │  │  Binding: Entity            │  │  Binding: Global             │  │
  │  │  (activitypointer)          │  │                              │  │
  │  │                             │  │  Params:                     │  │
  │  │  Params:                    │  │  • RelationshipName          │  │
  │  │  • ParticipationTypeCode    │  │  • EntityMoniker1Id          │  │
  │  │  • PartyId                  │  │  • EntityMoniker1Entity      │  │
  │  │  • PartyIdType              │  │  • EntityMoniker2Id          │  │
  │  │  • AddressUsed (optional)   │  │  • EntityMoniker2Entity      │  │
  │  └──────────────┬──────────────┘  └──────────────┬───────────────┘  │
  │                 │                                │                   │
  │        ┌────────▼────────┐              ┌────────▼────────┐         │
  │        │   Controller    │              │   Controller    │         │
  │        │   + Repository  │              │   + Repository  │         │
  │        │                 │              │                 │         │
  │        │  • Get existing │              │  • Associate()  │         │
  │        │    parties      │              │    SDK message  │         │
  │        │  • Append new   │              │                 │         │
  │        │  • Update       │              │                 │         │
  │        │    activity     │              │                 │         │
  │        └─────────────────┘              └─────────────────┘         │
  └──────────────────────────────────────────────────────────────────────┘
```

---

## End-to-End Data Flow

```
Step 1: DATA EXTRACTION (Azure Data Factory)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Source CRM / SQL / Files
         │
         ▼
  ADF Pipeline: Extract → Transform → Bulk Load
         │
         ▼
  Dataverse Staging Tables (statuscode = 1 "Pending")
         │
         │  Millions of rows loaded via ADF OData sink
         │

Step 2: ORCHESTRATION (Azure Logic Apps)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Logic App Instance(s) triggered (HTTP / Schedule)
         │
         ├── OData Query: $filter=statuscode eq 1
         │                $top=100000
         │                (+ optional date-based data split)
         │
         ├── For Each record (50 concurrent threads)
         │       │
         │       ├── Try: Call Custom API
         │       │       POST /api/data/v9.2/{entity}({id})/Microsoft.Dynamics.CRM.{api}
         │       │
         │       ├── On Success: Update statuscode → 2
         │       │
         │       └── On Failure: Update statuscode → 3
         │
         └── Return: { recordsProcessed: N }

Step 3: EXECUTION (Dataverse Custom API Plugins)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Plugin receives input parameters
         │
         ├── Activity Parties:
         │       ├── Resolve activity type (email/call/appointment/task)
         │       ├── Map ParticipationTypeCode → field name
         │       │     1=from, 2=to, 3=cc, 4=bcc, 5=requiredattendees
         │       │     6=optionalattendees, 7=organizer, 8=regarding
         │       │     9=owner, 10=resources, 11=customers, 12=partners
         │       ├── Retrieve existing parties (preserve originals)
         │       ├── Append new ActivityParty entity
         │       └── Update activity record via SDK
         │
         └── Many-to-Many:
                 ├── Create EntityReferences from input GUIDs + types
                 ├── Create Relationship object from schema name
                 └── Execute IOrganizationService.Associate()
```

---

## Technical Deep Dive

### Custom API Definitions

#### `msft_CreateActivityPartiesCustomAPI`

| Property | Value |
|----------|-------|
| **Message Name** | `msft_CreateActivityPartiesCustomAPI` |
| **Binding Type** | Entity (`activitypointer`) |
| **Processing** | Sync and Async |
| **Workflow Enabled** | Yes |
| **Customizable** | Yes |

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ParticipationTypeCode` | Integer | Yes | Activity party type code (1–12) |
| `PartyId` | String | Yes | GUID of the party record (contact, account, user, etc.) |
| `PartyIdType` | String | Yes | Logical name of the party entity |
| `AddressUsed` | String | No | Email address or phone number for unresolved parties |

**Participation Type Code Reference:**

| Code | Field Name | Usage Example |
|------|-----------|---------------|
| 1 | `from` | Email sender, call originator |
| 2 | `to` | Email recipients, call receivers |
| 3 | `cc` | Email CC recipients |
| 4 | `bcc` | Email BCC recipients |
| 5 | `requiredattendees` | Required meeting attendees |
| 6 | `optionalattendees` | Optional meeting attendees |
| 7 | `organizer` | Meeting organizer |
| 8 | `regarding` | Regarding record |
| 9 | `owner` | Activity owner |
| 10 | `resources` | Service activity resources |
| 11 | `customers` | Service activity customers |
| 12 | `partners` | Partners |

---

#### `msft_CreateManyToManyRelationRecordsCustomAPI`

| Property | Value |
|----------|-------|
| **Message Name** | `msft_CreateManyToManyRelationRecordsCustomAPI` |
| **Binding Type** | Global |
| **Processing** | Sync and Async |
| **Workflow Enabled** | Yes |
| **Customizable** | Yes |

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `RelationshipName` | String | Yes | Schema name of the N:N relationship |
| `EntityMoniker1Id` | String | Yes | GUID of the first record |
| `EntityMoniker1Entity` | String | Yes | Logical name of the first entity |
| `EntityMoniker2Id` | String | Yes | GUID of the second record |
| `EntityMoniker2Entity` | String | Yes | Logical name of the second entity |

---

### Plugin Architecture

The plugin assembly follows a strict **N-Tier architecture** with clear separation of concerns:

```
┌──────────────────────────────────────────────────────────────────┐
│  ENTRY POINT (Custom API Classes)                                │
│                                                                   │
│  CreateActivityPartiesCustomAPI : CustomAPI                       │
│  CreateManyToManyRelationRecordsCustomAPI : CustomAPI             │
│                                                                   │
│  ▸ Parameter extraction & validation                             │
│  ▸ Controller delegation via ControllerFactory                   │
│  ▸ Exception handling & error propagation                        │
├──────────────────────────────────────────────────────────────────┤
│  CONTROLLER LAYER (Business Logic Orchestration)                 │
│                                                                   │
│  CreateActivityPartiesController : DataverseController            │
│  CreateManyToManyRelationRecordsController : DataverseController  │
│                                                                   │
│  ▸ Activity type resolution                                      │
│  ▸ Participation type → field name mapping                       │
│  ▸ Existing party preservation                                   │
│  ▸ N:N relationship assembly                                     │
├──────────────────────────────────────────────────────────────────┤
│  REPOSITORY LAYER (Data Access)                                  │
│                                                                   │
│  ICreateActivityPartiesRepository                                │
│    ├── GetExistingActivityParties()                              │
│    ├── UpdateActivity()                                          │
│    └── GetActivityType()                                         │
│                                                                   │
│  ICreateManyToManyRelationRecordsRepository                      │
│    └── ExecuteAssociateRequest()                                 │
│                                                                   │
│  ▸ IOrganizationService.RetrieveMultiple / Update / Associate    │
│  ▸ Admin-elevated service (bypasses user/team security)          │
├──────────────────────────────────────────────────────────────────┤
│  FRAMEWORK LAYER (Shared Project)                                │
│                                                                   │
│  Plugin / CustomAPI base classes                                  │
│  LocalPluginContext : IDataverseContext                           │
│  DataverseService : IDataverseService                            │
│  XrmLogger<T> : ILogger<T> (bridges to ITracingService)         │
│  Validator (fluent input validation)                              │
│  EntityExtensions / ExecutionContextExtensions                    │
│  OrganizationServiceHelpers (paginated retrieval)                │
│  QueryExpressionHelpers (fluent query builder)                   │
│  Strongly-typed entity models (XrmContext auto-generated)        │
├──────────────────────────────────────────────────────────────────┤
│  SDK LAYER (Microsoft.Xrm.Sdk v9.0.2.51)                        │
│                                                                   │
│  IOrganizationService / IPluginExecutionContext / ITracingService│
│  Entity / EntityReference / QueryExpression / Associate          │
└──────────────────────────────────────────────────────────────────┘
```

---

### Shared Framework Layer

The **Shared Project** (`Microsoft.D365.MigrationHelpers.Plugins.Shared`) is a reusable plugin development framework providing:

| Component | Purpose |
|-----------|---------|
| **`Plugin` base class** | Abstract `IPlugin` implementation with automatic exception tracing |
| **`CustomAPI` base class** | Fluent API registration DSL — bind to entities, define parameters, set processing types |
| **`CustomAPIConfig`** | Builder pattern for Custom API definitions with parameter types, binding modes, and workflow flags |
| **`IDataverseContext`** | Abstraction over `IServiceProvider` — exposes admin/user services, tracing, `ILogger<T>` |
| **`LocalPluginContext`** | Concrete context extracting services from the Dataverse sandbox |
| **`XrmLogger<T>`** | Bridges `Microsoft.Extensions.Logging.ILogger<T>` to `ITracingService` for standardized logging |
| **`Validator`** | Fluent validation chain — `Require()`, `RequireGuid()`, accumulates errors |
| **`StronglyTypedValidator<T>`** | Expression-tree based validation — refactoring-safe property checks |
| **`EntityExtensions`** | `GetTargetEntity<T>()`, `GetColumnName<T>()` via LINQ expressions, `GetAliasedValue<T>()` |
| **`ExecutionContextExtensions`** | Type-safe `GetInputParameter<T>()`, `GetInputParameterOrDefault<T>()`, `SetOutputParameter()` |
| **`OrganizationServiceHelpers`** | Auto-paginated `RetrieveMultiple<T>()` with cookie-based paging |
| **`QueryExpressionHelpers`** | Fluent `CreateQueryForEntity()` + `AddEqualCondition()` chain |
| **`ExtensionMethods`** | `IsNullValue()` (handles ADF "NULL" strings), `Batch<T>()` for chunked processing |
| **`HelperMethods`** | `ParseGuidSafe()` / `IsValidGuid()` — safe GUID parsing from ADF string data |
| **`ExceptionLogger`** | Structured exception formatting with inner exception unwrapping |
| **`ObjectDumper`** | Reflection-based debug output for complex objects |
| **`Constants`** | Solution name, publisher prefix |
| **`ErrorCodes`** | Standardized error code mappings (1001–1005) |
| **`DefaultValueProvider`** | Testable DateTime/GUID generation wrappers |

---

### Azure Logic Apps Orchestration

Logic Apps serve as the **massively parallel orchestration engine** between staging tables and Custom APIs:

```
┌─────────────────────────────────────────────────────────────┐
│                    Logic App Workflow                         │
│                                                              │
│  ┌──────────────┐                                            │
│  │   Trigger     │  HTTP POST (manual) or Recurrence         │
│  └──────┬───────┘                                            │
│         │                                                    │
│  ┌──────▼───────┐                                            │
│  │  List Rows   │  OData: $filter=statuscode eq 1            │
│  │  (staging)   │         $top=100000                        │
│  │              │         $select=key fields only            │
│  └──────┬───────┘                                            │
│         │                                                    │
│  ┌──────▼───────┐                                            │
│  │  Count       │  Track total for response                  │
│  └──────┬───────┘                                            │
│         │                                                    │
│  ┌──────▼───────────────────────────────────────────┐        │
│  │  For Each (concurrency: 50)                       │        │
│  │                                                   │        │
│  │  ┌─────────────────────────────────────────────┐  │        │
│  │  │  Scope: Try                                 │  │        │
│  │  │                                             │  │        │
│  │  │  POST Custom API                            │  │        │
│  │  │  /{entity}({id})/Microsoft.Dynamics.CRM.    │  │        │
│  │  │   {CustomAPIName}                           │  │        │
│  │  │                                             │  │        │
│  │  │  Body: { parameter mappings from staging }  │  │        │
│  │  └─────────────────────────────────────────────┘  │        │
│  │                                                   │        │
│  │  ┌─────────────────────────────────────────────┐  │        │
│  │  │  Scope: Catch-Success                       │  │        │
│  │  │  Run After: Try succeeded                   │  │        │
│  │  │                                             │  │        │
│  │  │  PATCH staging record                       │  │        │
│  │  │  statuscode → 2 (Succeeded)                 │  │        │
│  │  └─────────────────────────────────────────────┘  │        │
│  │                                                   │        │
│  │  ┌─────────────────────────────────────────────┐  │        │
│  │  │  Scope: Catch-Failed                        │  │        │
│  │  │  Run After: Try failed/skipped/timed out    │  │        │
│  │  │                                             │  │        │
│  │  │  PATCH staging record                       │  │        │
│  │  │  statuscode → 3 (Failed)                    │  │        │
│  │  └─────────────────────────────────────────────┘  │        │
│  └───────────────────────────────────────────────────┘        │
│                                                              │
│  ┌──────────────┐                                            │
│  │  Response     │  200 OK: { recordsProcessed: N }          │
│  └──────────────┘                                            │
└─────────────────────────────────────────────────────────────┘
```

**Multi-Instance Data Splitting:**

For high-volume migrations (millions of records), multiple Logic App instances can be deployed with date-based `$filter` splits:

| Instance | OData Filter | Purpose |
|----------|-------------|---------|
| LA-01 | `statuscode eq 1 AND createdon <= 2024-06-30` | Historical records |
| LA-02 | `statuscode eq 1 AND createdon >= 2024-07-01` | Recent records |
| LA-03+ | Custom split criteria | Additional parallelism |

---

### Infrastructure as Code

All Azure resources are defined as **ARM Templates** with parameterized deployment:

| Template | Resource | Parameters |
|----------|----------|------------|
| `shared/connection-template.json` | `Microsoft.Web/connections` (Dataverse API) | Connection name, environment URL |
| `ActivityParties/template.json` | `Microsoft.Logic/workflows` | Logic App name, connection, staging table, filter, top, concurrency |
| `ManyToMany/template.json` | `Microsoft.Logic/workflows` | Logic App name, connection, staging table, filter, top, concurrency |

**Deployment automation** via `Deploy-LogicApps.ps1`:
- Azure CLI integration (`az deployment group create`)
- Resource group and subscription validation
- Multi-instance deployment with numbered parameter files
- WhatIf validation mode
- Comprehensive logging and error handling

---

### Deployment Toolchain

| Tool | Purpose | Integration |
|------|---------|-------------|
| **Daxif 5.5.1** | Plugin assembly registration & sync to Dataverse | `PluginSyncDev.ps1` |
| **XrmContext 3.0.1** | Early-bound entity class generation from Dataverse metadata | `GenerateCSharpContext.ps1` |
| **Azure CLI** | ARM template deployment for Logic Apps & API connections | `Deploy-LogicApps.ps1` |
| **Power Platform CLI** | Solution import for data model (tables, columns) | Optional via `DeployDataModel.ps1` |
| **RenameSolution.ps1** | Bulk namespace refactoring for white-label reuse | Renames all files, folders, and references |

---

## Data Model

### Staging Table: Activity Party Migration

| Column | Type | Description |
|--------|------|-------------|
| `msft_activitypartymigrationid` | GUID (PK) | Primary key |
| `msft_name` | String(200) | Target activity record GUID (used as Custom API binding target) |
| `msft_participationtypecode` | Integer | Party type (1=From, 2=To, 3=CC, 4=BCC, 5–12=other) |
| `msft_partyid` | String(50) | GUID of the party record |
| `msft_partyidtype` | String(100) | Logical name of party entity |
| `msft_addressused` | String(200) | Optional — email/phone for unresolved parties |
| `statuscode` | OptionSet | 1=Pending, 2=Succeeded, 3=Failed |

### Staging Table: Many-to-Many Migration

| Column | Type | Description |
|--------|------|-------------|
| `msft_manytomanymigrationid` | GUID (PK) | Primary key |
| `msft_name` | String(200) | Display name |
| `msft_relationshipname` | String(200) | N:N relationship schema name |
| `msft_entitymoniker1id` | String(50) | First record GUID |
| `msft_entitymoniker1entity` | String(100) | First entity logical name |
| `msft_entitymoniker2id` | String(50) | Second record GUID |
| `msft_entitymoniker2entity` | String(100) | Second entity logical name |
| `statuscode` | OptionSet | 1=Pending, 2=Succeeded, 3=Failed |

---

## Project Anatomy

```
PowerPlatform-Migration-Helper-Plugins/
│
├── Microsoft.D365.MigrationHelpers.Plugins.sln
├── NuGet.config
├── RenameSolution.ps1                          # Bulk namespace renaming tool
├── DATA_MODEL.md                               # Staging table schema documentation
│
├── Microsoft.D365.MigrationHelpers.General.Plugins/     ── Plugin Assembly ──
│   ├── Microsoft.D365.MigrationHelpers.General.Plugins.csproj
│   ├── Microsoft.D365.MigrationHelpers.snk              # Strong name signing key
│   ├── CustomAPIs/
│   │   ├── CreateActivityPartiesCustomAPI.cs             # Activity party Custom API
│   │   └── CreateManyToManyRelationRecordsCustomAPI.cs   # N:N relationship Custom API
│   ├── Controllers/
│   │   ├── ControllerFactory.cs                          # Service locator factory
│   │   ├── CreateActivityPartiesController.cs            # Activity party orchestration
│   │   └── CreateManyToManyRelationRecordsController.cs  # N:N relationship orchestration
│   ├── Repositories/
│   │   ├── CreateActivityPartiesRepository.cs            # Activity party data access
│   │   └── CreateManyToManyRelationRecordsRepository.cs  # N:N data access (Associate)
│   └── Logging/
│       └── RepositoriesLogging.cs                        # Semantic logging extensions
│
├── Microsoft.D365.MigrationHelpers.Plugins.Shared/      ── Shared Framework ──
│   ├── Plugin.cs                          # Base plugin class (IPlugin wrapper)
│   ├── CustomApi.cs                       # Fluent Custom API registration DSL
│   ├── IDataverseContext.cs               # Plugin context abstraction
│   ├── LocalPluginContext.cs              # Context implementation (admin + user services)
│   ├── LoggerExtensions.cs                # ILogger<T> convenience methods
│   ├── Constants/
│   │   ├── Constants.cs                   # Solution name, publisher prefix
│   │   └── ErrorCodes.cs                  # Standardized error codes (1001–1005)
│   ├── Controllers/
│   │   └── DataverseController.cs         # Abstract controller base
│   ├── Defaults/
│   │   └── DefaultValueProvider.cs        # Testable DateTime/GUID factories
│   ├── Helpers/
│   │   ├── EntityExtensions.cs            # GetTargetEntity<T>, GetColumnName<T>
│   │   ├── ExceptionLogger.cs             # Structured exception formatting
│   │   ├── ExecutionContextExtensions.cs  # Type-safe parameter extraction
│   │   ├── ExtensionMethods.cs            # IsNullValue(), Batch<T>()
│   │   ├── HelperMethods.cs               # Safe GUID parsing (ADF "NULL" handling)
│   │   ├── ObjectDumper.cs                # Reflection-based debug output
│   │   ├── OrganizationServiceHelpers.cs  # Auto-paginated RetrieveMultiple<T>
│   │   ├── OverwriteBehavior.cs           # Migration overwrite policy enum
│   │   └── QueryExpressionHelpers.cs      # Fluent QueryExpression builder
│   ├── Logging/
│   │   └── XrmLogger.cs                   # ILogger<T> → ITracingService bridge
│   ├── Models/
│   │   ├── XrmContext.cs                  # Auto-generated entity classes
│   │   └── XrmExtensions.cs              # Entity cast helpers
│   ├── Repositories/
│   │   ├── IDataverseService.cs           # Service interface
│   │   └── DataverseService.cs            # Context-to-service adapter
│   └── Validation/
│       ├── Validator.cs                   # Fluent validation (Require, RequireGuid)
│       ├── ValidationResult.cs            # Error container
│       └── StronglyTypedValidator.cs      # Expression-tree property validation
│
├── Microsoft.D365.MigrationHelpers.Tools/               ── Deployment Tools ──
│   ├── Microsoft.D365.MigrationHelpers.Tools.csproj
│   ├── Program.cs                         # Build target
│   ├── _Config.ps1                        # Environment, entities, paths
│   ├── XrmContext.exe.config              # .NET runtime config
│   └── Daxif/
│       ├── _InitDaxif.ps1                 # OAuth connection initialization
│       ├── PluginSyncDev.ps1              # Plugin DLL → Dataverse upload
│       ├── GenerateCSharpContext.ps1       # Entity class generation
│       └── DeployDataModel.ps1            # Data model deployment guide
│
└── LogicApps/                                           ── Azure Infrastructure ──
    ├── Deploy-LogicApps.ps1               # Master ARM deployment script
    ├── shared/
    │   ├── connection-template.json       # Dataverse API connection (ARM)
    │   └── connection-parameters.json     # Connection parameters
    ├── ActivityParties/
    │   ├── template.json                  # Logic App workflow (ARM)
    │   ├── parameters.json                # Default instance parameters
    │   ├── parameters-01.json             # Instance 1 (date split ≤ cutoff)
    │   └── parameters-02.json             # Instance 2 (date split > cutoff)
    └── ManyToMany/
        ├── template.json                  # Logic App workflow (ARM)
        └── parameters.json                # Default instance parameters
```

---

## Design Patterns

| Pattern | Implementation | Benefit |
|---------|---------------|---------|
| **Factory** | `ControllerFactory` — instantiates controllers with injected repositories | Centralized dependency wiring, single responsibility |
| **Repository** | `ICreateActivityPartiesRepository` / `ICreateManyToManyRelationRecordsRepository` | Abstracts data access, enables unit testing with mocks |
| **Template Method** | `Plugin.Execute()` → abstract `ExecuteDataversePlugin()` | Standardized plugin lifecycle with automatic error tracing |
| **Fluent Builder** | `CustomAPIConfig.CustomAPIRegistration` chain: `.Bind<T>().EnableCustomization().AddRequestParameter()` | Declarative, readable Custom API configuration |
| **Bridge / Adapter** | `XrmLogger<T>` adapts `ILogger<T>` to `ITracingService` | Standard .NET logging in Dataverse sandbox environment |
| **Extension Methods** | `EntityExtensions`, `ExecutionContextExtensions`, `OrganizationServiceHelpers` | Fluent API, discoverability, IntelliSense support |
| **Dependency Injection** | Controllers receive repository interfaces; services wrap context | Loose coupling, testability, separation of concerns |
| **Service Locator** | `ControllerFactory.GetDataverseController()` | Controller resolution by name or entity context |
| **Expression Trees** | `GetColumnName<T>()`, `StronglyTypedValidator<T>` via LINQ expressions | Refactoring-safe, compile-time verified attribute mapping |
| **Strongly-Typed Generics** | `GetInputParameter<T>()`, `RetrieveMultiple<T>()`, `GetTargetEntity<T>()` | Type safety, eliminates casting errors |
| **Null Object** | `GetInputParameterOrDefault<T>()`, `ParseGuidSafe()` returns `Guid.Empty` | Graceful null handling for ADF string data |

---

## Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Runtime** | .NET Framework | 4.6.2 | Dataverse plugin sandbox requirement |
| **SDK** | Microsoft.CrmSdk.CoreAssemblies | 9.0.2.51 | IOrganizationService, Entity, QueryExpression |
| **Logging** | Microsoft.Extensions.Logging.Abstractions | 6.0.1 | ILogger<T> interface bridged to trace logs |
| **Validation** | System.ComponentModel.Annotations | 5.0.0 | Data annotation attributes |
| **Deployment** | Delegate.Daxif | 5.5.1 | Plugin assembly sync to Dataverse |
| **Code Generation** | Delegate.XrmContext | 3.0.1 | Early-bound entity class generation |
| **F# Runtime** | FSharp.Core | 7.0.300 | Daxif/XrmContext dependency |
| **Tooling** | Microsoft.CrmSdk.XrmTooling.CoreAssembly | 9.1.1.45 | Connection management |
| **Auth** | ADAL (Azure AD) | Via Daxif | OAuth 2.0 interactive + token caching |
| **Orchestration** | Azure Logic Apps (Consumption) | 2019-05-01 | Massively parallel record processing |
| **Infrastructure** | ARM Templates | 2019-04-01 | Declarative Azure resource provisioning |
| **Deployment CLI** | Azure CLI | Latest | ARM template deployment & validation |
| **Scripting** | PowerShell | 5.1+ / 7.x | Build, deploy, configure, rename |
| **Assembly Signing** | .snk Strong Name Key | — | Plugin assembly identity verification |

---

## Scalability & Performance

| Dimension | Approach | Configuration |
|-----------|----------|---------------|
| **Horizontal Scaling** | Multiple Logic App instances with date-based data splitting | N instances processing non-overlapping subsets |
| **Parallel Execution** | Logic App `For Each` with configurable concurrency | Default: 50 concurrent API calls per instance |
| **Batch Volume** | OData `$top` parameter controls records per Logic App run | Default: 100,000 records per invocation |
| **Retry Handling** | Try/Catch in Logic App workflow | Failed records marked `statuscode=3`, eligible for reprocessing |
| **Idempotency** | Status tracking prevents duplicate processing | Only `statuscode=1` (Pending) records are queried |
| **Admin Elevation** | Repository layer uses admin-elevated `IOrganizationService` | Bypasses user/team security for bulk migration operations |
| **Existing Data Preservation** | Activity party controller retrieves existing parties before appending | Prevents overwriting previously migrated parties |

**Theoretical throughput:**
- 2 Logic App instances × 50 concurrent threads × ~1 API call/sec = **~100 records/second**
- With 4 instances: **~200 records/second** = **~720,000 records/hour**
- Additional instances scale linearly until Dataverse API throttling limits

---

## Deployment Pipeline

```
Step 1: Build                         Step 2: Deploy Plugins
━━━━━━━━━━━━                          ━━━━━━━━━━━━━━━━━━━━━
dotnet build                          cd Tools\Daxif
  *.sln                               .\PluginSyncDev.ps1
  -c Release                            │
     │                                  ├── OAuth login
     └── Compiles:                      ├── Upload assembly
         • General.Plugins.dll          └── Register Custom APIs
         • Tools (Daxif/XrmContext)

Step 3: Data Model                    Step 4: Deploy Logic Apps
━━━━━━━━━━━━━━━━                      ━━━━━━━━━━━━━━━━━━━━━━━
.\DeployDataModel.ps1                 cd LogicApps
  │                                   .\Deploy-LogicApps.ps1
  ├── Create staging tables             -ResourceGroupName "rg-migration"
  │   via Maker Portal or               -Scenario "ActivityParties"
  │   PAC CLI solution import           -InstanceCount 2
  └── Add to solution                   │
                                        ├── Deploy API connection (shared)
                                        ├── Deploy LA-01 (date ≤ cutoff)
                                        └── Deploy LA-02 (date > cutoff)

Step 5: Execute Migration             Step 6: Monitor & Reprocess
━━━━━━━━━━━━━━━━━━━━━━━               ━━━━━━━━━━━━━━━━━━━━━━━━━━
1. ADF loads staging tables            • Query statuscode=3 for failures
2. Trigger Logic Apps (HTTP/manual)    • Investigate via plugin trace logs
3. Logic Apps call Custom APIs         • Fix data issues
4. Status updated per record           • Reset statuscode→1 for retry
                                       • Re-trigger Logic Apps
```

---

## Security Considerations

| Aspect | Implementation |
|--------|---------------|
| **Assembly Signing** | Plugin DLL signed with `.snk` strong name key |
| **Sandbox Isolation** | Plugins execute in Dataverse sandbox (`AssemblyIsolationMode.Sandbox`) |
| **OAuth Authentication** | Interactive ADAL prompt via Daxif — no stored passwords |
| **Token Caching** | `TokenCache.dat` persisted locally, gitignored |
| **Admin Elevation** | Repository layer uses `IOrganizationServiceFactory.CreateOrganizationService(null)` for system-level access |
| **Input Validation** | Fluent `Validator` checks all Custom API parameters before execution |
| **Error Isolation** | Try/Catch per record in Logic Apps — one failure doesn't block the batch |
| **Data Splitting** | Date-based OData filters prevent overlapping processing across instances |
| **ARM Parameters** | Environment-specific values externalized from templates |
| **NuGet Source** | Locked to `nuget.org` via `NuGet.config` — no untrusted feeds |

---

## Repository Metrics

| Metric | Value |
|--------|-------|
| Solution projects | 3 (Plugins, Shared, Tools) |
| C# source files | 30+ |
| Shared framework components | 20+ |
| Custom APIs | 2 |
| ARM templates | 4 (2 workflows + 1 connection + parameters) |
| PowerShell scripts | 6 (config, init, plugin sync, code gen, data model, Logic App deploy) |
| NuGet dependencies | 7 |
| Entity models (auto-generated) | 10+ (ActivityPointer, ActivityParty, Account, Contact, Email, PhoneCall, etc.) |
| Design patterns | 11 |
| Participation type codes supported | 12 (full ActivityParty spec) |
| Logic App concurrency | 50 threads/instance |
| Namespace renaming tool | Included (`RenameSolution.ps1`) |

---

## Author

**Kaustubh Tendulkar**

- GitHub: [@kaustubhtendulkar](https://github.com/kaustubhtendulkar)

---

<p align="center">
  <sub>This is a public showcase of a private production repository.<br/>Source code, plugin assemblies, ARM templates, and deployment scripts are proprietary.<br/>For access inquiries, please contact the author.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Production-brightgreen?style=flat-square" alt="Status"/>
  <img src="https://img.shields.io/badge/License-Proprietary-red?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/Dataverse-Custom%20APIs-742774?style=flat-square" alt="Custom APIs"/>
  <img src="https://img.shields.io/badge/Azure-Logic%20Apps-0089D6?style=flat-square" alt="Logic Apps"/>
</p>