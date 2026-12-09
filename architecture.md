# MarketPulse --- System Architecture

> **Document type:** Technical architecture and implementation
> blueprint\
> **Project:** MarketPulse --- AI-Powered B2B Sales & Marketing
> Intelligence Platform\
> **Architecture basis:** Supplied MarketPulse project statement\
> **Primary stack required by the PS:** MERN (MongoDB, Express.js,
> React.js, Node.js)

------------------------------------------------------------------------

## 1. Executive Summary

MarketPulse is a B2B sales and marketing intelligence platform for
identifying potential customer companies, managing contacts and sales
leads, recording engagement activity, calculating buying intent,
organizing marketing campaigns, and monitoring performance.

The system is designed as a role-aware web application with: - A React
frontend for the application workspace and the demonstration ERP
website. - A Node.js and Express REST API for authentication, business
workflows, validation, and analytics. - MongoDB with Mongoose for
persistent application data. - A backend intent-scoring service that
recalculates company scores from recorded activities. - Socket.IO for
real-time notifications, backed by persisted notification records.

The project statement explicitly requires the MERN stack. Although this
document is written from a full-stack architecture perspective, it does
**not** replace the required stack with Python. A Python backend would
be a change to the assignment requirements and should only be considered
if the project supervisor approves it.

## 2. Scope and Architecture Decisions

### 2.1 In-scope capabilities

1.  Authentication, user profiles, password changes, and role-based
    authorization.
2.  Company/account management with search, filters, sorting, and
    server-side pagination.
3.  Contact management linked to companies.
4.  Lead management linked to companies and contacts, including
    assignment, pipeline stages, notes, and follow-ups.
5.  A demonstration ERP website that records visitor events.
6.  Backend buying-intent scoring with a maximum normalized score of
    100.
7.  Campaign creation, audience definition, account selection, and
    campaign performance metrics.
8.  Analytics dashboard backed by MongoDB data and aggregation
    pipelines.
9.  Task management and persisted, real-time notifications.
10. Testing, deployment configuration, and project documentation.

### 2.2 Optional extensions --- not part of the initial core

The project statement lists these as advanced extensions: - AI-powered
account summaries. - AI sales assistant. - Natural-language company
search. - Advanced intent scoring. - AI campaign content generation.

These should be implemented only after the core application is working.
They must not be treated as prerequisites for the first usable release.

### 2.3 Explicit educational-project boundaries

-   Visitor-to-company association may use a simulated company identity
    or a demonstration form.
-   Commercial-grade anonymous visitor identification and IP-based
    company enrichment are not required.
-   Email delivery and advertising integrations are not mandatory;
    campaign engagement may be simulated or recorded through the
    demonstration website.
-   The product is an educational implementation of core ABM/GTM
    concepts, not a replica of a commercial Demandbase platform.

## 3. Technology Stack

  -----------------------------------------------------------------------
  Layer                   Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Frontend                React.js, JavaScript,   User interface
                          HTML5, CSS3             

  Styling                 Tailwind CSS or         Responsive UI styling
                          Bootstrap               

  Routing                 React Router            Client-side navigation
                                                  and protected pages

  API client              Axios or Fetch          REST API communication

  Charts                  Recharts or Chart.js    Dashboard
                                                  visualizations

  Backend runtime         Node.js                 Server-side JavaScript
                                                  runtime

  API framework           Express.js              REST endpoints and
                                                  middleware

  Database                MongoDB                 Persistent data storage

  ODM                     Mongoose                Schemas, validation,
                                                  references, and queries

  Authentication          JWT                     Authenticated API
                                                  access

  Password security       bcrypt                  Password hashing

  Real-time               Socket.IO               Live notification
                                                  delivery

  File uploads            Multer, where           Brochure or other file
                          applicable              upload handling

  API testing             Postman                 Endpoint verification

  Version control         Git and GitHub          Source control and
                                                  collaboration
  -----------------------------------------------------------------------

### 3.1 Python stack note

The requested role framing was "Python full-stack developer," but the
supplied problem statement states that students **must use MERN** and
that the primary architecture must remain MERN. Therefore: -
**Recommended assignment-compliant implementation:** MERN. - **Python
alternative:** FastAPI or Django REST Framework could replace
Express/Node only if the supervisor permits a stack change. That
alternative is outside the architecture specified here and would no
longer be a strict MERN submission.

## 4. High-Level System Architecture

``` mermaid
flowchart TB
    U[Admin / Sales Manager / Sales Rep / Marketing Manager]
    B[Browser]
    subgraph Client["React Client"]
      APP[MarketPulse Workspace]
      ROUTER[React Router]
      API[API Client]
      SOCKET[Socket.IO Client]
      DEMO[Demonstration ERP Website]
      TRACK[Visitor Tracking Module]
    end
    subgraph Server["Node.js + Express Backend"]
      MW[Auth / RBAC / Validation Middleware]
      ROUTES[REST API Routes]
      CTRL[Controllers]
      SVC[Business Services]
      SCORE[Intent Scoring Service]
      ANALYTICS[Analytics Aggregation Service]
      NOTIFY[Notification Service]
      GATEWAY[Socket.IO Server]
    end
    DB[(MongoDB)]
    FILES[(Brochure / Upload Storage)]

    U --> B
    B --> APP
    APP --> ROUTER
    ROUTER --> API
    APP <--> SOCKET
    DEMO --> TRACK
    TRACK --> API
    API --> MW --> ROUTES --> CTRL --> SVC
    SVC --> DB
    SVC --> SCORE --> DB
    SVC --> ANALYTICS --> DB
    SVC --> NOTIFY --> DB
    NOTIFY --> GATEWAY
    GATEWAY <--> SOCKET
    SVC --> FILES
```

### 4.1 Request lifecycle

1.  A user interacts with a React page or the demonstration website.
2.  The frontend sends an HTTP request to the relevant Express endpoint
    using Axios or Fetch.
3.  Middleware validates the request, verifies the JWT where required,
    and checks role permissions.
4.  The route forwards the request to a controller.
5.  The controller delegates business operations to a service.
6.  The service reads or writes MongoDB through Mongoose models.
7.  For activity events, the service invokes the intent-scoring logic
    and persists the updated company score.
8.  For relevant events, the notification service stores a notification
    and emits it to the appropriate connected user through Socket.IO.
9.  The API returns a consistent JSON response; React updates the
    interface and displays loading, success, or error states.

## 5. Application Areas and Frontend Architecture

The frontend should be organized by feature rather than placing all
pages and components in one directory.

``` text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── App.jsx
│   │   ├── router.jsx
│   │   └── providers/
│   ├── assets/
│   ├── components/
│   │   ├── common/
│   │   ├── layout/
│   │   ├── forms/
│   │   ├── tables/
│   │   ├── charts/
│   │   └── feedback/
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── companies/
│   │   ├── contacts/
│   │   ├── leads/
│   │   ├── activities/
│   │   ├── campaigns/
│   │   ├── tasks/
│   │   ├── notifications/
│   │   ├── users/
│   │   └── profile/
│   ├── services/
│   │   ├── apiClient.js
│   │   └── socketClient.js
│   ├── hooks/
│   ├── utils/
│   ├── styles/
│   └── main.jsx
├── .env.example
└── package.json
```

### 5.1 Main application pages

  -----------------------------------------------------------------------
  Page                                Main responsibility
  ----------------------------------- -----------------------------------
  Login / Register                    User authentication

  Dashboard                           Authorized business metrics and
                                      charts

  Companies                           Searchable, filterable account
                                      directory

  Company Details                     Company profile, intent score,
                                      contacts, and activity timeline

  Contacts                            Contact directory and company
                                      associations

  Leads                               Sales pipeline and lead assignment

  Campaigns                           Campaign list and audience
                                      definition

  Campaign Details                    Target accounts and campaign
                                      performance

  Tasks                               Follow-up task management

  Notifications                       Notification history

  User Management                     Admin user and role management

  Profile                             User profile and password
                                      management
  -----------------------------------------------------------------------

### 5.2 Frontend implementation rules

-   Use reusable components for tables, forms, modals, status labels,
    pagination, and charts.
-   Use React Router for navigation.
-   Protect private pages for user experience, but never rely on
    frontend protection as the security boundary.
-   The backend must independently authenticate and authorize every
    protected request.
-   Implement form validation, loading states, empty states, error
    states, and success feedback.
-   Use server-side pagination, filtering, and sorting for company and
    lead lists.
-   Debounce search input where appropriate.
-   Keep API communication in service modules rather than scattering
    request logic throughout components.
-   Render dashboard metrics from API responses, not hardcoded sample
    values.

### 5.3 Role-aware navigation

The frontend may hide navigation items that a role cannot use, but
backend authorization remains mandatory.

  -----------------------------------------------------------------------
  Role                                Main workspace access
  ----------------------------------- -----------------------------------
  Admin                               User administration, all companies,
                                      leads, campaigns, and
                                      application-wide analytics

  Sales Manager                       Accounts, team/representative
                                      management, assignments, lead
                                      conversion, and sales analytics

  Sales Representative                Assigned accounts and leads,
                                      activity history, notes, and
                                      follow-up tasks

  Marketing Manager                   Campaign creation, target
                                      audiences, selected companies, and
                                      marketing analytics
  -----------------------------------------------------------------------

## 6. Backend Architecture

The backend uses a layered structure: - **Routes** define HTTP paths and
middleware composition. - **Middleware** handles authentication,
authorization, validation, and error processing. - **Controllers**
translate HTTP requests into service calls and HTTP responses. -
**Services** contain business rules and coordinate database
operations. - **Models** define MongoDB document schemas and indexes. -
**Utilities** contain reusable helpers that do not belong to a specific
business domain.

``` text
backend/
├── src/
│   ├── config/
│   │   ├── database.js
│   │   ├── env.js
│   │   └── socket.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Company.js
│   │   ├── Contact.js
│   │   ├── Lead.js
│   │   ├── Activity.js
│   │   ├── Campaign.js
│   │   ├── CampaignAccount.js
│   │   ├── Task.js
│   │   └── Notification.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── user.routes.js
│   │   ├── company.routes.js
│   │   ├── contact.routes.js
│   │   ├── lead.routes.js
│   │   ├── activity.routes.js
│   │   ├── campaign.routes.js
│   │   ├── task.routes.js
│   │   ├── notification.routes.js
│   │   └── analytics.routes.js
│   ├── controllers/
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── company.service.js
│   │   ├── lead.service.js
│   │   ├── activity.service.js
│   │   ├── intentScore.service.js
│   │   ├── campaign.service.js
│   │   ├── analytics.service.js
│   │   ├── task.service.js
│   │   └── notification.service.js
│   ├── middleware/
│   │   ├── authenticate.js
│   │   ├── authorize.js
│   │   ├── validateRequest.js
│   │   ├── notFound.js
│   │   └── errorHandler.js
│   ├── validators/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── tests/
├── .env.example
└── package.json
```

### 6.1 Backend responsibilities

-   `app.js`: configure Express, common middleware, routes, and
    centralized error handling.
-   `server.js`: connect to MongoDB, initialize the HTTP server and
    Socket.IO, then start listening.
-   `config/`: database, environment, and Socket.IO configuration.
-   `models/`: Mongoose schemas, validation, references, and indexes.
-   `routes/`: REST endpoint definitions.
-   `controllers/`: request/response handling only.
-   `services/`: business logic and database orchestration.
-   `middleware/`: JWT verification, role checks, validation, and error
    handling.
-   `validators/`: request payload schemas/rules.
-   `utils/`: shared response helpers and small reusable utilities.

Do not put intent scoring, campaign audience logic, or analytics
aggregation directly inside route files.

## 7. Database Architecture

MongoDB is the system of record. The project statement requires these
collections:

  Collection         Purpose
  ------------------ -------------------------------------------
  Users              Application users, credentials, and roles
  Companies          Target business accounts
  Contacts           People associated with companies
  Leads              Sales opportunities
  Activities         Website engagement events
  Campaigns          Marketing campaigns
  CampaignAccounts   Company-to-campaign associations
  Tasks              Follow-up tasks
  Notifications      Persisted user notifications

### 7.1 Relationships

``` mermaid
erDiagram
    USERS ||--o{ LEADS : assigned_to
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ CAMPAIGNS : created_by
    USERS ||--o{ NOTIFICATIONS : receives
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : has
    CONTACTS ||--o{ LEADS : associated_with
    COMPANIES ||--o{ ACTIVITIES : has
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : targeted_by
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : includes
    COMPANIES ||--o{ TASKS : related_to
    LEADS ||--o{ TASKS : follow_up_for
```

References in this diagram represent the intended logical relationships.
Exact optionality and field names should be finalized in the Mongoose
schemas.

### 7.2 Suggested document fields

The following is an implementation-oriented schema proposal based on the
fields and behaviors in the PS. It is not a claim that the source
document mandates every proposed field.

#### Users

-   `name`
-   `email` (unique)
-   `passwordHash`
-   `role` --- `admin`, `sales_manager`, `sales_representative`,
    `marketing_manager`
-   `isActive`
-   timestamps

Never store plaintext passwords. Exclude password hashes from normal API
responses.

#### Companies

-   `name`
-   `website`
-   `industry`
-   `location` (city/country or structured equivalent)
-   `employeeCount`
-   `annualRevenue`
-   `companySize` --- `small`, `medium`, `large`
-   `status` --- `prospect`, `customer`, `inactive`
-   `intentScore` (0--100)
-   `intentClassification` --- `low`, `medium`, `high`
-   `owner` / assigned representative reference, if used for account
    assignment
-   timestamps

#### Contacts

-   `firstName`
-   `lastName`
-   `email`
-   `phone`
-   `designation`
-   `company` (Company reference)
-   timestamps

#### Leads

-   `company` (Company reference)
-   `contact` (Contact reference)
-   `assignedTo` (User reference)
-   `status` --- `new`, `contacted`, `qualified`, `proposal`,
    `negotiation`, `converted`, `lost`
-   `notes` (or a separate notes subdocument structure)
-   `estimatedValue` (useful for the revenue pipeline metric)
-   `followUpAt`
-   timestamps

The PS explicitly names lead stages. The estimated value is a proposed
field to support the required revenue-pipeline metric; confirm its
meaning with the project team.

#### Activities

-   `company` (optional when the visitor is not yet associated with a
    company)
-   `visitorId` or simulated visitor reference
-   `eventType` --- homepage visit, product page visit, pricing page
    visit, brochure download, contact form submission, repeated visit
-   `page`
-   `timestamp`
-   `sessionId`
-   `metadata`
-   `eventKey` or other deduplication identifier

The event record should retain enough information to audit the score
calculation and prevent accidental duplicate processing.

#### Campaigns

-   `name`
-   `description`
-   `targetIndustry`
-   `targetLocation`
-   `minimumIntentScore`
-   `startDate`
-   `endDate`
-   `status` --- `draft`, `active`, `completed`
-   `createdBy` (User reference)
-   timestamps

#### CampaignAccounts

-   `campaign` (Campaign reference)
-   `company` (Company reference)
-   association/selection timestamp
-   optional engagement counters or status, if needed for campaign
    reporting

Use a unique compound index on `{ campaign, company }` to prevent the
same company from being associated with the same campaign more than
once.

#### Tasks

-   `title`
-   `description`
-   `assignedTo` (User reference)
-   `company` (optional Company reference)
-   `lead` (optional Lead reference)
-   `dueDate`
-   `status` --- `pending`, `in_progress`, `completed`, `overdue`
-   timestamps

"Overdue" can be derived when a non-completed task has a due date in the
past. If it is stored as a status, a scheduled update process must keep
it synchronized. Prefer deriving it for display unless a persistent
overdue transition is specifically needed.

#### Notifications

-   `recipient` (User reference)
-   `type`
-   `title`
-   `message`
-   `relatedEntityType` and `relatedEntityId` where applicable
-   `readAt` or `isRead`
-   timestamps

### 7.3 Indexing strategy

Create indexes according to actual query patterns and validate them with
explain plans. Initial candidates:

-   `Users.email`: unique.
-   `Companies.name`: text or normalized search index, depending on
    search implementation.
-   `Companies.industry`, `location`, `companySize`, `status`,
    `intentScore`, and `annualRevenue`: indexes for common
    filters/sorts.
-   `Contacts.company` and possibly `Contacts.email`.
-   `Leads.status`, `Leads.assignedTo`, `Leads.company`, and
    `Leads.createdAt`.
-   `Activities.company`, `Activities.sessionId`,
    `Activities.timestamp`, and a unique deduplication key where event
    semantics permit.
-   `Campaigns.status`, `Campaigns.createdBy`, and campaign dates.
-   `CampaignAccounts`: unique compound `{ campaign, company }`.
-   `Tasks.assignedTo`, `Tasks.dueDate`, `Tasks.status`.
-   `Notifications.recipient` and `Notifications.createdAt`.

Avoid adding every possible index automatically: indexes consume storage
and increase write costs. Verify that each index serves a real query.

## 8. Core Business Workflows

### 8.1 Authentication and authorization

1.  A user submits registration or login credentials.
2.  The backend validates the payload.
3.  On registration, bcrypt hashes the password before saving the user.
4.  On login, bcrypt compares the submitted password with the stored
    hash.
5.  The server issues a signed JWT after successful authentication.
6.  Protected API requests provide the token using the agreed
    authentication mechanism.
7.  Authentication middleware verifies the token and attaches the
    authenticated user context.
8.  Authorization middleware checks the user's role and resource-level
    access before the controller runs.

Registration policy needs a project decision: public self-registration
versus admin-created accounts. Since the PS requires Admin user
management, production-like role assignment should not allow an
untrusted public user to register themselves as Admin.

### 8.2 Company and contact management

-   Authorized users create and maintain company records.
-   Company listing endpoints perform search, filters, sort, and
    pagination on the backend.
-   Company detail responses can include associated contacts and a
    paginated activity timeline.
-   Contacts reference their parent company.
-   Deletion should account for linked leads, activities, tasks, and
    campaign associations. The PS allows deletion or archiving;
    archiving is safer when historical reporting must remain intact.

### 8.3 Lead lifecycle

``` mermaid
stateDiagram-v2
    [*] --> New
    New --> Contacted
    Contacted --> Qualified
    Qualified --> Proposal
    Proposal --> Negotiation
    Negotiation --> Converted
    New --> Lost
    Contacted --> Lost
    Qualified --> Lost
    Proposal --> Lost
    Negotiation --> Lost
```

The backend validates stage changes and assignment permissions. Sales
representatives can manage their assigned leads; Sales Managers can
inspect team leads; Admin has application-wide access.

### 8.4 Visitor activity tracking

The demonstration ERP website contains: - Homepage - Product page -
Pricing page - About page - Contact page - Brochure download

A lightweight tracking module sends an event to the MarketPulse API when
a tracked action occurs.

Suggested flow:

1.  The demonstration site creates or retrieves a session identifier.
2.  For the educational implementation, the visitor may identify a
    simulated company using a form or a demo identity.
3.  The tracking client sends the event type, page, timestamp/session
    context, and permitted metadata.
4.  The backend validates and stores the event.
5.  The backend links the event to a company when the visitor has been
    associated with one.
6.  The scoring service processes the accepted event.
7.  The company timeline reflects the event.

Do not claim that the system can identify arbitrary anonymous companies
from their IP addresses; that is explicitly outside the assignment
requirement.

### 8.5 Intent scoring

The scoring engine must run on the backend. Initial scoring rules from
the PS:

  Activity                    Points
  ------------------------- --------
  Homepage visit                  +5
  Product page visit             +10
  Pricing page visit             +20
  Brochure download              +15
  Contact form submission        +30
  Repeated website visits        +10

Classification:

  Normalized score   Classification
  ------------------ ----------------
  0--39              Low Intent
  40--69             Medium Intent
  70--100            High Intent

Normalization:

`normalizedScore = min(rawScore, 100)`

The source example produces 80 points for one homepage visit, product
page visit, pricing page visit, brochure download, and contact form
submission.

#### Scoring processing flow

``` mermaid
flowchart TD
    A[Receive activity event] --> B[Validate event and company/session association]
    B --> C{Already processed?}
    C -- Yes --> D[Return duplicate-safe result]
    C -- No --> E[Persist activity with deduplication key]
    E --> F[Apply activity points]
    F --> G[Recalculate or increment raw score safely]
    G --> H[Normalize score to 0–100]
    H --> I[Classify Low / Medium / High]
    I --> J[Update company score]
    J --> K{High intent threshold crossed?}
    K -- Yes --> L[Create persisted notification]
    K -- No --> M[Finish]
    L --> N[Emit Socket.IO notification]
    N --> M
```

#### Important scoring design questions

The PS gives event weights and a maximum score, but does not fully
define: - Whether repeated visits mean every return session or a single
repeat-visit event. - Whether a visitor can generate the same event
repeatedly and earn points each time. - Whether scores decay over
time. - Whether a company score is recalculated from all historical
events or from a defined time window.

For the initial implementation, use the literal weights and a clear,
documented repeated-visit rule. Make event processing idempotent using a
unique event identifier or deduplication key. Do not silently introduce
score decay or a time window; those are advanced scoring decisions
requiring agreement.

### 8.6 Campaign management

1.  A Marketing Manager creates a campaign and defines target criteria.
2.  The backend queries companies matching industry, location, minimum
    intent score, and company size.
3.  The manager reviews/selects target companies.
4.  The backend records company-to-campaign associations in
    `CampaignAccounts`.
5.  Campaign details show targeted companies and associated contacts.
6.  Engagement and enquiry events are associated with the campaign where
    tracking context permits.
7.  Campaign analytics calculate enquiries, converted leads, and
    conversion rate.

Campaign conversion rate should use a clearly defined denominator.
Recommended initial definition:
`converted leads attributed to campaign / total leads attributed to campaign * 100`.
If the project team instead intends companies or contacts as the
denominator, document that choice consistently.

### 8.7 Tasks and notifications

Tasks may be linked to a company, a lead, or both, and are assigned to a
user. Users can see pending, in-progress, completed, and overdue tasks.

Generate notifications for the events specified in the PS: - High-intent
company identified. - New lead assigned. - Follow-up approaching its due
date. - Lead status changed. - Campaign reaches its target.

Persist every notification in MongoDB before emitting it through
Socket.IO. This ensures users can retrieve notifications missed while
offline.

## 9. API Architecture

Use versioned REST endpoints, JSON request/response bodies, and
consistent error handling. The following endpoint set starts with the PS
reference endpoints and adds reasonable routes needed to complete the
described workflows.

Base path: `/api`

  -----------------------------------------------------------------------------
  Method                  Endpoint                      Purpose
  ----------------------- ----------------------------- -----------------------
  POST                    `/auth/register`              Register user (subject
                                                        to registration policy)

  POST                    `/auth/login`                 Authenticate user

  POST                    `/auth/logout`                Logout / invalidate
                                                        client session
                                                        according to token
                                                        strategy

  GET                     `/auth/me`                    Get current
                                                        authenticated user

  PUT                     `/users/:id`                  Update permitted user
                                                        fields

  GET                     `/users`                      List users (Admin /
                                                        permitted managers)

  GET                     `/companies`                  List, search, filter,
                                                        sort, paginate
                                                        companies

  POST                    `/companies`                  Create company

  GET                     `/companies/:id`              Get company details

  PUT                     `/companies/:id`              Update company

  DELETE                  `/companies/:id`              Delete or archive
                                                        company

  GET                     `/companies/:id/activities`   Company activity
                                                        timeline

  GET                     `/companies/:id/contacts`     Contacts for company

  GET                     `/contacts`                   List/search contacts

  POST                    `/contacts`                   Create contact

  GET                     `/contacts/:id`               Get contact

  PUT                     `/contacts/:id`               Update contact

  DELETE                  `/contacts/:id`               Delete contact

  GET                     `/leads`                      List leads within
                                                        user's access scope

  POST                    `/leads`                      Create lead

  GET                     `/leads/:id`                  Get lead details

  PUT                     `/leads/:id`                  Update lead, stage, or
                                                        assignment

  POST                    `/leads/:id/notes`            Add lead note

  GET                     `/activities`                 Query activity records

  POST                    `/activities`                 Record tracked activity

  GET                     `/campaigns`                  List campaigns

  POST                    `/campaigns`                  Create campaign

  GET                     `/campaigns/:id`              Campaign details

  PUT                     `/campaigns/:id`              Update campaign

  DELETE                  `/campaigns/:id`              Delete/archive campaign

  POST                    `/campaigns/:id/accounts`     Add selected target
                                                        companies

  GET                     `/campaigns/:id/analytics`    Campaign performance

  GET                     `/tasks`                      List tasks within
                                                        user's access scope

  POST                    `/tasks`                      Create task

  PUT                     `/tasks/:id`                  Update task

  PATCH                   `/tasks/:id/status`           Update task status

  GET                     `/notifications`              Get current user's
                                                        notifications

  PATCH                   `/notifications/:id/read`     Mark notification as
                                                        read

  GET                     `/analytics/dashboard`        Dashboard metrics and
                                                        chart data
  -----------------------------------------------------------------------------

### 9.1 List endpoint query conventions

Example:

`GET /api/companies?page=1&limit=20&search=abc&industry=Jewellery&companySize=medium&status=prospect&sortBy=intentScore&order=desc`

Recommended response envelope:

``` json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 0,
    "totalPages": 0
  }
}
```

### 9.2 Error response convention

``` json
{
  "success": false,
  "message": "A human-readable error message",
  "code": "VALIDATION_ERROR",
  "details": []
}
```

Use appropriate HTTP status codes, including: - `200` successful
read/update. - `201` successful creation. - `204` successful deletion
with no response body, if chosen consistently. - `400` malformed or
invalid input. - `401` missing/invalid authentication. - `403`
authenticated but not authorized. - `404` resource not found. - `409`
duplicate/conflicting operation. - `422` semantically invalid state
transition, if used consistently. - `500` unexpected server error.

Never return stack traces, secrets, or password hashes to clients.

## 10. Role-Based Access Control

Authorization must be enforced on the backend at both role and resource
level.

  -----------------------------------------------------------------------------
  Capability               Admin  Sales Manager            Sales      Marketing
                                                  Representative        Manager
  --------------- -------------- -------------- ---------------- --------------
  Manage users               Yes             No               No             No
  and roles                                                      

  View all                   Yes            Yes   Assigned scope       Yes, for
  companies                                                           targeting

  Create/update              Yes            Yes  Within assigned    Read/target
  companies                                       scope, subject          scope
                                                       to policy 

  View team leads            Yes            Yes   Assigned leads  No by default

  Assign leads               Yes            Yes    No by default             No

  Update assigned            Yes            Yes              Yes             No
  lead status                                                    

  Create/manage              Yes  No by default               No            Yes
  campaigns                                                      

  View sales                 Yes            Yes Own performance,  No by default
  analytics                                           if enabled 

  View marketing             Yes  No by default    No by default            Yes
  analytics                                                      

  Manage own                 Yes            Yes              Yes            Yes
  tasks                                                          

  View own                   Yes            Yes              Yes            Yes
  notifications                                                  
  -----------------------------------------------------------------------------

This matrix is a proposed implementation interpretation of the
responsibilities in the PS. Confirm any ambiguous cross-role access
rules with the project team before coding. A role check alone is
insufficient where records are assigned to specific representatives;
services must also enforce ownership/team scope.

## 11. Analytics Architecture

Dashboard values must be computed from stored data and returned by
backend APIs. Use MongoDB aggregation pipelines for analytical queries,
as required by the PS.

Required summary metrics: - Total companies. - Total contacts. - Total
leads. - High-intent accounts. - Active campaigns. - Converted leads. -
Conversion rate. - Revenue pipeline.

Required charts: 1. Leads by status. 2. Companies by industry. 3.
Monthly lead generation. 4. Campaign performance. 5. High-intent
companies. 6. Sales representative performance.

### 11.1 Metric definitions to standardize

-   **Total companies:** count of companies included in the requesting
    user's authorized scope.
-   **Total contacts:** count of contacts in the same authorized scope.
-   **Total leads:** count of leads in scope.
-   **High-intent accounts:** companies whose normalized intent score is
    at least 70.
-   **Active campaigns:** campaigns with active status (and, if desired,
    within their date window).
-   **Converted leads:** leads with `converted` status.
-   **Conversion rate:** converted leads divided by total leads,
    multiplied by 100; return zero when the denominator is zero.
-   **Revenue pipeline:** sum of estimated values for open
    opportunities. The project team must define exactly which lead
    stages count as open and ensure `estimatedValue` is populated
    consistently.

Apply authorization filters before aggregation so users cannot infer
data outside their scope.

## 12. Real-Time Notification Architecture

-   The Express HTTP server and Socket.IO server should share the same
    underlying HTTP server.
-   Authenticate socket connections using the same identity model as the
    API.
-   Join each authenticated socket to a user-specific room, such as
    `user:<userId>`.
-   When a notification event occurs, first persist the notification in
    MongoDB.
-   Then emit the saved notification to the recipient's room.
-   The frontend updates its notification indicator and notification
    list.
-   On reconnect, the client fetches unread/recent notifications from
    the REST API.

Socket events can use a consistent naming convention such as: -
`notification:new` - `notification:read`

Do not treat socket delivery as the only storage mechanism.

## 13. Security Architecture

Minimum controls based on the project statement and implementation best
practices:

1.  Hash passwords with bcrypt; never store plaintext passwords.
2.  Sign and verify JWTs using a secret stored in environment variables.
3.  Use short, appropriate token lifetimes and define a
    logout/revocation strategy.
4.  Protect every private API with authentication middleware.
5.  Enforce role and record-level authorization on the backend.
6.  Validate and sanitize incoming data before database writes.
7.  Validate MongoDB ObjectIds before querying by ID.
8.  Use Mongoose schema validation and unique indexes where appropriate.
9.  Do not expose password hashes or sensitive internal fields in API
    responses.
10. Store secrets and database credentials only in environment
    variables.
11. Configure CORS for known frontend origins.
12. Apply request size limits and sensible rate limits, especially on
    authentication and public tracking endpoints.
13. Restrict upload file types and sizes if Multer is used.
14. Avoid logging passwords, JWTs, or sensitive visitor metadata.
15. Use HTTPS in deployed environments.

The project statement requires secure authentication, protected APIs,
input validation, RBAC, and environment-based secrets. Additional
controls above are recommended engineering safeguards.

## 14. Reliability, Performance, and Maintainability

-   Use server-side pagination for large lists.
-   Add indexes for frequently filtered and sorted fields.
-   Use MongoDB aggregation for dashboard analytics.
-   Avoid unnecessary API calls and React re-renders.
-   Debounce search inputs.
-   Use centralized error handling and consistent status codes.
-   Handle missing records and invalid ObjectIds explicitly.
-   Make activity ingestion duplicate-safe.
-   Keep business logic in services rather than controllers or routes.
-   Use timestamps consistently.
-   Prefer archive/soft-delete behavior where historical reporting
    depends on retained records.
-   Keep API and frontend error states understandable to users.

## 15. Environment Configuration

Example backend `.env.example`:

``` dotenv
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/marketpulse
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
CLIENT_ORIGIN=http://localhost:5173
```

Example frontend `.env.example`:

``` dotenv
VITE_API_BASE_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

These are example variable names, not real credentials. Do not commit an
actual `.env` file or secrets to GitHub.

## 16. Testing Strategy

Use Postman for backend API testing as required by the PS. Add automated
tests where practical.

### 16.1 Authentication and authorization

-   Valid and invalid registration data.
-   Correct and incorrect login credentials.
-   Missing, invalid, and expired JWTs.
-   Access denied for disallowed roles.
-   Resource-level access denied for unassigned records.
-   Password hash never appears in API responses.

### 16.2 Business modules

-   Company create/read/update/archive.
-   Search, filters, sort, and pagination.
-   Contact-to-company association.
-   Lead creation, assignment, and stage changes.
-   Activity event recording and company association.
-   Duplicate activity event does not score twice.
-   Intent score normalization and classification at boundaries 39/40
    and 69/70.
-   Campaign audience filtering and account association.
-   Campaign analytics and conversion-rate denominator.
-   Task creation, assignment, due date, and completion.
-   Notification persistence and socket delivery.

### 16.3 Dashboard and frontend

-   Aggregation results match seeded database records.
-   Role-scoped metrics do not leak other teams' data.
-   Loading, empty, success, and API-failure states render correctly.
-   Forms show meaningful validation feedback.
-   Responsive layout and navigation are checked.

## 17. Deployment Architecture

The PS requires a deployed application but does not prescribe a hosting
provider. A deployment can use: - A static frontend host for the React
build. - A Node.js-compatible application host for Express and
Socket.IO. - MongoDB Atlas or another reachable MongoDB deployment. - A
persistent or object-storage location for uploaded brochures, if uploads
are implemented.

``` mermaid
flowchart LR
    USER[User Browser] --> FE[Hosted React App]
    FE --> API[Hosted Node / Express API]
    FE <--> WS[Socket.IO Endpoint]
    API --> DB[(MongoDB Atlas)]
    API --> STORAGE[File / Object Storage]
    WS <--> API
```

Deployment checklist: - Configure production environment variables. -
Restrict CORS to the deployed frontend origin. - Use HTTPS. - Configure
MongoDB network access and credentials securely. - Ensure the hosting
environment supports long-lived Socket.IO connections. - Configure file
storage appropriately if uploads are enabled. - Verify production API
URLs and socket URLs. - Test authentication, role permissions, and all
major workflows after deployment.

## 18. Recommended Development Sequence

The sequence below follows the milestones in the project statement.

  -----------------------------------------------------------------------
  Phase                   Work                    Exit condition
  ----------------------- ----------------------- -----------------------
  1\. Requirement         Workflow, wireframes,   Scope and data model
  analysis and UI         database design, ER     reviewed
  planning                diagram                 

  2\. Frontend foundation React setup, routing,   Navigable UI with
                          layout, dashboard and   reusable components
                          company UI              

  3\. Backend foundation  Express server, MongoDB Core APIs work in
                          connection, schemas,    Postman
                          REST CRUD               

  4\. Authentication and  JWT, bcrypt, protected  Role-based access tests
  authorization           APIs, role checks       pass

  5\. Core business       Contacts, leads,        Main end-to-end account
  modules                 activity tracking,      workflow works
                          intent scoring,         
                          campaigns               

  6\. Advanced core       Analytics, tasks,       Dashboard and
  modules                 notifications,          notifications use real
                          Socket.IO               data

  7\. Testing and         API/UI tests, bug       Deployed application
  deployment              fixes, GitHub,          walkthrough succeeds
                          deployment, demo        
  -----------------------------------------------------------------------

### Suggested implementation order inside the core modules

1.  User and role model.
2.  Company model and CRUD.
3.  Contact model and company relationship.
4.  Lead model, assignment, and stage workflow.
5.  Demonstration website and activity ingestion.
6.  Idempotent intent scoring.
7.  Campaign and campaign-account association.
8.  Task and notification services.
9.  Dashboard aggregation endpoints.
10. Socket.IO live updates and final integration.

## 19. Open Decisions to Confirm Before Implementation

The source PS does not completely specify the following details. Record
decisions in the project README or a technical decision log:

1.  **Registration:** Is public registration enabled, or are users
    created by Admin?
2.  **Account ownership:** Can a company have one assigned sales
    representative, multiple representatives, or only leads assigned
    individually?
3.  **Visitor association:** Which demo form or identity mechanism links
    a visitor to a simulated company?
4.  **Repeat visit definition:** What exact condition triggers the +10
    repeated-visit score?
5.  **Duplicate events:** What identifier makes two tracking submissions
    the same event?
6.  **Scoring history:** Are all accepted events scored indefinitely, or
    is a time window intended?
7.  **Score recalculation:** Should the company score be rebuilt from
    the activity collection periodically, in addition to event-time
    updates?
8.  **Lead value:** What value field and currency should power revenue
    pipeline?
9.  **Campaign attribution:** How are enquiries and converted leads
    attributed to a campaign?
10. **Campaign target reached:** What target value/condition triggers
    this notification?
11. **Deletion policy:** Which records are archived versus permanently
    deleted when linked records exist?
12. **Role boundaries:** What exact company and analytics visibility
    should each role have?

These are implementation decisions, not reasons to block the initial
architecture. Choose and document them before implementing the affected
workflows.

## 20. Final End-to-End System Flow

1.  Admin creates users and assigns roles.
2.  Potential customer companies are added to MarketPulse.
3.  Contacts are linked to companies.
4.  Sales Managers assign accounts/leads; Sales Representatives manage
    their assigned opportunities.
5.  The demonstration ERP website records visitor engagement events.
6.  The backend validates, stores, and deduplicates events.
7.  The backend intent-scoring service updates the company score and
    classification.
8.  High-intent accounts can trigger persisted and real-time
    notifications.
9.  Marketing Managers create campaigns and target companies using
    business criteria.
10. Sales Representatives manage follow-up tasks and lead progression.
11. Managers review dashboard metrics and charts computed from MongoDB
    records.

## 21. Architecture Summary

MarketPulse should be implemented as a modular MERN application with a
React client, an Express REST API, MongoDB/Mongoose persistence,
backend-owned business logic, role-aware authorization, and Socket.IO
notifications. The core design prioritizes traceable account activity,
duplicate-safe intent scoring, maintainable module boundaries, and
analytics based on actual database records.

The architecture intentionally keeps AI features as optional extensions
and respects the educational-project boundaries in the supplied problem
statement.