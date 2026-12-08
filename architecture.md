# MarketPulse – System Architecture

> **Project:** MarketPulse – AI-Powered B2B Sales & Marketing Intelligence Platform  
> **Architecture:** Three-tier MERN architecture with a modular MVC backend and service layer  
> **Inspiration:** Demandbase  
> **Status:** Proposed architecture based on the project documentation. Implemented features and technologies should be marked complete only after they are built and tested.

---

## 1. Architecture Overview

MarketPulse separates the application into three main layers:

1. **Presentation layer:** React.js user interface.
2. **Application layer:** Node.js and Express.js REST APIs, authentication, authorization, and business logic.
3. **Data layer:** MongoDB collections accessed through Mongoose.

The frontend communicates with the backend through REST APIs using JSON. The frontend must never connect directly to MongoDB.

```mermaid
flowchart TB
    U[Users: Admin, Sales Manager, Sales Representative, Marketing Manager]
    subgraph Presentation["Presentation Layer - React.js"]
        UI[React Application]
        PAGES[Dashboard, Companies, Contacts, Leads, Campaigns, Tasks, Analytics]
        UI --> PAGES
    end

    subgraph Application["Application Layer - Node.js + Express.js"]
        API[REST API]
        AUTH[Authentication and RBAC Middleware]
        CTRL[Controllers]
        SVC[Business Services]
        API --> AUTH --> CTRL --> SVC
    end

    subgraph Data["Data Layer"]
        ODM[Mongoose ODM]
        DB[(MongoDB)]
        ODM --> DB
    end

    U --> UI
    UI <-->|HTTP / JSON| API
    SVC --> ODM

    subgraph Integrations["Supporting and Optional Integrations"]
        SOCKET[Socket.IO Notifications]
        TRACKER[Demonstration Website Tracker]
        AI[Optional AI / LLM Features]
    end

    SVC <--> SOCKET
    TRACKER --> API
    SVC -. optional .-> AI
```

## 2. Presentation Layer – React.js

The frontend provides role-aware pages and reusable interface components.

### Main pages

- Login and registration
- Dashboard and analytics
- Companies and company details
- Contacts
- Leads
- Campaigns and campaign details
- Tasks
- Notifications
- User management
- User profile

### Suggested frontend structure

```text
frontend/
└── src/
    ├── assets/
    ├── components/
    │   ├── Navbar.jsx
    │   ├── Sidebar.jsx
    │   ├── DataTable.jsx
    │   └── StatCard.jsx
    ├── pages/
    │   ├── Login.jsx
    │   ├── Register.jsx
    │   ├── Dashboard.jsx
    │   ├── Companies.jsx
    │   ├── CompanyDetails.jsx
    │   ├── Contacts.jsx
    │   ├── Leads.jsx
    │   ├── Campaigns.jsx
    │   ├── Tasks.jsx
    │   └── Notifications.jsx
    ├── services/
    │   └── api.js
    ├── context/
    │   └── AuthContext.jsx
    ├── hooks/
    ├── layouts/
    ├── routes/
    ├── utils/
    ├── App.jsx
    └── main.jsx
```

**Frontend responsibilities:** render data, validate forms for usability, manage UI state, call backend APIs, show loading and error states, and protect navigation based on the authenticated user's role. Backend authorization remains the security boundary.

## 3. Application Layer – Node.js and Express.js

Use a modular MVC architecture with a separate service layer. Routes define endpoints, controllers handle HTTP requests and responses, and services contain business rules.

### Suggested backend structure

```text
backend/
├── config/
│   └── db.js
├── models/
│   ├── User.js
│   ├── Company.js
│   ├── Contact.js
│   ├── Lead.js
│   ├── Activity.js
│   ├── Campaign.js
│   ├── CampaignAccount.js
│   ├── Task.js
│   └── Notification.js
├── routes/
│   ├── authRoutes.js
│   ├── userRoutes.js
│   ├── companyRoutes.js
│   ├── contactRoutes.js
│   ├── leadRoutes.js
│   ├── activityRoutes.js
│   ├── campaignRoutes.js
│   ├── taskRoutes.js
│   ├── notificationRoutes.js
│   └── analyticsRoutes.js
├── controllers/
│   ├── authController.js
│   ├── companyController.js
│   ├── contactController.js
│   ├── leadController.js
│   ├── activityController.js
│   ├── campaignController.js
│   └── analyticsController.js
├── services/
│   ├── authService.js
│   ├── companyService.js
│   ├── leadService.js
│   ├── activityService.js
│   ├── intentScoringService.js
│   ├── campaignService.js
│   ├── analyticsService.js
│   └── notificationService.js
├── middleware/
│   ├── authMiddleware.js
│   ├── roleMiddleware.js
│   └── errorMiddleware.js
├── utils/
├── app.js
├── server.js
└── .env
```

### Responsibilities by layer

| Component | Responsibility |
|---|---|
| Routes | Map HTTP methods and URLs to controllers |
| Controllers | Read request data, call services, return HTTP responses |
| Services | Implement business logic and coordinate data operations |
| Models | Define MongoDB document schemas and validation |
| Middleware | Authenticate users, authorize roles, validate requests, handle errors |
| Config | Configure database connections and application dependencies |
| Utils | Provide reusable helper functions |

### Example request flow: create a company

1. A user submits the Add Company form in React.
2. Axios sends a `POST /api/companies` request.
3. Authentication middleware validates the user's JWT.
4. Role middleware checks whether the user can create companies.
5. The controller validates and passes the request to the company service.
6. The service applies business rules and uses the Company model.
7. Mongoose writes the document to MongoDB.
8. The controller returns an appropriate HTTP status and JSON response.
9. React refreshes the company list or adds the returned company to the UI.

## 4. Data Layer – MongoDB

The project documentation defines these nine primary collections:

| Collection | Purpose |
|---|---|
| Users | Application users and their roles |
| Companies | Potential customer business accounts |
| Contacts | People associated with companies |
| Leads | Sales opportunities |
| Activities | Website visitor events and interactions |
| Campaigns | Marketing campaign definitions |
| CampaignAccounts | Association between campaigns and companies |
| Tasks | Follow-up work assigned to users |
| Notifications | In-app notification records |

### Main relationships

- One company can have many contacts.
- One company can have many leads.
- One company can have many activity records.
- One campaign can target many companies through CampaignAccounts.
- One company can participate in multiple campaigns.
- Leads and tasks can be assigned to users.
- A user can receive multiple notifications.

Use MongoDB ObjectId references with Mongoose `ref` fields for relationships where separate documents are appropriate. Add indexes for frequently queried fields, enforce schema validation, and use timestamps.

### Conceptual relationship diagram

```mermaid
erDiagram
    USER ||--o{ LEAD : assigned_to
    USER ||--o{ TASK : assigned_to
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ CAMPAIGN : creates
    COMPANY ||--o{ CONTACT : has
    COMPANY ||--o{ LEAD : generates
    COMPANY ||--o{ ACTIVITY : records
    COMPANY ||--o{ CAMPAIGN_ACCOUNT : targeted_in
    CAMPAIGN ||--o{ CAMPAIGN_ACCOUNT : includes
    LEAD ||--o{ TASK : follow_up
```

This is a conceptual relationship view; the final Mongoose schemas should define the exact fields and reference behavior.

## 5. Core Business Workflow

The main end-to-end workflow connects account management, visitor tracking, intent scoring, campaigns, and sales follow-up.

```mermaid
flowchart TD
    A[Admin adds target companies] --> B[Contacts linked to companies]
    B --> C[Sales team creates and manages leads]
    C --> D[Visitor interacts with demo website]
    D --> E[Activity API records event]
    E --> F[Intent scoring service calculates score]
    F --> G[Company intent score is updated]
    G --> H{Intent classification}
    H -->|High intent| I[Prioritize account and notify sales]
    H -->|Low or medium intent| J[Continue monitoring and nurturing]
    I --> K[Marketing creates targeted campaign]
    J --> K
    K --> L[Sales follow-up tasks]
    L --> M[Analytics dashboard reports outcomes]
```

## 6. Website Activity Tracking

A separate demonstration website represents a fictional business selling ERP software. It can record:

- Homepage visits
- Product page visits
- Pricing page visits
- Brochure downloads
- Contact form submissions
- Repeat visits

Each activity should include the event type, visited page, timestamp, session identifier, and a company or visitor identifier where available. For this educational implementation, visitors may be associated with companies through a demonstration form or simulated identity. Commercial-grade anonymous company identification is outside the stated project scope.

## 7. Buying Intent Scoring Engine

The intent scoring engine runs on the backend. It processes recorded activity events, applies the scoring rules, updates the related company, and classifies the result.

### Initial scoring rules

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

### Score classification

| Score | Classification |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

The final score must be capped/normalized at 100. Duplicate event processing must be prevented so the same event cannot accidentally increase a company's score more than once.

### Processing flow

```mermaid
flowchart TD
    A[Visitor activity occurs] --> B[Activity API receives event]
    B --> C[Validate event and deduplicate]
    C --> D[Save activity in MongoDB]
    D --> E[Intent scoring service]
    E --> F[Calculate and normalize score]
    F --> G[Update company intent score]
    G --> H[Classify Low, Medium, or High]
    H --> I[Expose score and breakdown to dashboard]
    H --> J[Generate notification when appropriate]
```

## 8. Campaign Management

Marketing managers define campaign criteria such as:

- Target industry
- Target location
- Minimum intent score
- Company size
- Campaign start and end dates
- Campaign status

The backend filters matching companies and associates selected accounts with a campaign through the CampaignAccounts collection. Campaign analytics can report targeted companies, contacts, enquiries, converted leads, and conversion rate. Email delivery and advertising integrations are not mandatory in the project specification.

## 9. Analytics Dashboard

Dashboard data must come from backend APIs and actual MongoDB records, not hardcoded frontend values.

### Key metrics

- Total companies
- Total contacts
- Total leads
- High-intent accounts
- Active campaigns
- Converted leads
- Conversion rate
- Revenue pipeline

### Required charts

- Leads by status
- Companies by industry
- Monthly lead generation
- Campaign performance
- High-intent companies
- Sales representative performance

Use MongoDB aggregation pipelines for analytical queries and enforce role-based data visibility.

## 10. Tasks and Notifications

Tasks support assignment, due dates, status updates, and associations with companies or leads. Notifications should be generated for events such as high-intent account identification, lead assignment, upcoming task deadlines, lead status changes, and campaign milestones.

Use Socket.IO for real-time delivery and MongoDB to persist notification history. Real-time delivery and persistent storage serve different purposes: Socket.IO sends updates to connected clients, while MongoDB allows users to retrieve notifications later.

## 11. API Layer

Representative REST endpoints include:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/users` | List users (authorized roles) |
| GET | `/api/companies` | List companies |
| POST | `/api/companies` | Create a company |
| GET | `/api/companies/:id` | Get company details |
| PUT | `/api/companies/:id` | Update a company |
| DELETE | `/api/companies/:id` | Delete or archive a company |
| GET / POST | `/api/contacts` | List or create contacts |
| GET / POST | `/api/leads` | List or create leads |
| PUT | `/api/leads/:id` | Update a lead |
| GET / POST | `/api/activities` | List or record activities |
| GET / POST | `/api/campaigns` | List or create campaigns |
| GET / POST | `/api/tasks` | List or create tasks |
| GET | `/api/notifications` | Retrieve notifications |
| GET | `/api/analytics/dashboard` | Retrieve dashboard analytics |

All protected endpoints must authenticate the user and enforce the relevant role and resource-level permissions.

## 12. Security and Reliability

- Hash passwords with bcrypt; never store plaintext passwords.
- Use JWT-based authentication.
- Enforce role-based authorization on backend routes and services.
- Validate and sanitize incoming request data.
- Keep secrets and database credentials in environment variables.
- Do not expose sensitive fields in API responses.
- Validate MongoDB ObjectIds and handle missing records.
- Use centralized error handling and appropriate HTTP status codes.
- Add indexes and server-side pagination for frequently queried data.
- Prevent duplicate activity-event processing.
- Apply access controls to analytics and assigned records.

## 13. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Styling | Tailwind CSS or Bootstrap |
| Routing | React Router |
| API communication | Axios or Fetch |
| Backend | Node.js, Express.js |
| API style | REST |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT and bcrypt |
| Charts | Recharts or Chart.js |
| Real-time notifications | Socket.IO |
| File uploads (where needed) | Multer |
| API testing | Postman |
| Version control | Git and GitHub |

Optional extensions after the core application is working include AI-powered account summaries, an AI sales assistant, natural-language company search, advanced intent scoring, and AI campaign content generation.

## 14. Recommended Development Sequence

1. Requirement analysis, database design, and ER diagram.
2. React application setup and shared layouts.
3. Express server, MongoDB connection, and Mongoose models.
4. Authentication, JWT, and role-based access control.
5. Company, contact, and lead management.
6. Demonstration website and activity tracking.
7. Backend intent scoring engine.
8. Campaign management.
9. Analytics dashboard.
10. Tasks, persistent notifications, and Socket.IO.
11. API testing, frontend testing, security checks, and deployment.

---

## 15. Architecture Summary

MarketPulse uses a three-tier MERN architecture. React provides the user interface, Express and Node.js expose REST APIs and coordinate modular business services, and MongoDB stores application data through Mongoose. The key business flow captures website activity, calculates company buying intent, prioritizes high-potential accounts, supports targeted campaigns, and helps sales teams manage follow-ups. Authentication, role-based authorization, analytics, and persistent notifications support the platform's operational requirements.

**Build. Analyze. Prioritize. Convert.**
