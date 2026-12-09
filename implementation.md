# MarketPulse – Implementation Plan

> Project: MarketPulse – AI-Powered B2B Sales & Marketing Intelligence Platform  
> Stack: MERN (MongoDB, Express.js, React.js, Node.js)  
> Status: Proposed roadmap. Mark a phase complete only after its code is implemented and tested.

---

## 1. Implementation Goal

Build a web-based platform that helps a business identify potential customer companies, manage contacts and leads, track website engagement, estimate buying intent, organize marketing campaigns, and monitor sales and marketing performance.

### Example business scenario

A company sells ERP software to jewellery manufacturers, wholesalers, and retailers. MarketPulse will help it maintain a centralized database of these businesses, understand their engagement, prioritize promising accounts, and select suitable campaign audiences.

## 2. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React.js | User interface, forms, tables, dashboards |
| Backend runtime | Node.js | Server-side JavaScript execution |
| Backend framework | Express.js | REST APIs, middleware, request handling |
| Database | MongoDB | Persistent application data |
| ODM | Mongoose | Schemas, validation, database operations |
| Authentication | JWT and bcrypt | Token-based authentication and password hashing |
| Real-time communication | Socket.IO | Live notifications |
| API style | REST with JSON | Frontend-backend communication |

Use environment variables for configuration and secrets. Never commit credentials, JWT secrets, or database connection strings.

## 3. Development Principles

1. Build and verify the core application before optional AI features.
2. Keep routes, controllers, services, models, and middleware separate.
3. Keep business-critical calculations on the backend.
4. Validate incoming data at the API boundary.
5. Enforce authorization on the backend, not only by hiding frontend controls.
6. Use consistent API response and error formats.
7. Test each module before moving to the next phase.
8. Provide responsive layouts and loading, empty, success, and error states.
9. Do not mark a feature complete until its acceptance criteria pass.

## 4. Suggested Repository Structure

Adapt this structure to the existing repository rather than replacing files unnecessarily.

    MarketPulse/
    ├── client/
    │   └── src/
    │       ├── components/
    │       ├── pages/
    │       ├── services/
    │       ├── hooks/
    │       ├── context/
    │       └── assets/
    ├── server/
    │   └── src/
    │       ├── config/
    │       ├── models/
    │       ├── routes/
    │       ├── controllers/
    │       ├── services/
    │       ├── middleware/
    │       ├── utils/
    │       ├── app.js
    │       └── server.js
    ├── docs/
    ├── architecture.md
    ├── implementation.md
    └── README.md

## 5. Implementation Phases

### Phase 0 – Requirement Review and Project Setup

**Tasks**
- Review project requirements and system architecture.
- Inspect the current repository before creating or modifying files.
- Confirm frontend and backend folder structure.
- Initialize React and Express only if they do not already exist.
- Configure environment variables and .gitignore.
- Add a health-check endpoint and basic error handling.
- Connect the backend to MongoDB.

**Deliverables**
- Running frontend development server.
- Running Express backend.
- Successful MongoDB connection.
- Example environment file containing variable names only, never real secrets.

**Acceptance criteria**
- Frontend and backend start successfully.
- Backend health endpoint responds successfully.
- Database connection failures are handled clearly.

### Phase 1 – Database Design and Models

**Tasks**
- Design Mongoose schemas and relationships.
- Add schema validation, required fields, timestamps, and appropriate indexes.
- Define references between related records.
- Decide which relationships should use references and which small, bounded data can be embedded.

**Core collections**
- Users
- Companies
- Contacts
- Leads
- Activities
- Campaigns
- CampaignAccounts
- Tasks
- Notifications

**Acceptance criteria**
- Models can create and retrieve valid records.
- Invalid required data is rejected.
- Relationships can be queried correctly.
- Indexes support frequently used filters and lookups.

### Phase 2 – Authentication and User Management

**Tasks**
- Implement registration and login APIs.
- Hash passwords using bcrypt; never store plain-text passwords.
- Generate and verify JWTs.
- Add authentication middleware for protected routes.
- Implement role-based authorization for Admin, Sales Manager, Sales Representative, and Marketing Manager.
- Add user profile and account-management operations as required.
- Handle invalid credentials, expired or missing tokens, and unauthorized access.

**Acceptance criteria**
- Valid users can register and log in.
- Passwords are stored as hashes.
- Protected endpoints reject unauthenticated requests.
- Users cannot access actions outside their assigned role.
- Authentication and authorization failures return appropriate HTTP status codes.

### Phase 3 – Company and Account Management

**Tasks**
- Build company create, read, update, and delete/archive APIs.
- Store company details such as name, industry, location, company size, and relevant business information.
- Add search, filtering, sorting, and pagination.
- Build React pages for company list, company details, and company form.
- Show the company's contacts, leads, activities, and intent score when available.

**Acceptance criteria**
- Authorized users can manage company records.
- Search and filters return matching companies.
- Pagination works without loading the entire dataset.
- Invalid company data is rejected by the backend.

### Phase 4 – Contact and Lead Management

**Tasks**
- Implement contact CRUD operations.
- Associate contacts with the correct company.
- Implement lead creation and management.
- Support relevant lead details, ownership, and status.
- Add search, filters, and pagination.
- Build contact and lead list, detail, and form interfaces.
- Enforce record access and role permissions on the backend.

**Acceptance criteria**
- Contacts are associated with the correct company.
- Leads can be created, viewed, and updated by authorized users.
- Invalid or inaccessible record operations are rejected.
- The UI reflects successful changes and displays API errors.

### Phase 5 – Website Activity Tracking

**Tasks**
- Define the activity event format.
- Record associated company or demonstration visitor ID, event type, visited page, timestamp, session identifier, and optional metadata.
- Track homepage visits, product page visits, pricing page visits, brochure downloads, contact form submissions, and repeated website visits.
- Create an API to receive activity events.
- Validate events and associate them with a company or simulated visitor.
- Display activities in the company's activity timeline.
- Add a unique event identifier or equivalent duplicate check.

**Important scope note**

This educational project can use simulated company identities or a demonstration form to associate visitors with companies. Commercial-grade anonymous visitor identification and IP-based company enrichment are not required.

**Acceptance criteria**
- Valid activity events are stored.
- Activity records contain the required event details.
- Company activity timelines show the correct records.
- Duplicate event submissions are not processed repeatedly.
- Invalid event payloads are rejected.

### Phase 6 – Buying Intent Scoring Engine

**Tasks**
- Implement scoring rules in a backend service.
- Recalculate or safely update the associated company's intent score when a valid new activity is recorded.
- Prevent duplicate activity processing from increasing the score more than once.
- Normalize the final score to a maximum of 100.
- Store or expose the score and classification.
- Display the score in company lists and details.
- Allow companies to be sorted by intent score.
- Show a score breakdown so users can understand the calculation.

**Initial scoring rules**

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visits | +10 |

**Classification**

| Score | Intent level |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

**Example**

A company that visits the homepage (+5), product page (+10), pricing page (+20), downloads a brochure (+15), and submits a contact form (+30) receives 80 points and is classified as High Intent.

**Acceptance criteria**
- Scoring runs on the backend.
- Each eligible activity contributes according to the defined rules.
- Duplicate events do not add points again.
- Scores never exceed 100.
- Classification matches the score ranges.
- Score breakdown matches the activity history.

### Phase 7 – Marketing Campaign Management

**Tasks**
- Implement campaign create, read, update, and delete/archive operations.
- Support campaign statuses: Draft, Active, and Completed.
- Define target audience filters using industry, location, intent score, and company size.
- Allow matching companies to be associated with campaigns through CampaignAccounts.
- Build campaign list, details, create/edit, and target-audience interfaces.
- Restrict campaign actions according to user roles.

**Example target audience**

Jewellery businesses in India, with an intent score greater than or equal to 60, and a medium or large company size.

**Acceptance criteria**
- Authorized marketing users can manage campaigns.
- Audience filters return companies matching all selected conditions.
- Campaign-to-company associations are stored correctly.
- Campaign status is validated.

### Phase 8 – Tasks and Notifications

**Tasks**
- Implement task creation, assignment, viewing, updating, and completion.
- Associate tasks with relevant users and, where applicable, companies or leads.
- Persist notifications in MongoDB.
- Integrate Socket.IO to send real-time notification events to authorized connected users.
- Add a notification list and read/unread state in the frontend.
- Scope notification access to the intended recipient.

**Acceptance criteria**
- Tasks can be assigned and updated by authorized users.
- Notifications are persisted.
- Connected users receive relevant live notifications.
- Users cannot read another user's private notifications.

### Phase 9 – Analytics Dashboard

**Tasks**
- Identify the dashboard metrics required by the project.
- Fetch metrics from backend APIs and MongoDB data; do not hardcode business figures.
- Use MongoDB aggregation where appropriate.
- Display relevant company, lead, campaign, and intent insights.
- Add loading, empty, and error states.
- Apply role-aware data access to dashboard APIs.

**Acceptance criteria**
- Dashboard metrics are calculated from stored records.
- Results update when underlying data changes.
- Aggregation results are checked against sample records.
- Users only see data they are authorized to access.

### Phase 10 – Frontend Integration and User Experience

**Tasks**
- Connect React pages to backend APIs.
- Centralize API communication in frontend service modules.
- Implement protected routes and role-aware navigation.
- Add form validation and clear feedback messages.
- Add loading indicators, empty states, confirmation for destructive actions, and error states.
- Make tables, forms, and dashboard views responsive.
- Check keyboard accessibility and basic usability.

**Acceptance criteria**
- Main user journeys work from UI through to the database.
- API failures do not leave the interface in a broken state.
- Navigation and actions respect user permissions.
- Layouts work on common desktop and mobile screen sizes.

### Phase 11 – Testing, Security Review, and Bug Fixes

**Backend tests**
- Registration and login with valid and invalid inputs.
- Authentication with missing, invalid, and expired tokens.
- Authorization for each role's allowed and disallowed actions.
- Company, contact, lead, campaign, and task CRUD.
- Activity event validation and duplicate prevention.
- Intent score calculation, normalization, and classification.
- Campaign audience filtering.
- Dashboard aggregation.
- Notification persistence and recipient access.

**Frontend tests**
- Form validation and submission.
- Loading, empty, success, and error states.
- Protected pages and role-based navigation.
- Search, filtering, sorting, and pagination.
- End-to-end user flows for core modules.

**Security checklist**
- Hash passwords; never log or expose them.
- Keep secrets in environment variables.
- Validate and sanitize incoming data.
- Enforce authorization on every protected backend operation.
- Restrict CORS to the intended frontend origin in production.
- Avoid exposing stack traces or sensitive internal details to clients.
- Review rate limiting and safe error handling for authentication endpoints.

**Acceptance criteria**
- Critical tests pass.
- No known role-based access bypass remains.
- Core workflows work with realistic sample data.
- Important failures are logged and returned safely.

### Phase 12 – Deployment and Documentation

**Tasks**
- Prepare production environment variables.
- Configure production database access and network restrictions.
- Build and deploy the React frontend and Express backend.
- Configure CORS, HTTPS, and production logging.
- Verify health checks and database connectivity after deployment.
- Document setup, scripts, environment variables, API routes, roles, and demo workflows.
- Add screenshots or a short demo walkthrough if available.

**Acceptance criteria**
- Deployed application loads successfully.
- Frontend communicates with the deployed backend.
- Production database operations work.
- No secrets are committed to the repository.
- Another developer can follow the README to run the project.

## 6. Optional AI Extensions

Attempt these only after the core platform is stable.

1. **AI Account Summary:** Summarize a company's profile and recorded engagement.
2. **AI Sales Assistant:** Suggest useful next steps based on company activity and intent.
3. **Natural-Language Search:** Convert a user's plain-language request into validated company filters.
4. **Advanced Intent Analysis:** Explore additional signals while keeping scoring explainable.
5. **AI Campaign Generator:** Suggest campaign ideas and draft content for a selected audience.

For every AI feature, validate inputs and outputs, handle model/API failures, protect business data, and distinguish AI-generated suggestions from verified business records.

## 7. Suggested API Groups

Exact route names and payloads should be finalized during implementation.

| API group | Main responsibility |
|---|---|
| /api/auth | Registration, login, current user |
| /api/users | User management |
| /api/companies | Company/account management |
| /api/contacts | Contact management |
| /api/leads | Lead management |
| /api/activities | Website activity tracking |
| /api/campaigns | Campaigns and target accounts |
| /api/tasks | Task management |
| /api/notifications | Notification retrieval and updates |
| /api/analytics | Dashboard metrics |

Use appropriate HTTP methods and status codes. Protect routes with authentication and role authorization where required.

## 8. Recommended Build Order

Follow dependencies rather than building every screen at once:

1. Project setup and database connection.
2. Database models.
3. Authentication and role-based access.
4. Company management.
5. Contacts and leads.
6. Website activity tracking.
7. Intent scoring.
8. Campaign management.
9. Tasks and notifications.
10. Analytics dashboard.
11. Frontend integration and responsive polish.
12. Testing, security review, and deployment.
13. Optional AI extensions.

## 9. Definition of Done

A module is complete only when:
- Its backend routes, controllers, services, and models are implemented where applicable.
- Inputs are validated and errors are handled.
- Authentication and role permissions are enforced.
- The frontend is connected to real API data.
- Positive and negative test cases pass.
- Its acceptance criteria are met.
- Documentation reflects the actual implementation status.

## 10. Progress Tracker

Update this table as work is completed and tested. Do not mark a phase complete based only on planned work.

| Phase | Status |
|---|---|
| 0. Setup and requirement review | Not started |
| 1. Database design and models | Not started |
| 2. Authentication and user management | Not started |
| 3. Company and account management | Not started |
| 4. Contact and lead management | Not started |
| 5. Website activity tracking | Not started |
| 6. Buying intent scoring | Not started |
| 7. Campaign management | Not started |
| 8. Tasks and notifications | Not started |
| 9. Analytics dashboard | Not started |
| 10. Frontend integration and UX | Not started |
| 11. Testing and security review | Not started |
| 12. Deployment and documentation | Not started |
| Optional. AI extensions | Not started |

---

**Implementation note:** This document is a roadmap, not evidence that the listed features already exist. Update statuses and technical decisions as the application is built and verified.
