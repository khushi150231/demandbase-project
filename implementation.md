# MarketPulse — Implementation Plan

> Practical development plan derived from the MarketPulse problem statement
> and the system architecture documented in `architecture.md`.
> **Required stack:** MERN (MongoDB, Express.js, React.js, Node.js).

## 1. Stack decision

The problem statement mandates the MERN stack. Use React.js, Node.js,
Express.js, MongoDB, and Mongoose for this project. Replacing Node.js
or Express.js with a Python framework would change the required
architecture and requires approval from the project supervisor.

## 2. Recommended development order

Implement and verify one complete module at a time:

1. Repository and frontend/backend setup.
2. Backend foundation and MongoDB connection.
3. Mongoose models and validation.
4. Authentication and role-based authorization.
5. Company and account management.
6. Contacts and lead management.
7. Demonstration ERP website and activity tracking.
8. Backend intent scoring.
9. Campaign management.
10. Tasks and persisted notifications.
11. Analytics dashboard.
12. Socket.IO delivery.
13. Testing, deployment, and documentation.

Do not build every page using mock data first. Complete each feature
across UI, API, database, permissions, and tests before moving on.

## 3. Repository structure

``` text
demandbase-project/
├── frontend/
│ ├── public/
│ └── src/
│ ├── app/
│ ├── assets/
│ ├── components/
│ ├── features/
│ │ ├── auth/
│ │ ├── dashboard/
│ │ ├── companies/
│ │ ├── contacts/
│ │ ├── leads/
│ │ ├── campaigns/
│ │ ├── tasks/
│ │ ├── notifications/
│ │ └── users/
│ ├── hooks/
│ ├── services/
│ ├── utils/
│ └── main.jsx
├── backend/
│ ├── src/
│ │ ├── config/
│ │ ├── models/
│ │ ├── routes/
│ │ ├── controllers/
│ │ ├── services/
│ │ ├── middleware/
│ │ ├── validators/
│ │ ├── utils/
│ │ ├── app.js
│ │ └── server.js
│ └── tests/
├── docs/
│ ├── architecture.md
│ └── implementation.md
├── .gitignore
└── README.md
```

If the existing repository keeps `architecture.md` at its root, it may
remain there. Keep documentation paths consistent and avoid unnecessary
duplicate copies.

## 4. Phase 0 --- Confirm decisions before coding

The problem statement leaves several details open. Record decisions in
the README or a technical decision log.

 -----------------------------------------------------------------------
 Decision Suggested initial rule
 ----------------------------------- -----------------------------------
 Registration Admin-created accounts or
 controlled registration; never
 allow public users to assign
 themselves Admin

 Company ownership Optional assigned sales
 representative reference

 Visitor identity Demo identity form or seeded demo
 identity linked to a company

 Repeat visit Return in a distinct session for
 the same demo visitor/company

 Event deduplication Client-generated event ID with a
 database uniqueness constraint

 Score decay Do not implement in the first
 release; use the stated weights

 Lead value Add estimated opportunity value and
 agree on currency

 Campaign attribution Preserve campaign ID/tracking code
 on relevant enquiries and leads

 Campaign target reached Define a target count/condition
 before implementing this
 notification

 Deletion Prefer archive/soft-delete where
 historical data is linked
 -----------------------------------------------------------------------

These are implementation recommendations, not additional mandatory PS
requirements. Confirm them with the team or supervisor.

## 5. Phase 1 --- Project setup

### Frontend

Set up React and configure: - React Router. - Tailwind CSS or
Bootstrap. - Axios or Fetch API. - Recharts or Chart.js. - Shared layout
and reusable components.

Create routes for Login, Register (if enabled), Dashboard, Companies,
Company Details, Contacts, Leads, Campaigns, Campaign Details, Tasks,
Notifications, User Management, and Profile.

### Backend

Set up Express and configure: - JSON body parsing. - CORS for the
frontend origin. - Environment variable loading. - Mongoose
connection. - API routes under `/api`. - Not-found middleware. -
Centralized error handling.

Keep `app.js` for Express configuration. Keep `server.js` for database
initialization, HTTP server creation, Socket.IO initialization, and
server startup.

Add `GET /api/health` for a basic service health check. Do not expose
secrets in the response.

**Acceptance checklist** - [ ] Frontend starts locally. - [ ]
Backend starts locally. - [ ] MongoDB connection succeeds. - [ ]
Frontend can call the health endpoint. - [ ] Errors use a consistent
JSON response.

## 6. Phase 2 --- Database models

Implement models in this order:

1. `User`
2. `Company`
3. `Contact`
4. `Lead`
5. `Activity`
6. `Campaign`
7. `CampaignAccount`
8. `Task`
9. `Notification`

### Required model fields

**User** - `name`, unique `email`, `passwordHash`, `role`, `isActive`. -
Roles: `admin`, `sales_manager`, `sales_representative`,
`marketing_manager`.

**Company** - `name`, `website`, `industry`, `location`,
`employeeCount`, `annualRevenue`, `companySize`, `status`,
`intentScore`, `intentClassification`. - Optional account owner/assigned
representative. - Intent score constrained to 0--100.

**Contact** - `firstName`, `lastName`, `email`, `phone`, `designation`,
`company` reference.

**Lead** - `company`, optional `contact`, `assignedTo`, `status`,
`notes`, `followUpAt`, `estimatedValue`. - Stages: `new`, `contacted`,
`qualified`, `proposal`, `negotiation`, `converted`, `lost`.

**Activity** - Optional `company`, `visitorId`, `eventType`, `page`,
`timestamp`, `sessionId`, `metadata`, unique `eventId`. - Events:
homepage visit, product page visit, pricing page visit, brochure
download, contact form submission, repeated visit.

**Campaign** - `name`, `description`, `targetIndustry`,
`targetLocation`, `minimumIntentScore`, `startDate`, `endDate`,
`status`, `createdBy`. - Status: `draft`, `active`, `completed`.

**CampaignAccount** - `campaign`, `company`, `createdAt`. - Unique
compound index on `{ campaign, company }`.

**Task** - `title`, `description`, `assignedTo`, optional `company`,
optional `lead`, `dueDate`, `status`. - Suggested stored statuses:
`pending`, `in_progress`, `completed`. Derive overdue from due date
unless a scheduled status-update process is implemented.

**Notification** - `recipient`, `type`, `title`, `message`, optional
related entity, `readAt`.

### Indexes

Start with: - Unique `User.email`. - Company name and common
filters/sorts: industry, location, size, status, intent score,
revenue. - Contact company reference. - Lead status, assignee, company,
creation date. - Activity company, session, timestamp, unique event
ID. - Campaign status and creator. - Unique CampaignAccount
`{ campaign, company }`. - Task assignee, due date, status. -
Notification recipient and creation date.

Enable timestamps where appropriate. Validate input in the backend and
use Mongoose schema validation. Add indexes based on actual query
patterns rather than indexing every field.

**Acceptance checklist** - [ ] All required collections have
schemas. - [ ] Required fields and enum values are validated. - [ ]
References point to the correct models. - [ ] Duplicate constraints
are enforced by MongoDB indexes. - [ ] Password hashes are excluded
from ordinary API responses.

## 7. Phase 3 --- Authentication and user management

### Backend tasks

1. Implement registration according to the agreed registration policy.
2. Hash passwords using bcrypt before saving.
3. Implement login and password comparison.
4. Issue a signed JWT after successful login.
5. Implement authentication middleware to verify tokens.
6. Implement role authorization middleware.
7. Implement `GET /api/auth/me`.
8. Implement profile update and password change.
9. Implement Admin user listing, creation, update, deactivation, and
 role assignment.

### Frontend tasks

- Login and optional registration forms.
- Authentication context/provider or equivalent state management.
- Central API client.
- Protected routes and login redirects.
- Clear invalid-credential and expired-session feedback.
- Profile and password-change forms.

### Security rules

- Never trust a role sent by the browser.
- Never allow general profile updates to change a user's role.
- Every private backend route must verify authentication.
- Define token expiry and logout/revocation behavior.
- Never log passwords or tokens.

**Acceptance checklist** - [ ] Valid login succeeds; invalid login
fails safely. - [ ] Passwords are stored only as hashes. - [ ]
Missing/invalid tokens cannot access protected APIs. - [ ] Backend
role checks work. - [ ] Users cannot elevate their own privileges. -
[ ] Admin can manage user accounts.

## 8. Phase 4 --- Company management

Implement: - `POST /api/companies` - `GET /api/companies` -
`GET /api/companies/:id` - `PUT /api/companies/:id` -
`DELETE /api/companies/:id` or an archive operation -
`GET /api/companies/:id/contacts` - `GET /api/companies/:id/activities`

The list endpoint must support: - Search by company name. - Filters for
industry, location, company size, and status. - Sorting by intent score
and annual revenue. - Server-side pagination.

Example:

``` http
GET /api/companies?page=1&limit=20&search=ABC&industry=Jewellery&companySize=medium&sortBy=intentScore&order=desc
```

Validate page/limit values, whitelist sortable fields, and cap page
size. Do not pass raw client query objects directly into MongoDB.

Frontend: - Company table with search, filters, sort, pagination. -
Add/edit company form. - Company detail page. - Intent score and
classification display. - Loading, empty, error, and success states. -
Archive confirmation.

**Acceptance checklist** - [ ] CRUD persists in MongoDB. - [ ]
Search, filters, sort, and pagination use backend data. - [ ] Invalid
IDs and missing records return correct errors. - [ ] Users cannot
modify records outside their permitted scope.

## 9. Phase 5 --- Contacts and leads

### Contacts

Implement create/list/detail/update/delete endpoints. Support filtering
by company and searching contacts. Validate the company reference before
saving.

Frontend: contact directory, contact form, and company-specific contact
list.

### Leads

Implement lead creation, company/contact association, assignment, status
update, notes, follow-up scheduling, and conversion tracking.

Validate that a selected contact belongs to the selected company.
Validate stage values and assignment permissions.

Frontend: - Lead table with status and assignee filters. - Lead
create/edit form. - Lead details with notes and follow-up date. - Stage
control. - Assignment interface for authorized managers.

**Acceptance checklist** - [ ] One company can have multiple
contacts. - [ ] Leads reference valid companies and contacts. - [ ]
Sales Representatives see only assigned leads. - [ ] Sales Managers
can view team leads. - [ ] Stage changes and assignments are validated
by the backend.

## 10. Phase 6 --- Demonstration ERP website and activity tracking

Build the fictional ERP demonstration website with: - Homepage. -
Product page. - Pricing page. - About page. - Contact page. - Brochure
download.

### Tracking event mapping

 User action Suggested event enum Points
 ------------------------------ --------------------------- --------
 Homepage opened `homepage_visit` +5
 Product page opened `product_page_visit` +10
 Pricing page opened `pricing_page_visit` +20
 Brochure downloaded `brochure_download` +15
 Contact form submitted `contact_form_submission` +30
 Return in a distinct session `repeated_visit` +10

The enum names are implementation choices; map them consistently to the
PS terminology.

### Tracking workflow

1. Create or retrieve visitor and session identifiers.
2. Associate the visitor with a company through a demo form or seeded
 identity.
3. Generate a unique event ID for each event.
4. Send the event to `POST /api/activities`.
5. Validate event type, page, session, and company association on the
 backend.
6. Store the event and pass it to the scoring service.
7. Display the event in the company's activity timeline.

The PS explicitly says commercial-grade anonymous visitor identification
and IP-based company enrichment are not expected. Do not build or claim
those capabilities.

For contact form submissions, validate the form, record the activity,
and optionally create a lead. Preserve campaign attribution if the demo
visitor arrived through a campaign.

**Acceptance checklist** - [ ] All required demo pages exist. - [ ]
Each required action records an event. - [ ] Events are visible in the
company activity timeline. - [ ] Unknown visitors are not incorrectly
assigned to a company. - [ ] Repeat visits follow the documented
session rule.

## 11. Phase 7 --- Intent scoring engine

Implement scoring in a dedicated backend service, not in React and not
inside route handlers.

### Scoring rules from the PS

 Activity Points
 ------------------------- --------
 Homepage visit +5
 Product page visit +10
 Pricing page visit +20
 Brochure download +15
 Contact form submission +30
 Repeated website visit +10

### Classification

 Normalized score Classification
 ------------------ ----------------
 0--39 Low Intent
 40--69 Medium Intent
 70--100 High Intent

``` js
const normalizedScore = Math.min(rawScore, 100);
```

### Processing steps

1. Receive a validated activity.
2. Check whether its event ID was already processed.
3. If duplicate, do not award points again.
4. Persist the event with its unique deduplication key.
5. Apply the corresponding points.
6. Normalize the score to 100.
7. Determine the classification.
8. Update the company score.
9. If the company crosses into High Intent, create a notification.
10. Emit the notification only after it is persisted.

Use a MongoDB transaction where supported, or another retry-safe
processing design. A frontend-only duplicate check is insufficient;
enforce uniqueness in the database.

Do not introduce score decay, machine learning, or extra weights in the
first release. The PS does not define all repeat-visit and
scoring-window semantics, so document the team's chosen rule.

### Tests

Test every event weight, score cap, classification boundaries (39/40 and
69/70), duplicate submissions, unknown visitors, concurrent duplicate
submissions, and high-intent notification behavior.

**Acceptance checklist** - [ ] Backend activity ingestion updates
company scores. - [ ] Score never exceeds 100. - [ ] Classification
matches the specified bands. - [ ] Duplicate events do not award
points twice. - [ ] Company details show score and breakdown. - [ ]
Company list can sort by intent score.

## 12. Phase 8 --- Campaign management

Implement campaign create/list/detail/update/archive, audience
filtering, company selection, and campaign analytics.

Audience criteria: - Industry. - Location. - Minimum intent score. -
Company size.

The backend finds matching companies. The Marketing Manager reviews and
selects target companies. Save associations in `CampaignAccounts` and
enforce its unique compound index.

Campaign statuses: `draft`, `active`, `completed`.

Required campaign analytics: - Total targeted companies. - Total
contacts targeted. - Number of enquiries. - Number of converted leads. -
Campaign conversion rate.

Preserve campaign ID/tracking code on relevant demo enquiries and leads
so attribution is traceable. Do not infer campaign attribution from
timing alone.

Recommended initial conversion-rate definition:

`converted campaign-attributed leads / all campaign-attributed leads * 100`

Return zero when the denominator is zero. Confirm the denominator with
the team before implementation.

**Acceptance checklist** - [ ] Marketing Manager can manage
campaigns. - [ ] Audience criteria return matching companies. - [ ]
A company cannot be associated twice with the same campaign. - [ ]
Analytics use persisted data and defined attribution. - [ ] Other
roles cannot manage campaigns without permission.

## 13. Phase 9 --- Tasks and notifications

### Tasks

Implement task creation, assignment, company/lead association, due
dates, status updates, completion, and pending/overdue views.

Suggested stored statuses: - `pending` - `in_progress` - `completed`

An incomplete task past its due date can be displayed as overdue. If
storing `overdue` as a status, implement a scheduled update process.

### Required notification triggers

1. High-intent company identified.
2. New lead assigned.
3. Follow-up task approaching due date.
4. Lead status changed.
5. Campaign reaches its defined target.

Persist notification records in MongoDB. Users must be able to retrieve
notifications after being offline.

**Acceptance checklist** - [ ] Users manage tasks within their
permissions. - [ ] Pending, in-progress, completed, and overdue views
work. - [ ] Required events create notification records. - [ ] Users
can list and mark their own notifications read. - [ ] Users cannot
access another user's private notifications.

## 14. Phase 10 --- Analytics dashboard

Implement `GET /api/analytics/dashboard` using MongoDB aggregation
pipelines.

Required summary metrics: - Total companies. - Total contacts. - Total
leads. - High-intent accounts. - Active campaigns. - Converted leads. -
Conversion rate. - Revenue pipeline.

Required charts: 1. Leads by status. 2. Companies by industry. 3.
Monthly lead generation. 4. Campaign performance. 5. High-intent
companies. 6. Sales representative performance.

Metric definitions: - High-intent accounts: companies with normalized
intent score at least 70. - Conversion rate: converted leads / total
leads × 100; return zero for a zero denominator. - Revenue pipeline: sum
of estimated values for open opportunities. Define which stages count as
open and use one consistent currency. - Campaign performance: use the
agreed campaign attribution rules.

Apply role and record-scope filters before aggregation. Frontend charts
must use API data, not hardcoded values.

**Acceptance checklist** - [ ] Dashboard metrics are computed from
MongoDB records. - [ ] Charts receive data from backend endpoints. -
[ ] Aggregates match seeded test data. - [ ] Users see only
authorized metrics. - [ ] Data refreshes after relevant changes.

## 15. Phase 11 --- Socket.IO integration

Add real-time delivery after persisted notifications work.

Backend: 1. Create an HTTP server from the Express app. 2. Attach
Socket.IO to that server. 3. Authenticate socket connections. 4. Join
each user to a private room such as `user:<userId>`. 5. Persist
notification before emitting it. 6. Emit `notification:new` to the
recipient's room.

Frontend: 1. Connect after authentication. 2. Listen for
`notification:new`. 3. Update notification list/count. 4. Clean up
listeners on logout/unmount. 5. Fetch notification history after
reconnect.

MongoDB is the source of truth; Socket.IO is only the delivery channel.

**Acceptance checklist** - [ ] Only authenticated users join private
rooms. - [ ] Notifications reach the intended user. - [ ] Offline
users can retrieve missed notifications. - [ ] Reconnects do not
create duplicate notification records.

## 16. API contract

Use `/api` as the common prefix and consistent JSON responses.

Success:

``` json
{
 "success": true,
 "data": {
 "id": "resource-id"
 }
}
```

Paginated list:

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

Error:

``` json
{
 "success": false,
 "message": "A human-readable error message",
 "code": "VALIDATION_ERROR",
 "details": []
}
```

Use appropriate status codes: `200`, `201`, `204`, `400`, `401`, `403`,
`404`, `409`, `422` (if used consistently), and `500`. Validate
ObjectIds and query parameters, whitelist sortable fields, and never
expose stack traces in production.

### Main endpoint checklist

 -----------------------------------------------------------------------
 Module Endpoints
 ----------------------------------- -----------------------------------
 Auth `POST /auth/register`,
 `POST /auth/login`, `GET /auth/me`

 Users `GET /users`, `PUT /users/:id` plus
 Admin management routes

 Companies `GET/POST /companies`,
 `GET/PUT/DELETE /companies/:id`

 Contacts `GET/POST /contacts`,
 `GET/PUT/DELETE /contacts/:id`

 Leads `GET/POST /leads`,
 `GET/PUT /leads/:id`,
 `POST /leads/:id/notes`

 Activities `GET/POST /activities`

 Campaigns `GET/POST /campaigns`,
 `GET/PUT/DELETE /campaigns/:id`,
 `POST /campaigns/:id/accounts`

 Tasks `GET/POST /tasks`,
 `PUT /tasks/:id`,
 `PATCH /tasks/:id/status`

 Notifications `GET /notifications`,
 `PATCH /notifications/:id/read`

 Analytics `GET /analytics/dashboard`
 -----------------------------------------------------------------------

## 17. Frontend quality checklist

For every page: - [ ] Responsive layout and reusable components. - \[
\] Correct routing and role-aware navigation. - [ ] Loading, empty,
success, and error states. - [ ] Form validation and meaningful
messages. - [ ] Backend permission errors handled. - [ ] Search and
pagination integrated with APIs. - [ ] No hardcoded business data in
final views. - [ ] Accessible labels and keyboard-operable controls
where practical.

## 18. Testing strategy

Use Postman for API testing as required by the PS. Add automated tests
where practical.

**Authentication:** valid/invalid registration and login,
expired/missing JWT, role denial, privilege escalation attempt, password
hash exclusion.

**Companies/contacts/leads:** CRUD, archive, filters, sorting,
pagination, invalid references, lead assignment scope, status
validation.

**Activities/scoring:** valid/invalid events, company association,
duplicate event, score cap, classification boundaries, concurrent
duplicate submissions, high-intent notification.

**Campaigns:** audience filtering, duplicate company association,
attribution, enquiry/conversion metrics, role permissions.

**Tasks/notifications:** assignment, due dates, overdue behavior,
notification ownership, persistence, socket delivery, reconnect.

**Analytics/frontend:** compare aggregation output to known data, test
role-scoped metrics, route protection, forms, loading/error states,
responsive layouts.

## 19. Environment and local development

Backend `.env.example`:

``` dotenv
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/marketpulse
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
CLIENT_ORIGIN=http://localhost:5173
```

Frontend `.env.example`:

``` dotenv
VITE_API_BASE_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

These are placeholders, not credentials. Add `.env` to `.gitignore`.
Never commit passwords, database credentials, API keys, or real user
data.

Local startup sequence: 1. Install dependencies in `backend/` and
`frontend/`. 2. Start local MongoDB or configure MongoDB Atlas. 3.
Create backend and frontend `.env` files from their examples. 4. Start
backend and frontend. 5. Verify `/api/health`. 6. Create a test Admin
according to the registration policy. 7. Test login and a protected API
in Postman.

Define the exact npm scripts in each `package.json`; do not assume
scripts exist before scaffolding.

## 20. Git commit workflow

Use small commits for one logical change at a time. Suggested sequence:

1. `chore: initialize frontend and backend workspaces`
2. `chore: configure express server and database connection`
3. `feat: add initial mongoose models`
4. `feat: implement authentication and jwt middleware`
5. `feat: add role based authorization`
6. `feat: implement company management APIs`
7. `feat: build company management pages`
8. `feat: add contact management`
9. `feat: implement lead assignment and pipeline`
10. `feat: add demo website activity tracking`
11. `feat: implement duplicate safe intent scoring`
12. `feat: add campaign audience management`
13. `feat: implement task management`
14. `feat: add persisted notifications`
15. `feat: add dashboard analytics`
16. `feat: integrate socket notifications`
17. `test: cover core workflows and permissions`
18. `docs: add setup and api documentation`

Do not commit `node_modules`, build output, `.env` files, secrets, or
real user data.

## 21. Final definition of done

- [ ] Four roles exist and backend permissions are enforced.
- [ ] Admin can manage users.
- [ ] Companies support CRUD/archive, search, filters, sort, and
 pagination.
- [ ] Contacts are linked to companies.
- [ ] Leads support assignment, stages, notes, and follow-ups.
- [ ] Demonstration ERP website has all required pages.
- [ ] Required visitor activities are recorded.
- [ ] Backend scoring follows the PS weights and score bands.
- [ ] Duplicate events cannot award points twice.
- [ ] Campaigns support audience criteria and selected companies.
- [ ] Campaign metrics use persisted and attributed data.
- [ ] Dashboard metrics/charts use backend data.
- [ ] Tasks support assignment, due dates, and status.
- [ ] Notifications persist and are delivered through Socket.IO.
- [ ] API/UI loading and error states are implemented.
- [ ] Postman collection covers major endpoints.
- [ ] `.env.example` and setup instructions exist.
- [ ] No secrets are committed.
- [ ] Deployed application demonstrates the full workflow.

## 22. Final demo scenario

1. Admin creates a Sales Manager, Sales Representative, and Marketing
 Manager.
2. Add **ABC Jewellery** as a prospect company.
3. Add contacts such as a CEO and IT Manager.
4. Sales Manager creates a lead and assigns it to the Sales
 Representative.
5. A visitor selects ABC Jewellery in the demonstration website
 identity form.
6. The visitor opens homepage, product, and pricing pages, downloads
 the brochure, and submits an enquiry.
7. MarketPulse records events and updates the company's intent score.
8. The company appears in the correct intent category; a high-intent
 notification is created when the threshold is reached.
9. Marketing Manager creates a campaign for jewellery companies in
 India with intent score at least 60 and selects ABC Jewellery.
10. Sales Representative follows up, updates the lead stage, and
 completes a task.
11. Dashboard metrics reflect the persisted company, activity, lead,
 campaign, and conversion records.

This scenario demonstrates the end-to-end workflow in the supplied
problem statement without relying on hardcoded dashboard data.

------------------------------------------------------------------------

**Implementation principle:** Complete and test one end-to-end module at
a time. Keep business rules on the backend, enforce permissions at the
API boundary, and use the database as the source of truth.