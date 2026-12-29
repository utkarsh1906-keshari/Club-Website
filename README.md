# Drone & Robotics Club (DRC) — ABES Engineering College

![React](https://img.shields.io/badge/React-19.2.8-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.2.2-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-7.18.3-CA4245?logo=reactrouter&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%26%20Auth-3ECF8E?logo=supabase&logoColor=white)
![Oxlint](https://img.shields.io/badge/Linter-Oxlint%201.79-black)

Official web portal and administrative management system for the **Drone & Robotics Club** at **ABES Engineering College, Ghaziabad** (*"Exploring the Sky, Advancing Robotics"*).

<details>
<summary><strong>📑 Table of Contents</strong></summary>

- [Overview](#-overview) · [Problem Statement](#-problem-statement) · [Project Objectives](#-project-objectives) · [Key Features](#-key-features)
- [Architecture Overview](#️-architecture-overview) · [Tech Stack](#️-tech-stack) · [Frontend Architecture](#-frontend-architecture) · [Backend & BaaS Architecture](#️-backend--baas-architecture)
- [API & Data Service Reference](#-api--data-service-reference) · [Security Architecture](#-security-architecture)
- [Getting Started & Setup](#-getting-started--setup) · [Creating the First Super Administrator](#-creating-the-first-super-administrator) · [Local Development](#-local-development) · [Browser Storage Keys](#browser-storage-key-reference-localstorage) · [Project Directory Structure](#-project-directory-structure)
- [Database Documentation](#️-database-documentation) · [RLS Policies](#row-level-security-rls-functions--policies) · [SQL Preflight Audit](#sql-preflight-audit--deduplication-supabase_security_fixsql) · [Cloud Infrastructure & Deployment Architecture](#️-cloud-infrastructure--deployment-architecture) · [Vercel & Render Deployment](#-vercel--render-deployment) · [Configuration Guide](#️-configuration-guide)
- [User Guide (Visitors & Student Applicants)](#-user-guide-visitors--student-applicants) · [Dashboard Documentation (`/admin`)](#-dashboard-documentation-admin) · [Session Timeout (`useIdleLogout`)](#session-timeout--multi-tab-logout-useidlelogout) · [Question Builder](#recruitment-portal--question-builder-srcadminapplicationsadminjsx) · [Screenshots & Visual Assets](#️-screenshots--visual-assets)
- [Error Handling & Resilience](#️-error-handling--resilience) · [Testing & Verification](#-testing--verification) · [Static Analysis Profile](#static-analysis-profile-oxlintrcjson) · [Performance Considerations](#-performance-considerations)
- [Use Cases](#-use-cases) · [Operational Workflows](#-operational-workflows) · [Troubleshooting](#-troubleshooting) · [Current Limitations](#️-current-limitations)
- [Developer Contribution Guide](#-developer-contribution-guide) · [Frequently Asked Questions (FAQ)](#-frequently-asked-questions-faq) · [Future Improvements & Roadmap](#️-future-improvements--roadmap)
- [Acknowledgements](#-acknowledgements) · [License, Repository & Contact Information](#-license-repository--contact-information)

</details>

---

## 🚀 Overview

The Drone & Robotics Club (DRC) portal serves as the unified digital hub for collegiate engineering innovation at ABES Engineering College (Estd. 2000). It connects students, faculty mentors, and domain leads around a single platform for exploring technical research verticals, showcasing hardware/software projects, registering for workshops and hackathons, submitting membership induction applications, and administering club operations securely.

### Key Capabilities
- **Public Showcase**: Technical domain portfolios (AI & Machine Learning, VLSI, Robotics & IoT, Drone Technology), project repositories, club announcements, and leadership profiles.
- **Event Registrations**: Solo and team event registrations validated against database constraints, generating confirmation reference codes (`ABES-EVT-XXXXXX`) and enforcing closed/past-event cutoffs.
- **Student Induction Portal**: Configurable recruitment cycles with IST-aware deadlines, dynamic questionnaires, duplicate-application protection, and status tracking.
- **Admin Control Center (`/admin`)**: Role-based administration protected by Supabase Authentication, PostgreSQL Row Level Security (RLS), and automatic inactivity session timeouts.

---

## ❓ Problem Statement

Managing an active technical engineering club with multiple specialized verticals (AI/ML, VLSI, Robotics & IoT, Drone Technology) introduces recurring operational bottlenecks when handled through disconnected tools:

1. **Fragmented Public Information**: Domain syllabi, hardware projects, team rosters, and urgent club notices often become outdated across static PDFs or scattered social posts.
2. **Unvalidated Event Sign-ups**: Ad-hoc registration forms frequently suffer from duplicate submissions, unstandardized roll-number/phone formatting, and registrations continuing after an event has closed or passed.
3. **Manual Recruitment Coordination**: Managing yearly or multi-round student inductions across spreadsheets creates duplicate entries per candidate, inconsistent deadline enforcement across time zones, and difficulty assigning reviews to specific domain leads.
4. **Insecure Client-Side Admin Access**: Relying on hardcoded passkeys or shared credentials in frontend code exposes administrative operations and lacks per-role boundaries between event coordinators, media leads, domain leads, and super administrators.

---

## 🎯 Project Objectives

- **Centralized Engineering Showcase**: Present verified club domains, projects, active announcements, and team directories from a single PostgreSQL source of truth.
- **Reliable Student Onboarding & Event Sign-ups**: Provide responsive, validated registration and recruitment workflows backed by database unique indexes, CHECK constraints, and India Standard Time (`Asia/Kolkata`) deadline cutoffs.
- **Zero-Server BaaS Operations**: Operate as a static Single-Page Application (SPA) hosted on Vercel or Render while delegating authentication, authorization, and persistence to Supabase Cloud.
- **Defense-in-Depth Role Governance**: Restrict every administrative write and private read path via Supabase Auth (`auth.uid()`) and SQL `SECURITY DEFINER` role checks (`super_admin`, `domain_lead`, `event_manager`, `social_media`).
- **Maintainable Developer Experience**: Enable offline-tolerant local development with seeded fallback data in Vite `DEV` mode while enforcing strict database connectivity in `PROD` builds.

---

## ✨ Key Features

### Public Website (`PublicLayout`)
- **Home (`/`)**: Institutional hero header showcasing ABES Engineering College alongside the Drone & Robotics Club emblem, live active announcement pill (`announcementsService.getAll(true)`), portal gateway cards, Faculty Advisor message (Ms. Unnati Mehta), and recruitment call-to-action banner.
- **About (`/about`)**: Club charter, engineering philosophy, core values, and hands-on focus highlights.
- **Technical Domains (`/domains`)**: Interactive domain switcher supporting URL query parameters (`?domain=ai-ml`, `vlsi`, `robotics-iot`, `drone-tech`), displaying lead names, focus areas, technology stacks, and linked domain projects.
- **Projects (`/projects`)**: Domain filter tabs and real-time search across project titles, descriptions, technology tags, and contributing team members, with GitHub and demo links.
- **Events & Workshops (`/events`)**: Category filtering (`all`, `bootcamp`, `competition`, `workshop`, `hackathon`) and interactive registration modal supporting Solo and Team entries with confirmation codes (`ABES-EVT-XXXXXX`).
- **Team Directory (`/team`)**: Categorized roster grouping **Club Leadership** (`leadership`), **Technical Domain Leads** (`technical`), **Creative & Management Team** (`management`), and dynamic custom categories.
- **Join Us (`/join`)**: Live recruitment status banner, IST (`Asia/Kolkata`) deadline countdown/closing-soon indicator, `@abes.ac.in` email guidance, duplicate-submission prevention, and dynamic custom form questions.
- **Contact (`/contact`)**: Official lab coordinates (Robotics Innovation Hub, Lab 304), direct email (`contact@droneandrobotics.club`), social links, and an interactive inquiry form.
- **Global Navigation & Theme**: Responsive sticky `Navbar` with keyword-routed quick search, mobile drawer, and persistent light/dark theme toggle (`localStorage.theme` and `data-theme` attribute).

### Admin Control Center (`/admin`)
- **System Overview (`/admin`)**: Real-time summary cards for Events, Projects, Club Members, and Join Applications (including unread `New` badge counts) plus a recent applicants table with inline status updates.
- **Role-Filtered Sidebar & Topbar**: Dynamically exposes management routes based on the authenticated administrator's `role` (`super_admin`, `domain_lead`, `event_manager`, `social_media`).
- **Event & Registration Management (`/admin/events`)**: Create, edit, archive (`is_past`), toggle registration open/closed, and inspect event-specific participant rosters.
- **Projects & Domains Management (`/admin/projects`, `/admin/domains`)**: Maintain domain metadata, focus areas, technology tags, featured flags, and compressed image assets via `ImageUpload`.
- **Team & Announcements (`/admin/team`, `/admin/announcements`)**: Sortable member roster across leadership/technical/management verticals and scheduled announcement banners with expiry timestamps.
- **Recruitment & Applications (`/admin/applications`, `/admin/settings`)**: Single-click open/close toggle for recruitment portals, new round creation, dynamic question toggles, applicant review statuses (`New`, `Under Review`, `Accepted`, `Rejected`), and cycle configuration.
- **Admin User Governance (`/admin/users`)**: Super-admin interface for managing `admin_users` roles, domain scopes, and active status.
- **Idle Session Protection**: Automatic 30-minute inactivity logout (`useIdleLogout`) with a 60-second countdown warning banner and multi-tab `SIGNED_OUT` synchronization.

---

## 🏗️ Architecture Overview

The application follows a **Backend-as-a-Service (BaaS) Single-Page Application (SPA)** architecture. All UI rendering, client-side routing, input validation, and session monitoring execute in the user's browser, while persistence, authentication, and authorization are enforced directly by Supabase Cloud.

```mermaid
flowchart LR
    User["Visitor / Student Browser"] --> CDN["Static CDN Host (Vercel / Render)"]
    Admin["Club Admin Browser"] --> CDN
    CDN --> SPA["React 19 + Vite SPA"]

    subgraph Client["Frontend Layers (src/)"]
        SPA --> Router["React Router v7 (PublicLayout / AdminLayout)"]
        Router --> AuthCtx["AuthContext + ProtectedRoute"]
        Router --> DataSvc["dataService.js Abstraction"]
        AuthCtx --> IdleHook["useIdleLogout (30m timeout)"]
    end

    DataSvc -->|"Public Read / Validated Insert (Anon Key)"| PostgREST["Supabase PostgREST API"]
    AuthCtx -->|"signInWithPassword / onAuthStateChange"| SupaAuth["Supabase Auth (JWT)"]
    DataSvc -->|"Authenticated CRUD (JWT)"| PostgREST
    PostgREST --> PG["PostgreSQL + Row Level Security (RLS)"]
    SupaAuth --> PG
    DataSvc -.->|"DEV fallback only"| LocalStorage["Browser localStorage Cache"]
```

---

## 🛠️ Tech Stack

| Layer | Technology | Version (`package.json`) | Purpose |
| :--- | :--- | :--- | :--- |
| **UI Library** | React / React DOM | `^19.2.8` | Component-based SPA rendering and state management |
| **Routing** | React Router DOM | `^7.18.3` | Nested public/admin routing, URL query filters, catch-all fallback |
| **Build Tool** | Vite & `@vitejs/plugin-react` | `^8.2.2` / `^6.1.0` | Fast HMR dev server and production asset bundling (`dist/`) |
| **Icons** | Lucide React | `^1.41.0` | Lightweight SVG icon system across public and admin UIs |
| **Styling** | Vanilla CSS + CSS Variables | — | Design tokens (`index.css`) with light/dark theme switching |
| **BaaS SDK** | `@supabase/supabase-js` | `^2.115.0` | PostgreSQL PostgREST queries, JWT auth, session persistence |
| **Database & Auth** | Supabase Cloud (PostgreSQL) | Managed | Relational tables, unique indexes, CHECK rules, RLS policies |
| **Linting** | Oxlint (`oxlint`) | `^1.79.0` | Fast static analysis with React hooks and component export rules |
| **Type Definitions** | `@types/react` / `@types/react-dom` | `^19.2.18` / `^19.2.4` | Editor IntelliSense and JSX type definitions |
| **Hosting** | Vercel & Render | — | Static CDN hosting with SPA rewrites and HTTP security headers |

---

## 🎨 Frontend Architecture

The React frontend boots in [`src/main.jsx`](src/main.jsx) inside `React.StrictMode` and mounts `<App />`:

- **HTML Shell & Metadata (`index.html`)**:
  - Configures `<title>Drone & Robotics Club - ABES | Student Innovation Hub</title>`, viewport scaling, favicon and Apple touch icon (`/club-emblem.png`), Open Graph (`og:title`, `og:description`, `og:image`, `og:type`), Twitter summary card tags, and preconnected Google Fonts (`Inter` weights 300–800 and `Plus Jakarta Sans` weights 400–800).
- **Provider & Routing Hierarchy (`src/App.jsx`)**:
  - `AuthProvider` wraps `BrowserRouter`, providing session state (`user`, `adminProfile`, `loading`, `isAuthenticated`, `role`, `signIn`, `signOut`) across the application.
  - `ErrorBoundary` wraps `<Routes>` to catch rendering exceptions without crashing the entire portal.
  - Two distinct layout shells separate visitor and administrative concerns:
    - **`PublicLayout` (`src/layouts/PublicLayout.jsx`)**: Renders the persistent `Navbar`, `<main><Outlet /></main>`, and `Footer` across `/`, `/about`, `/domains`, `/projects`, `/events`, `/team`, `/join`, and `/contact`.
    - **`AdminLayout` (`src/layouts/AdminLayout.jsx`)**: Guarded by `<ProtectedRoute>` on `/admin`, rendering the role-filtered sidebar, management topbar, inactivity warning banner, and child admin routes. Any unknown path (`*`) redirects to `/`.
- **Navigation, Search Routing & Footer (`src/components/Navbar.jsx`, `Footer.jsx`)**:
  - `Navbar` manages sticky links (`About`, `Domains`, `Projects`, `Events`, `Team`, `Join Us`), automatically closes drawers/search overlays on route transitions or `Escape`, and persists theme selection (`light` / `dark`) in `localStorage.theme` + `document.documentElement[data-theme]`.
  - Quick search routes keyword queries directly to relevant sections: `event`/`bootcamp`/`workshop` -> `/events`, `project`/`drone`/`rover` -> `/projects`, `team`/`lead`/`member` -> `/team`, `domain`/`ai`/`vlsi` -> `/domains`, `join`/`apply`/`recruit` -> `/join` (defaulting to `/projects`).
  - `Footer` renders dual ABES + Club emblems, domain deep-links, direct mailto (`contact@droneandrobotics.club`), social links, and an entry link to `/admin`.
- **Design System & Theming (`src/index.css`)**:
  - Built using vanilla CSS custom properties (`--color-bg-base`, `--color-bg-surface`, `--color-primary`, `--shadow-*`, `--radius-*`) with `[data-theme="dark"]` overrides toggled from `Navbar.jsx` and persisted in `localStorage`.
  - Uses `Inter` and `Plus Jakarta Sans` loaded via Google Fonts in `index.html`.
  - **Core Color & Layout Tokens**:
    - Light theme defaults (`:root`): `--color-bg-base: #f8fafc`, `--color-bg-surface: #ffffff`, `--color-bg-elevated: #f1f5f9`, `--color-primary: #0284c7`, `--color-accent-indigo: #6366f1`, `--color-accent-emerald: #059669`, `--color-accent-amber: #d97706`.
    - Dark theme overrides (`[data-theme="dark"]`): `--color-bg-base: #0a0d14`, `--color-bg-surface: #101522`, `--color-bg-elevated: #161e31`, `--color-primary: #38bdf8`, `--color-text-primary: #f8fafc`.
    - Spacing & radii scales: `--spacing-xs` (`0.25rem`) through `--spacing-4xl` (`7rem`), `--radius-sm` (`6px`) through `--radius-full` (`9999px`), and easing curves (`--transition-fast: 160ms`, `--transition-normal: 250ms`, `--transition-smooth: 400ms` with `cubic-bezier(0.16, 1, 0.3, 1)`).
  - **Mobile-First & Accessibility CSS (`src/index.css`)**:
    - Enforces `overflow-x: hidden; max-width: 100vw;` across `html, body` to prevent horizontal scroll jitter.
    - At `@media (max-width: 640px)`, forces `input, select, textarea { font-size: 16px !important; }` to stop iOS Safari auto-zoom on focus and guarantees a `44px` minimum button height (`.btn`).
    - Provides `.table-responsive` touch-scrolling wrappers and applies `env(safe-area-inset-left)` / `env(safe-area-inset-right)` via `@supports (padding: max(0px))`.
- **Reusable Client-Side Image Handling (`src/components/ImageUpload.jsx`)**:
  - Supports three input modes: drag-and-drop / native file picker (`accept="image/*"`), direct web URL entry (with `Enter`-key submission), and an optional club preset photo picker.
  - Compresses uploaded images in-browser via HTML5 `<canvas>` (`maxDim` 600px for `circle` avatars, 1000px for `rectangle` banners; WebP quality `0.82` with JPEG fallback) and converts Google Drive/Dropbox share URLs via `normalizeImageUrl`.
  - Renders verified thumbnails with `onError` fallback protection and one-click replacement or removal controls.

---

## ⚙️ Backend & BaaS Architecture

Instead of maintaining a custom Node/Express or Python server, the project relies on **Supabase** as a managed **Backend-as-a-Service (BaaS)** platform:

- **Singleton Client (`src/lib/supabaseClient.js` & `src/lib/supabase.js`)**:
  - Instantiates a single `createClient(supabaseUrl, supabaseAnonKey, ...)` instance when `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are configured and do not contain the placeholder `your-project-id`.
  - Auth settings preserve default browser persistence (`persistSession: true`, `autoRefreshToken: true`, `detectSessionInUrl: true`).
  - If credentials are missing, `supabase` evaluates to `null` (with a console warning in `DEV` mode only).
- **Environment-Aware Data Layer (`src/lib/dataService.js`)**:
  - **Production (`import.meta.env.PROD`)**: Operates strictly against PostgreSQL through Supabase. Filters out any legacy demo IDs (`proj-*`, `event-*`, `mem-*`, `ann-*`, `isDemo`) and throws explicit errors if Supabase is unavailable or rejects a request.
  - **Production Mutation Guards**: Admin modules (`EventsAdmin.jsx`, `ProjectsAdmin.jsx`, `TeamAdmin.jsx`, `AnnouncementsAdmin.jsx`) and service `update`/`delete` methods explicitly block editing or deleting local demo records (`proj-*`, `event-*`, `mem-*`, `ann-*`, `isDemo`) in `PROD`, while never sending client-supplied `id` or `created_at` fields on UUID inserts.
  - **Local Development (`import.meta.env.DEV`)**: Gracefully falls back to seeded club datasets (`SEED_DOMAINS`, `SEED_PROJECTS`, `SEED_EVENTS`, `SEED_MEMBERS`, `SEED_RECRUITMENT_CYCLE`, `SEED_APPLICATIONS`, `SEED_ANNOUNCEMENTS`) cached under `drc_*` keys in `localStorage` when Supabase is unconfigured or unreachable.

---

## 📡 API & Data Service Reference

All database interactions are encapsulated in [`src/lib/dataService.js`](src/lib/dataService.js), which communicates with Supabase's PostgREST endpoints using the `supabase` client:

| Service Module | Primary Table | Exported Methods | Access Scope |
| :--- | :--- | :--- | :--- |
| `domainsService` | `domains` | `getAll()`, `getById(id)`, `update(id, domainData)` | Public read; `super_admin` / `domain_lead` write |
| `projectsService` | `projects` | `getAll()`, `getByDomain(domainId)`, `create(project)`, `update(id, projectData)`, `delete(id)` | Public read; `super_admin` / `domain_lead` write |
| `eventsService` | `events` | `getAll()`, `resetToDefault()`, `create(event)`, `update(id, eventData)`, `delete(id)` | Public read; `super_admin` / `event_manager` write |
| `eventRegistrationsService` | `event_registrations` | `getAll(eventId)`, `create(registration)` | Public `INSERT` (open events only); `super_admin` / `event_manager` read |
| `membersService` | `members` | `getAll()`, `create(member)`, `update(id, memberData)`, `delete(id)` | Public read; `super_admin` / `social_media` write |
| `teamCategoriesService` | `localStorage` + `members` | `getAll()`, `create(name)`, `delete(id)` | Client-side category mapping (`leadership`, `technical`, `management`, custom) |
| `recruitmentService` | `recruitment_cycles` | `getLatestCycle()`, `getCycleConfig()`, `createCycle()`, `updateCycle()`, `updateCycleConfig()`, `getQuestions()`, `saveQuestions()`, `addQuestion()`, `removeQuestion()`, `toggleQuestion()`, `recreateCycle()` | Public read; `super_admin` write on `recruitment_cycles` |
| `applicationsService` | `applications` | `getAll(cycleId)`, `checkEmailExists(email, cycleId)`, `create(app)`, `updateStatus(id, status, notes)`, `delete(id)`, `markAllAsReviewed()` | Public `INSERT` (active cycle only); `super_admin` / `domain_lead` read/update |
| `announcementsService` | `announcements` | `getAll(onlyActive)`, `create(announcement)`, `update(id, data)`, `delete(id)` | Public read (`is_active = true`); `super_admin` / `social_media` write |
| `statsService` | Aggregated | `getDashboardStats()` | Concurrent counts (`eventsCount`, `projectsCount`, `membersCount`, `applicationsCount`, `newApplicationsCount`) |

### Sanitization & Normalization Helpers
- `normalizeImageUrl(url)`: Automatically rewrites Google Drive share/open URLs to `https://lh3.googleusercontent.com/d/<ID>`, Dropbox `dl=0` links to `raw=1`, and prepends `https://` to bare domains.
- `cleanNull(val)` / `cleanArray(val)`: Strips blank whitespace to `null` or clean string arrays before database writes.
- `sanitizeEvent(evt)`: Normalizes legacy event keys into canonical `events` columns.

### API Request & Response Examples

**1. Fetching Active Announcements (Public Read)**
```javascript
const { data, error } = await supabase
  .from('announcements')
  .select('*')
  .eq('is_active', true)
  .order('created_at', { ascending: false });
```
Example response payload:
```json
[
  {
    "id": "b7c4e8a2-...",
    "title": "Recruitment Cycle 2026–2027 is Now Live!",
    "content": "Applications are officially open for 1st & 2nd year students.",
    "badge": "Recruitment",
    "link_url": "/join",
    "is_active": true,
    "expires_at": "2026-09-30T23:59:59+00:00"
  }
]
```

**2. Submitting an Event Registration (Anonymous Insert Without `.select()`)**
Because anonymous visitors do not hold `SELECT` permissions on `event_registrations`, `eventRegistrationsService.create` performs an insert without chaining `.select()`:
```javascript
const { error } = await supabase
  .from('event_registrations')
  .insert([{
    event_id: '<event-uuid>',
    full_name: 'Aarav Patel',
    email: 'aarav.p@abes.ac.in',
    phone: '+91 9876543210',
    roll_no: '2300320100012',
    branch: 'Computer Science & Engineering',
    year: '2nd Year',
    participation_type: 'Team',
    team_name: 'AeroQuad',
    team_size: 3,
    team_members: 'Aarav, Devika, Rohan'
  }]);
```
Possible PostgreSQL error responses handled by the UI:
- `23505` (unique constraint violation): *"You are already registered for this event."*
- `42501` (RLS policy violation when event is past or `registration_open = false`): *"Registration for this event is currently closed."*

**3. Admin Role Verification (`AuthContext.jsx`)**
```javascript
const { data, error } = await supabase
  .from('admin_users')
  .select('id, auth_user_id, name, email, role, domain_scope, is_active')
  .eq('auth_user_id', authUserId)
  .eq('is_active', true)
  .maybeSingle();
```

### Input Validation & Database Constraints
- **Event Registrations (`Events.jsx` & `eventRegistrationsService`)**:
  - `full_name`: 2–100 trimmed characters.
  - `email`: Normalized to lowercase; validated via `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`; unique per `(event_id, lower(email))`.
  - `phone`: Validated via `/^[+]?[\d\s-]{7,20}$/`.
  - `roll_no`: 3–30 characters client-side (`2–50` PostgreSQL CHECK constraint).
  - `team_size`: Integer `1–20` when `participation_type === 'Team'` (forced to `1` for `Solo`).
- **Recruitment Applications (`JoinUs.jsx` & `applicationsService`)**:
  - `name`: 2–100 trimmed characters.
  - `email`: Valid email format; unique per `(lower(email), cycle_id)`; UI gently recommends `@abes.ac.in`.
  - `student_id`: 3–30 characters client-side (`2–50` PostgreSQL CHECK constraint).
  - `reason`: 10–2000 characters client-side (`5–5000` PostgreSQL CHECK constraint).
  - Deadline cutoffs are evaluated against `23:59:59.999+05:30` (**Asia/Kolkata IST**).

---

## 🔐 Security Architecture

- **Supabase Authentication**: Admins authenticate securely via email and password using `supabase.auth.signInWithPassword`.
- **Database Row Level Security (RLS)**: Enforces role-based data access at the database layer using `auth.uid()` and verified `admin_users` records.
- **Role Permissions**:
  - `super_admin`: Full management across all modules, settings, and admin users.
  - `domain_lead`: Manage technical domains, projects, and review student applications.
  - `event_manager`: Manage events, workshops, and view/export registrations.
  - `social_media`: Manage club leadership roster, member categories, and announcements.
- **HTTP Security Headers**: Enforced via `vercel.json` (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`).

### Security Considerations & Hardening Practices
- **Disable Public Auth Sign-Ups**: Supabase Email Auth sign-ups must be turned off in the Supabase Dashboard (`Authentication -> Providers -> Email`) so visitors cannot create arbitrary `authenticated` accounts.
- **No Secret Keys in Client Bundles**: Only `VITE_SUPABASE_ANON_KEY` is shipped to the browser; `service_role` keys must never be placed in `.env` or frontend code.
- **Public Write Isolation**: Anonymous users have `INSERT`-only rights on `event_registrations` and `applications` (with no `SELECT`, `UPDATE`, or `DELETE`), preventing leakage of applicant emails, phone numbers, or roll numbers.
- **Active Admin Verification**: Every session restoration (`getSession`), auth state change (`onAuthStateChange`), and sign-in checks `public.admin_users` for `is_active = true`, automatically signing out deactivated or unprivileged users.
- **HTTP Security Headers**: Applied consistently across both [`vercel.json`](vercel.json) and [`render.yaml`](render.yaml).
- **Session Lifecycle (`src/context/AuthContext.jsx`)**:
  - Clears any legacy `drc_admin_session` keys from `localStorage` and `sessionStorage` on initialization and `signOut()`.
  - Subscribes to `supabase.auth.onAuthStateChange` for `SIGNED_OUT`, `SIGNED_IN`, and `TOKEN_REFRESHED` events, keeping `isAuthenticated` (`!!user && !!adminProfile`) synchronized across open tabs.
- **Route Guard States (`src/components/ProtectedRoute.jsx`)**:
  - While `loading` is true, renders a centered `"Verifying security session..."` state so unverified content never flashes.
  - When `!user || !adminProfile`, renders `<AdminLogin />` directly in place of the protected admin shell.
  - Enforces `allowedRoles` per nested `/admin/*` route while granting `super_admin` unrestricted access, displaying an **Access Restricted** card with a dashboard return link for unauthorized roles.

---

## 📋 Getting Started & Setup

### 0. Prerequisites
- **Node.js & npm**: Node.js LTS (recommended v18+ / v20+ for Vite 8 and React 19 tooling) and `npm`.
- **Git**: For repository cloning and branch management.
- **Supabase Project**: A Supabase account with PostgreSQL and Email Auth enabled (only required for live backend persistence; local dev can boot with built-in seed data).
- **Modern Browser**: Chrome, Edge, Firefox, or Safari with ES modules and `localStorage` enabled.

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/utkarsh1906-keshari/Club-Website.git
cd Club-Website
npm install
```
> **Note:** A `package-lock.json` file is committed at the project root. Use `npm ci` in CI/CD or clean environments to install exact locked versions of `@supabase/supabase-js`, `react`, `react-router-dom`, `lucide-react`, `vite`, and `oxlint`.

### 2. Environment Configuration
Copy `.env.example` to create your local `.env`:
```bash
# macOS / Linux / Git Bash
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```
Fill in your Supabase connection parameters:
```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
VITE_APP_TITLE="Drone & Robotics Club"
VITE_APP_DESCRIPTION="Official website for Drone & Robotics Club - ABES Engineering College"
VITE_APP_URL=http://localhost:5173
VITE_CONTACT_EMAIL=contact@droneandrobotics.club
```

| Variable | Required | Used In | Description |
| :--- | :--- | :--- | :--- |
| `VITE_SUPABASE_URL` | Yes (Prod) | `src/lib/supabaseClient.js`, `SettingsAdmin.jsx` | Base HTTPS URL of your Supabase project (`Project Settings -> API`). Placeholder `your-project-id` disables live DB client initialization. |
| `VITE_SUPABASE_ANON_KEY` | Yes (Prod) | `src/lib/supabaseClient.js` | Public anonymous client key safe for browser bundling when PostgreSQL RLS is properly configured. |
| `VITE_APP_TITLE` | Optional | `.env.example`, `render.yaml` | Application display title metadata for hosting environments. |
| `VITE_APP_DESCRIPTION` | Optional | `.env.example`, `render.yaml` | Short portal description used by deployment environments. |
| `VITE_APP_URL` | Optional | `.env.example` | Canonical application URL (`http://localhost:5173` locally). |
| `VITE_CONTACT_EMAIL` | Optional | `.env.example` | Official club contact email (`contact@droneandrobotics.club`). |

*(Never commit `.env` or paste database `service_role` keys into client-side code. All `VITE_*` variables are bundled statically into browser output by Vite at build time, and legacy `VITE_*_PASSKEY` variables must be deleted per `SETUP_ORDER.md`.)*

### 3. Database Migration & Security Setup
To configure the PostgreSQL schema and security policies:
👉 **Follow the step-by-step instructions in [SETUP_ORDER.md](./SETUP_ORDER.md).**

---

## 👤 Creating the First Super Administrator

1. Open your **Supabase Dashboard** -> **Authentication** -> **Users**.
2. Click **Add user** -> **Create user** and enter your administrative email and password.
3. Copy the generated **User UID (UUID)**.
4. In the **SQL Editor**, run:
```sql
INSERT INTO public.admin_users (auth_user_id, name, email, role, is_active)
VALUES (
    'YOUR_COPIED_USER_UID_HERE'::uuid,
    'Super Administrator',
    'your-admin-email@abes.ac.in',
    'super_admin',
    true
)
ON CONFLICT (email) DO UPDATE SET
    auth_user_id = EXCLUDED.auth_user_id,
    role = 'super_admin',
    is_active = true;
```

---

## 💻 Local Development

Run the Vite local development server with Hot Module Replacement (HMR):
```bash
npm run dev
```
Open your browser at `http://localhost:5173`. Access the Admin Portal at `http://localhost:5173/admin`.

### Available npm Scripts
| Script | Command | Description |
| :--- | :--- | :--- |
| `dev` | `npm run dev` | Starts Vite development server (default port `5173`) |
| `build` | `npm run build` | Bundles optimized static production assets into `dist/` |
| `lint` | `npm run lint` | Runs `oxlint` across `src/` with rules from `.oxlintrc.json` |
| `preview` | `npm run preview` | Serves the production `dist/` bundle locally to verify `PROD` behavior |

### Development vs. Production Mode Behavior
- **Without Supabase Credentials (`DEV` mode)**: When `VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY` are absent, `src/lib/dataService.js` initializes `localStorage` with real ABES Club seed datasets (`drc_domains`, `drc_projects`, `drc_events`, `drc_members`, `drc_announcements`, `drc_applications`, `drc_recruitment_cycle`) so UI development remains functional offline.
- **With Live Supabase (`DEV` or `PROD`)**: All reads and writes target PostgreSQL directly. Under `npm run build` / `npm run preview` (`import.meta.env.PROD`), local demo seed fallbacks are disabled and demo IDs (`proj-*`, `event-*`, `mem-*`, `ann-*`) are filtered out.

### Browser Storage Key Reference (`localStorage`)
| Key | Component / Service | Purpose |
| :--- | :--- | :--- |
| `theme` | `Navbar.jsx` | Persists active UI theme (`light` or `dark`) |
| `drc_domains`, `drc_projects`, `drc_events`, `drc_members`, `drc_announcements`, `drc_applications`, `drc_event_registrations`, `drc_recruitment_cycle` | `dataService.js`, `SettingsAdmin.jsx` | Local `DEV` fallback datasets and response caches |
| `drc_recruitment_form_questions` | `recruitmentService` | Stores customized question definitions and active toggles |
| `drc_team_categories` | `teamCategoriesService` | Stores custom team categories beyond the 3 defaults |
| `drc_applied_<cycle_id>` | `JoinUs.jsx` | Caches submitted applicant email to prevent repeat browser submissions |
| `drc_admin_session` | `AuthContext.jsx`, `useIdleLogout.js` | Legacy token key automatically purged on mount and sign-out |

---

## 📁 Project Directory Structure

```text
Club-Website/
├── .env.example                 # Template for VITE_* environment variables
├── .oxlintrc.json               # Oxlint configuration (React hooks & export rules)
├── index.html                   # SPA entry HTML with Open Graph & Google Fonts
├── package.json                 # Dependencies and npm scripts (dev, build, lint, preview)
├── render.yaml                  # Render Static Site blueprint, rewrites, security headers
├── vercel.json                  # Vercel SPA rewrites and security response headers
├── vite.config.js               # Vite + @vitejs/plugin-react configuration
├── SETUP_ORDER.md               # Step-by-step Supabase migration & hardening checklist
├── supabase_schema.sql          # Initial PostgreSQL schema, RLS baseline, and seed data
├── supabase_security_fix.sql    # Production RBAC RLS policies, indexes, and constraints
├── public/                      # Static emblems, advisor photos, and public/abes/*.webp
└── src/
    ├── main.jsx                 # React root mount inside StrictMode
    ├── App.jsx                  # Router setup, AuthProvider, ErrorBoundary, route guards
    ├── App.css                  # App shell layout flex rules
    ├── index.css                # Global design tokens and [data-theme="dark"] overrides
    ├── admin/                   # Admin Control Center pages & login UI
    │   ├── AdminLogin.jsx/.css  # Admin authentication view & idle timeout notice
    │   ├── Dashboard.jsx/.css   # Live metrics cards & recent applications table
    │   ├── EventsAdmin.jsx      # Event CRUD & registration roster viewer
    │   ├── ProjectsAdmin.jsx    # Domain project showcase management
    │   ├── TeamAdmin.jsx        # Club roster & custom team category management
    │   ├── DomainsAdmin.jsx     # Technical verticals syllabus & tech stack editor
    │   ├── ApplicationsAdmin.jsx# Recruitment portal toggle, custom questions & review
    │   ├── AnnouncementsAdmin.jsx# Active/scheduled club notice management
    │   ├── UsersAdmin.jsx       # Super-admin account role & scope manager
    │   └── SettingsAdmin.jsx    # Supabase diagnostics & recruitment cycle editor
    ├── components/              # Shared UI & route protection components
    │   ├── ErrorBoundary.jsx    # Runtime error recovery screen
    │   ├── Footer.jsx/.css      # Institutional footer with domain links & portal entry
    │   ├── ImageUpload.jsx      # Canvas-compressed image uploader & URL preset picker
    │   ├── Navbar.jsx/.css      # Responsive header, quick search, dark/light toggle
    │   └── ProtectedRoute.jsx   # Auth & allowedRoles guard rendering AdminLogin
    ├── context/
    │   └── AuthContext.jsx      # Supabase Auth session & admin_users profile state
    ├── hooks/
    │   └── useIdleLogout.js     # 30m inactivity timer, 60s warning, visibility wakeup
    ├── layouts/
    │   ├── PublicLayout.jsx     # Public shell (Navbar + Outlet + Footer)
    │   └── AdminLayout.jsx/.css # Admin sidebar, topbar, sign-out & idle banner
    ├── lib/
    │   ├── supabaseClient.js    # Singleton Supabase client configuration
    │   ├── supabase.js          # Standardized client re-export
    │   └── dataService.js       # Service wrappers, validation, sanitization & dev seeds
    └── pages/                   # Public-facing routes (Home, About, Domains, Projects,
                                 # Events, Team, JoinUs, Contact + paired .css files)
```

---

## 🗄️ Database Documentation

The PostgreSQL schema ([`supabase_schema.sql`](supabase_schema.sql)) and hardening migration ([`supabase_security_fix.sql`](supabase_security_fix.sql)) define **9 core tables** in the `public` schema:

| Table | Primary Key | Key Columns & Constraints | Relationships |
| :--- | :--- | :--- | :--- |
| `domains` | `id` (`TEXT`) | `name`, `lead_name`, `badge`, `description`, `focus_areas` (`JSONB`), `technologies` (`JSONB`), `image_url` | Referenced by `projects`, `members`, `admin_users` |
| `projects` | `id` (`UUID`) | `domain_id`, `title`, `description`, `technologies` (`TEXT[]`), `team_members` (`TEXT[]`), `github_url`, `demo_url`, `featured` | `domain_id` -> `domains(id) ON DELETE CASCADE` |
| `events` | `id` (`UUID`) | `title`, `category`, `event_date`, `time`, `venue`, `highlights` (`TEXT[]`), `is_past`, `registration_open`, `registration_url` | Referenced by `event_registrations` |
| `event_registrations` | `id` (`UUID`) | `event_id`, `full_name` (2–100), `email`, `phone` (7–25), `roll_no` (2–50), `branch`, `year`, `participation_type`, `team_size` (1–20); unique index `idx_unique_event_registration` on `(event_id, lower(email))` | `event_id` -> `events(id) ON DELETE CASCADE` |
| `members` | `id` (`UUID`) | `name`, `role`, `designation`, `category` (`leadership` \| `technical` \| `management`), `department`, `domain_id`, `sort_order` | `domain_id` -> `domains(id) ON DELETE SET NULL` |
| `recruitment_cycles` | `id` (`TEXT`) | `title`, `subtitle`, `target_years`, `deadline` (`DATE`), `is_active`, `closed_message`, `allowed_domains` (`JSONB`), `allowed_roles` (`JSONB`), `instructions` | Seeded with `cycle-2026-2027` |
| `applications` | `id` (`UUID`) | `cycle_id`, `name` (2–100), `email`, `student_id` (2–50), `branch`, `year`, `domain`, `role`, `reason` (5–5000), `status` (`New` \| `Under Review` \| `Accepted` \| `Rejected`), `admin_notes`; unique index `unique_application_email_per_cycle` on `(lower(email), cycle_id)` | Scoped per `cycle_id` |
| `announcements` | `id` (`UUID`) | `title`, `content`, `badge`, `link_url`, `is_active`, `expires_at` | Filtered by `is_active = true` publicly |
| `admin_users` | `id` (`UUID`) | `auth_user_id` (`UUID`), `name`, `email` (`UNIQUE`), `role` (`super_admin` \| `domain_lead` \| `social_media` \| `event_manager`), `domain_scope`, `is_active` | `domain_scope` -> `domains(id) ON DELETE SET NULL` |

### Row Level Security (RLS) Functions & Policies
[`supabase_security_fix.sql`](supabase_security_fix.sql) replaces permissive legacy policies with role-scoped policies powered by two `SECURITY DEFINER` SQL helpers (`SET search_path = public`):
- `public.get_current_admin_role()`: Returns the active `role` for `auth.uid()` from `public.admin_users`.
- `public.is_admin()`: Returns `true` if `auth.uid()` maps to an active row in `public.admin_users`.

| Table | Anonymous / Public Policy | Authenticated Admin Policy |
| :--- | :--- | :--- |
| `domains`, `projects` | `SELECT` all (`rls_domains_select`, `rls_projects_select`) | `ALL` for `super_admin`, `domain_lead` |
| `events` | `SELECT` all (`rls_events_select`) | `ALL` for `super_admin`, `event_manager` |
| `event_registrations` | `INSERT` only if linked event has `registration_open = true AND is_past = false`; **no public `SELECT`** | `ALL` for `super_admin`, `event_manager` |
| `members` | `SELECT` all (`rls_members_select`) | `ALL` for `super_admin`, `social_media` |
| `recruitment_cycles` | `SELECT` all (`rls_cycles_select`) | `ALL` for `super_admin` only |
| `applications` | `INSERT` only if cycle has `is_active = true AND (deadline IS NULL OR deadline >= CURRENT_DATE)`; **no public `SELECT`** | `ALL` for `super_admin`, `domain_lead` |
| `announcements` | `SELECT` where `is_active = true` (`rls_announcements_select`) | `ALL` for `super_admin`, `social_media` |
| `admin_users` | None | `SELECT` self (`auth_user_id = auth.uid()`); `ALL` for `super_admin` |

### Seeded Club Domains & Events Reference
[`supabase_schema.sql`](supabase_schema.sql) and [`src/lib/dataService.js`](src/lib/dataService.js) pre-define the 4 core engineering domains and 5 reference events for development seeding:

- **Domains**: `ai-ml` (**AI & Machine Learning** — Edge AI & Perception), `vlsi` (**Very Large Scale Integration** — Hardware & Silicon Design), `robotics-iot` (**Robotics & IoT** — Ground Systems & Telemetry), and `drone-tech` (**Drone Technology** — Aerodynamics & Flight Dynamics).
- **Seed Events (`DEV` fallback / `resetToDefault()`)**: `Drone & Robotics Bootcamp`, `Circuit Bid`, `FPV Drone Assembly Workshop`, `Proteus & Simulink Masterclass`, and `RobotoHack - 48h National Hackathon`.

### SQL Preflight Audit & Deduplication (`supabase_security_fix.sql`)
Before enforcing unique indexes and constraints on an existing database, [`supabase_security_fix.sql`](supabase_security_fix.sql) provides idempotent audit blocks:
- **PART 0 (Preflight Audit Queries `0.1`–`0.5`)**: Inspects active `recruitment_cycles`, detects duplicate `(event_id, lower(email))` or `(lower(email), cycle_id)` rows, lists active `pg_policies`, and flags rows that would fail length/size checks.
- **PART 1 (Optional Deduplication)**: Retains the earliest `created_at` row per `(event_id, lower(email))` using `DISTINCT ON` before creating `idx_unique_event_registration`.
- **PART 3 (`NOT VALID` Constraints)**: Adds client-aligned `CHECK` constraints (`chk_app_*`, `chk_reg_*`) with `NOT VALID` so new writes are validated immediately without blocking legacy historical rows.

---

## ☁️ Cloud Infrastructure & Deployment Architecture

The system runs on a decoupled **edge-cached static frontend + managed cloud backend** model with zero custom server maintenance:

1. **Static Edge Delivery (Vercel / Render)**:
   - `vite build` outputs static HTML/CSS/JS bundles to `./dist`.
   - Both [`vercel.json`](vercel.json) and [`render.yaml`](render.yaml) rewrite all client routes (`/(.*)` and `/*`) to `/index.html` so deep links such as `/domains?domain=ai-ml`, `/events`, `/join`, and `/admin/applications` resolve cleanly on browser reload.
   - Edge security headers (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`) are injected on all responses.
2. **Managed Data & Identity Plane (Supabase Cloud)**:
   - Browser clients connect directly over HTTPS to Supabase Auth (GoTrue JWT tokens) and PostgREST over the `public` PostgreSQL schema.
   - Public traffic uses the scoped `anon` key constrained strictly by RLS policies; authenticated administrators attach their session JWT automatically via `@supabase/supabase-js`.

---

## 🚢 Vercel & Render Deployment

### Vercel
1. Push your repository branch to GitHub (`git push origin main`).
2. In your [Vercel Dashboard](https://vercel.com/dashboard), import the repository.
3. Configure the **Environment Variables** in Vercel:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_APP_TITLE`
   - `VITE_APP_DESCRIPTION`
   - `VITE_APP_URL`
   - `VITE_CONTACT_EMAIL`
4. Deploy. Vercel automatically applies the rewrites and security response headers defined in [`vercel.json`](./vercel.json).

### Render
1. Push your repository branch to GitHub (`git push origin main`).
2. In your [Render Dashboard](https://dashboard.render.com/), choose either:
   - **Option A (Blueprint / Automatic)**: Click **New +** -> **Blueprint**, and select this repository. Render will automatically read [`render.yaml`](./render.yaml), configuring the build command (`npm run build`), publish directory (`dist`), SPA rewrite rules (`/*` -> `/index.html`), and security headers.
   - **Option B (Static Site)**: Click **New +** -> **Static Site**, connect your repo, set Build Command to `npm run build` and Publish Directory to `dist`. In **Redirects/Rewrites**, add a rewrite: Source `/*` -> Destination `/index.html` (Action: `Rewrite`).
3. Under **Environment Variables**, set:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Deploy. Subsequent pushes to `main` will automatically trigger fresh builds.

### Post-Deployment Verification Checklist
1. Confirm `/events` and `/join` fetch live Supabase rows instead of `DEV` mock records.
2. Verify `/admin` prompts with the Supabase Auth login screen and rejects non-admin accounts (`You are not an admin`).
3. Ensure no legacy `VITE_*_PASSKEY` variables remain in your hosting provider's Environment Variables panel.
4. Reload a nested route directly (e.g., `/domains?domain=drone-tech` or `/admin/events`) to verify SPA fallback rewrites return HTTP `200`.

---

## 🛠️ Configuration Guide

| File | Purpose | Key Settings |
| :--- | :--- | :--- |
| [`vite.config.js`](vite.config.js) | Vite bundler config | Enables `@vitejs/plugin-react` for JSX transform and HMR |
| [`.oxlintrc.json`](.oxlintrc.json) | Static linter rules | Loads `react` and `oxc` plugins; `react/rules-of-hooks: "error"`, `react/only-export-components: "warn"` (`allowConstantExport: true`) |
| [`vercel.json`](vercel.json) | Vercel platform routing | Rewrites `/(.*)` -> `/index.html`; injects `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` headers |
| [`render.yaml`](render.yaml) | Render static blueprint | Runs `npm run build`, publishes `./dist`, adds `/*` -> `/index.html` rewrite and matching security headers |
| [`.gitignore`](.gitignore) | Version control exclusions | Ignores `node_modules`, `dist`, `dist-ssr`, `*.local`, `.env`, `.env.*` while tracking `!.env.example` |

---

## 📖 User Guide (Visitors & Student Applicants)

1. **Exploring Club Domains & Projects**:
   - Open `/domains` and click any technical division card (**AI & Machine Learning**, **VLSI**, **Robotics & IoT**, **Drone Technology**) to inspect focus areas, toolchains, and linked domain projects. Supports deep-linking via both `?domain=<id>` and `?id=<id>` (updating URL history cleanly with `{ replace: true }`).
   - Visit `/projects` to filter builds via `?domain=<id>` or search interactively across `title`, `description`, `technologies`, and `team_members`.
   - Use the top navbar search icon (`Search`) to jump quickly to matching sections using keywords (`event`, `project`, `team`, `domain`, `join`).
2. **Registering for Workshops & Hackathons**:
   - Navigate to `/events` and filter by category (`All`, `Bootcamp`, `Competition`, `Workshop`, `Hackathon`).
   - Open registration on an active upcoming event, choose **Solo** or **Team** (events whose category includes `hackathon` automatically pre-select `Team` participation), complete your student details, and save the generated confirmation code (`ABES-EVT-XXXXXX`).
   - While the registration modal (`Events.jsx`) is open, document body scrolling is locked (`overflow: hidden`) and pressing `Escape` dismisses the modal cleanly.
3. **Applying via the Join Us Portal**:
   - Open `/join` to check whether the active recruitment cycle is open and view the deadline formatted in IST (`Asia/Kolkata`).
   - Within 3 days of the IST deadline, `JoinUs.jsx` automatically surfaces an **applications closing soon** status indicator.
   - Renders active questions dynamically from `DEFAULT_FORM_QUESTIONS` (`name`, `email`, `studentId`, `branch`, `year`, `domain`, `role`, `portfolio`, `reason`) plus any administrator-added custom fields (`custom_answers` JSON object), and verifies cached local `drc_applied_<cycle_id>` status against `checkEmailExists()`.
4. **Browsing the Team Directory (`/team`)**:
   - Members are fetched ordered by ascending `sort_order` (`membersService.getAll()`) and grouped into **Club Leadership** (`leadership`), **Technical Domain Leads** (`technical`), **Creative & Management Team** (`management`), plus any custom categories added via `teamCategoriesService`.
   - Profile photos automatically fall back to `/club-emblem.png` if an external image URL fails to load.
5. **Switching Light & Dark Themes**:
   - Click the sun/moon icon in the navbar (or inside the mobile drawer) to toggle between light and dark themes across public pages.

---

## 🧭 Dashboard Documentation (`/admin`)

The Admin Control Center uses route-level and UI-level Role-Based Access Control (`ProtectedRoute.jsx` + `AdminLayout.jsx`):

| Route | Component | Allowed Roles | Key Operations |
| :--- | :--- | :--- | :--- |
| `/admin` | `Dashboard.jsx` | All verified admins | View counts (Events, Projects, Members, Applications, `New` badge), review recent applicants, update status inline |
| `/admin/events` | `EventsAdmin.jsx` | `super_admin`, `event_manager` | Create/edit/delete events, toggle `registration_open`/`is_past`, inspect participant rosters, restore default events in `DEV` |
| `/admin/projects` | `ProjectsAdmin.jsx` | `super_admin`, `domain_lead` | Manage projects per domain, set tech tags, team lists, GitHub/demo links, and `featured` status |
| `/admin/team` | `TeamAdmin.jsx` | `super_admin`, `social_media` | Add/edit/sort club members across `leadership`, `technical`, `management`, or custom categories |
| `/admin/domains` | `DomainsAdmin.jsx` | `super_admin`, `domain_lead` | Edit domain lead names, badges, focus areas, technologies, and banner visuals |
| `/admin/applications` | `ApplicationsAdmin.jsx` | `super_admin`, `domain_lead` | Open/close recruitment portal, start new rounds, toggle/add custom questions, filter and review applications |
| `/admin/announcements` | `AnnouncementsAdmin.jsx` | `super_admin`, `social_media` | Publish, edit, toggle active status, and set expiration dates for club notices |
| `/admin/users` | `UsersAdmin.jsx` | `super_admin` only | Manage `admin_users` records, roles, `domain_scope`, and active status |
| `/admin/settings` | `SettingsAdmin.jsx` | `super_admin` only | Inspect Supabase connection state and edit `recruitment_cycles` parameters |

### Session Timeout & Multi-Tab Logout (`useIdleLogout`)
- **Inactivity Tracking (`src/hooks/useIdleLogout.js`)**: Mounted once inside `AdminLayout.jsx` (`IDLE_MS = 30 * 60 * 1000`, `WARNING_MS = 60 * 1000`) and active only when `isAuthenticated` is true.
- **Zero-Rerender Activity Listeners**: Listens passively (`{ passive: true }`) to `mousemove`, `mousedown`, `keydown`, `scroll`, `touchstart`, and `click`, throttled to once per second using React refs.
- **Countdown Warning Banner**: Displays an accessible alert (`role="alert"`, `aria-live="polite"`) in the final 60 seconds with a **Stay logged in** button.
- **Sleep / Background Tab Guard**: Listens to `visibilitychange`; if a laptop wakes or tab regains focus after `IDLE_MS`, logout executes immediately.
- **Client-Side Redirect & Multi-Tab Sync**: Navigates to `/admin?reason=idle` (displaying *"You were logged out because of inactivity. Please log in again."*) and clears all open admin tabs simultaneously via `supabase.auth.onAuthStateChange` (`SIGNED_OUT`).

### Admin Login UX (`src/admin/AdminLogin.jsx`)
- Provides accessible email/password validation (`role="alert"` error banner, `aria-invalid`, and `.login-shake` feedback), password visibility toggling (`aria-label="Toggle password visibility"`), and auto-focus on `#admin-email`.
- Detects both `?reason=idle` query parameters and router `location.state?.reason === 'idle'` to show the inactivity notice without triggering on direct visits or manual logouts.

### Recruitment Portal & Question Builder (`src/admin/ApplicationsAdmin.jsx`)
- **Single-Click Open/Close Toggle**: Reopening a closed portal automatically generates a new `cycle-<timestamp>` identifier and increments `round_number` (`Recruitment Drive (Round N)`) so prior applicants are not locked out in new drives.
- **Explicit Round Reset (`handleStartNewRound`)**: Preserves all historical rows in PostgreSQL while creating a fresh active round.
- **Dynamic Question Builder**: Administrators can toggle `active` state on built-in questions, add custom `text` / `select` questions with comma-separated options, and bulk-transition unread `New` submissions to `Under Review` via `markAllAsReviewed()`.

### Platform Settings & Diagnostics (`src/admin/SettingsAdmin.jsx`)
- **Active Recruitment Cycle Form**: Accessible exclusively to `super_admin` accounts (`isSuperAdmin`), supporting creating or updating `title`, `subtitle`, `target_years`, `deadline`, `is_active`, `closed_message`, and `instructions` on `recruitment_cycles`.
- **Infrastructure Health & Cache Utilities**: Displays live `supabase` client connection status, active `VITE_SUPABASE_URL`, schema copy helper (`handleCopySchema`), and a browser cache reset action (`handleResetSeedData`) clearing `drc_*` `localStorage` keys.

---

## 🖼️ Screenshots & Visual Assets

Verified club photography and emblem assets bundled in [`public/`](public/) and [`public/abes/`](public/abes/) power the public portal and default event/domain previews:

| Asset Path | Usage in Portal |
| :--- | :--- |
| [`public/club-emblem.png`](public/club-emblem.png) | Navbar crest, Footer emblem, Admin login/sidebar brand, image fallback |
| [`public/college-logo.png`](public/college-logo.png) | ABES Engineering College co-branding in Home Hero & Footer |
| [`public/abes/banner.webp`](public/abes/banner.webp) | Hero visual banner asset |
| [`public/abes/bootcamp.webp`](public/abes/bootcamp.webp) | Drone & Robotics Bootcamp card & Drone Tech domain artwork |
| [`public/abes/circuit-bid.webp`](public/abes/circuit-bid.webp) | Circuit Bid competition & VLSI domain artwork |
| [`public/abes/fpv-assembly.webp`](public/abes/fpv-assembly.webp) | FPV Drone Assembly Workshop & Fixed-Wing UAV showcase |
| [`public/abes/proteus-simulink.webp`](public/abes/proteus-simulink.webp) | Proteus & Simulink Masterclass & AI/ML domain artwork |
| [`public/abes/robotohack.webp`](public/abes/robotohack.webp) | RobotoHack 48-hour hackathon showcase poster |

*Note: Dedicated rendered page screenshots are not yet committed in the repository. To preview live pages locally, start `npm run dev` and inspect `/`, `/domains`, `/events`, `/join`, and `/admin`.*

---

## 🛡️ Error Handling & Resilience

- **React `ErrorBoundary` (`src/components/ErrorBoundary.jsx`)**: Wraps all application routes in `App.jsx`. Uncaught render exceptions log to the console and present a recovery screen with **Reload Page** (`window.location.reload()`) and **Back to Home** (`/`).
- **Database Constraint Error Mapping (`dataService.js`, `Events.jsx`, `JoinUs.jsx`)**:
  - PostgreSQL SQLSTATE `23505` (unique violation) surfaces human-readable messages (*"You are already registered for this event."* / *"You have already applied for this recruitment cycle."*).
  - PostgreSQL SQLSTATE `42501` (RLS denial when cycles/events close) informs users that registrations or applications are currently closed.
- **Auth & Access-Control Guards (`AuthContext.jsx`, `ProtectedRoute.jsx`)**:
  - Invalid login credentials always throw a generic *"Wrong email or password"* error to prevent user enumeration.
  - Authenticated Supabase Auth users without an active `admin_users` row are signed out immediately with *"You are not an admin"*.
  - Authenticated admins hitting unauthorized sub-routes see an explicit **Access Restricted** view showing their active role and a dashboard return link.
- **Storage & Asset Fallbacks**:
  - `getLocal()` validates `localStorage` JSON types before returning cached arrays, resetting to `SEED_*` defaults if corrupted.
  - Member and card `<img>` tags attach `onError` handlers falling back to `/club-emblem.png`.

---

## 🧪 Testing & Verification

The project currently verifies code quality via **Oxlint** and **Vite production bundling** (no automated unit/E2E test runner is configured in `package.json`):

```bash
# 1. Static analysis & React Hooks check
npm run lint

# 2. Production bundle verification (outputs dist/)
npm run build

# 3. Preview production mode locally (tests import.meta.env.PROD behavior)
npm run preview
```

### Manual Functional Verification Checklist
- **Public Forms & RLS**: Submit an entry on `/events` and `/join`, then test duplicate submission with the same email to confirm `23505` rejection.
- **Role Isolation**: Log in to `/admin` with a scoped role (e.g., `event_manager`) and verify `/admin/users` displays the **Access Restricted** guard.
- **Idle Logout Timing**: Temporarily lower `IDLE_MS` and `WARNING_MS` in `src/hooks/useIdleLogout.js` locally, wait for the countdown banner, test **Stay logged in**, confirm automatic redirect to `/admin?reason=idle`, and restore `30 * 60 * 1000` / `60 * 1000` before committing.
- **Multi-Tab Sign-Out**: Open two `/admin` tabs, click **Sign Out** in one, and verify the second tab returns to `AdminLogin` via `onAuthStateChange`.

### Static Analysis Profile (`.oxlintrc.json`)
- `oxlint` enforces React correctness (`react/rules-of-hooks: error`) and Fast Refresh export warnings (`react/only-export-components: warn` with `allowConstantExport: true`) alongside `oxc` rules.
- Any new edits must exit with `0 errors` under `npm run lint` and compile cleanly via `npm run build` (`vite build`).

---

## ⚡ Performance Considerations

- **Client-Side Image Compression (`ImageUpload.jsx`)**: Device uploads are resized to a maximum dimension (`600px` for circular avatars, `1000px` for banners) and encoded as lightweight WebP (`0.82` quality, JPEG fallback) in HTML5 Canvas to avoid multi-megabyte payloads and `localStorage` quota exhaustion.
- **WebP Asset Delivery**: Event and domain photography under `public/abes/` is stored in `.webp` format for fast initial paint.
- **Zero-Rerender Activity Tracking (`useIdleLogout.js`)**: Mouse/keyboard listeners use `{ passive: true }`, throttle updates to 1 second, and store timestamps in React refs (`lastActivityRef`) so admin panels do not re-render on pointer movement.
- **Parallel Data Fetching**: Public pages (`Domains.jsx`, `Projects.jsx`, `Team.jsx`, `JoinUs.jsx`) and admin screens (`Dashboard.jsx`, `ApplicationsAdmin.jsx`) batch independent Supabase calls using `Promise.all(...)`.
- **Bundle Size Note**: Routes in `src/App.jsx` are currently imported eagerly, producing a single JS bundle (`> 500 kB` minified Vite warning). Dynamic `React.lazy()` code splitting can be introduced later if initial load optimization is needed.

---

## 💡 Use Cases

- **Annual & Round-Based Club Inductions**: Super administrators and domain leads launch recruitment rounds, customize application questions, track incoming candidates (`New` -> `Under Review` -> `Accepted` / `Rejected`), and close drives cleanly on IST deadlines.
- **Bootcamp, Workshop & Hackathon Registrations**: Event coordinators publish workshops (*Drone & Robotics Bootcamp*, *Circuit Bid*, *FPV Drone Assembly*, *RobotoHack*) and collect Solo or Team entries with instant confirmation pass codes.
- **Technical Domain & Project Recruiting Showcase**: Prospective 1st- and 2nd-year engineering students explore real club builds across AI/ML, VLSI, Robotics & IoT, and Drone Tech before choosing a vertical.
- **Leadership & Faculty Roster Publishing**: Media leads maintain categorized profiles for the Faculty Coordinator (`leadership`), domain heads (`technical`), and operations leads (`management`).
- **Time-Sensitive Campus Notices**: Active announcement banners on the home page direct visitors directly to `/join` or `/events`.

---

## 🔄 Operational Workflows

### Event Lifecycle Workflow
1. **Publish**: An `event_manager` or `super_admin` creates an event in `/admin/events` with `registration_open = true` and `is_past = false`.
2. **Register**: Students view the event on `/events`, fill out Solo or Team details, pass client validation, and receive a reference pass ID (`ABES-EVT-XXXXXX`) upon successful PostgreSQL insert.
3. **Inspect**: Coordinators open **Registrations** inside `/admin/events` to inspect enrolled teams, roll numbers, and contact info.
4. **Archive**: Once complete, an admin sets `registration_open = false` or marks `is_past = true`, immediately blocking further inserts at the database RLS policy level (`rls_registrations_insert`).

### Recruitment Drive Workflow
1. **Configure Cycle**: `super_admin` sets the active cycle ID, title, target years, and deadline in `/admin/settings` or toggles the portal open in `/admin/applications`.
2. **Candidate Submission**: Students submit one application per `(lower(email), cycle_id)` via `/join`, checked against `deadline` at `23:59:59.999+05:30` IST.
3. **Triage & Review**: `domain_lead` and `super_admin` filter submissions by domain/status, review applicant details, and advance statuses (`New` -> `Under Review` -> `Accepted` / `Rejected`).

---

## 🧯 Troubleshooting

| Symptom / Error | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Console error: `Supabase credentials missing or unconfigured` | `.env` is missing, `VITE_SUPABASE_URL` still contains `your-project-id`, or keys weren't injected in Vercel/Render. | Set valid `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, then restart `npm run dev` or redeploy. |
| `"You are not an admin"` right after valid login | User exists in Supabase Auth (`auth.users`) but lacks an active row (`is_active = true`) with matching `auth_user_id` in `public.admin_users`. | Insert/update the user's `auth_user_id` in `public.admin_users` per Step 5 of [`SETUP_ORDER.md`](SETUP_ORDER.md). |
| Public form returns `Registration/Applications are currently closed` (`42501`) | Event has `is_past = true` or `registration_open = false`, or `recruitment_cycles` is inactive / past `deadline`. | Re-open the event in `/admin/events` or activate/extend the recruitment cycle in `/admin/settings`. |
| Submission rejected with duplicate error (`23505`) | Same lowercased email already registered for that `event_id` or `cycle_id`. | This is expected unique-index behavior; start a fresh round for new drives if needed. |
| Blank or 404 page when reloading `/admin` or `/domains` in production | Static host lacks SPA fallback rewrite rules. | Verify [`vercel.json`](vercel.json) or [`render.yaml`](render.yaml) rewrite rules are active. |
| Google Drive / Dropbox image link fails to preview | Direct viewer URLs return HTML instead of raw image bytes. | Paste the link via `ImageUpload` / admin form—`normalizeImageUrl()` converts Drive & Dropbox links automatically—or upload the file directly. |

---

## ⚠️ Current Limitations

- **Contact Page Form (`src/pages/Contact.jsx`)**: Currently toggles a local confirmation state (`setFormSent(true)`) in the browser and does not yet persist messages to a Supabase table or trigger an email relay.
- **Browser-Local Customizations**: Dynamic custom team categories (`teamCategoriesService`) and custom recruitment form questions (`recruitment_form_questions` in `dataService.js`) are stored in `localStorage` rather than dedicated database columns/tables, so custom additions made in one admin browser do not automatically sync across all devices.
- **No Automated Test Suite**: Verification relies on `oxlint` (`npm run lint`), production builds (`npm run build`), and manual browser checks rather than automated unit or end-to-end tests.
- **Unchunked JS Bundle**: All public and admin views are eagerly imported in `src/App.jsx`, generating a single JS bundle (`> 500 kB`).
- **Base64 Image Storage**: Device uploads via `ImageUpload.jsx` store compressed data URIs directly in record `image_url` fields rather than uploading to Supabase Storage buckets.

---

## 🤝 Developer Contribution Guide

1. **Create a Feature Branch**: Branch off `main` for new work (`git checkout -b feat/your-feature` or `fix/issue-name`).
2. **Use Existing Shared Modules**:
   - Import the singleton database client from `src/lib/supabaseClient.js` (or `src/lib/supabase.js`) — never instantiate a second client.
   - Route CRUD requests through `src/lib/dataService.js` so payload sanitization (`cleanNull`, `cleanArray`), column alignment, and `DEV`/`PROD` guards remain consistent.
3. **Respect Schema & RLS Contracts**:
   - Keep form fields strictly aligned with real columns in [`supabase_schema.sql`](supabase_schema.sql).
   - Never add `.select()` after public anonymous `.insert()` calls on `event_registrations` or `applications`.
   - Never commit `.env`, credentials, or legacy passkey variables.
4. **Verify Before Committing**:
   ```bash
   npm run lint
   npm run build
   ```
   Ensure zero linter errors and a clean Vite build before opening a pull request against `main`.

---

## ❔ Frequently Asked Questions (FAQ)

<details>
<summary><strong>Can I run the site locally without setting up Supabase first?</strong></summary>
<p>Yes. When running <code>npm run dev</code> without <code>VITE_SUPABASE_URL</code> or <code>VITE_SUPABASE_ANON_KEY</code> configured, <code>src/lib/dataService.js</code> automatically seeds realistic ABES club data into browser <code>localStorage</code>. Note that live database persistence and production builds require a configured Supabase project.</p>
</details>

<details>
<summary><strong>Why can a student apply only once per recruitment cycle?</strong></summary>
<p>PostgreSQL enforces the unique index <code>unique_application_email_per_cycle</code> on <code>(lower(email), cycle_id)</code>, and <code>JoinUs.jsx</code> caches the submitted email locally under <code>drc_applied_&lt;cycle_id&gt;</code>. When an admin opens a new recruitment round with a fresh <code>cycle_id</code>, students can apply again.</p>
</details>

<details>
<summary><strong>Is an <code>@abes.ac.in</code> email strictly required to apply on <code>/join</code>?</strong></summary>
<p>The UI recommends <code>@abes.ac.in</code> addresses and highlights non-college emails, while form validation accepts any properly formatted email address with a domain.</p>
</details>

<details>
<summary><strong>How are recruitment deadlines evaluated across time zones?</strong></summary>
<p>Both <code>JoinUs.jsx</code> and <code>applicationsService.create()</code> parse the cycle <code>deadline</code> date at <code>23:59:59.999+05:30</code> (Asia/Kolkata IST), closing the form automatically once IST midnight passes.</p>
</details>

<details>
<summary><strong>How do I grant admin access to another team lead?</strong></summary>
<p>First create the user in <strong>Supabase Dashboard -> Authentication -> Users</strong> (with Auto Confirm enabled), then add their matching <code>auth_user_id</code>, email, and role (<code>domain_lead</code>, <code>event_manager</code>, <code>social_media</code>, or <code>super_admin</code>) into <code>public.admin_users</code>.</p>
</details>

---

## 🗺️ Future Improvements & Roadmap

Potential technical enhancements directly aligned with the current codebase architecture:

- **Route-Based Code Splitting**: Convert static `/admin/*` imports in [`src/App.jsx`](src/App.jsx) to `React.lazy()` + `<Suspense>` to reduce the main bundle size below Vite's 500 kB warning threshold.
- **Persistent Contact Inquiries**: Connect [`src/pages/Contact.jsx`](src/pages/Contact.jsx) to a dedicated Supabase `inquiries` table or serverless email endpoint instead of client-only confirmation state.
- **Database-Synced Recruitment Questions & Team Categories**: Persist custom form builder schemas (`questions`) and custom member categories in PostgreSQL rather than browser `localStorage`.
- **Supabase Storage Integration**: Upload compressed images from [`src/components/ImageUpload.jsx`](src/components/ImageUpload.jsx) to Supabase Storage buckets instead of storing base64 data URIs inside database text columns.
- **Automated Testing Suite**: Add component/service unit tests and Playwright end-to-end checks covering RLS rejections, duplicate checks, and admin idle-timeout transitions.

---

## 🙏 Acknowledgements

- **ABES Engineering College, Ghaziabad** — Institutional support, Robotics Innovation Hub (Lab 304), and Flight Cage infrastructure.
- **Ms. Unnati Mehta** (*Assistant Professor, Dept. of ECE & Faculty Coordinator*) — Academic mentorship, administrative guidance, and oversight of club initiatives.
- **DRC Executive Council & Domain Leads** — Technical leadership across AI & Machine Learning, VLSI, Robotics & IoT, Drone Technology, Events, Outreach, and Media.
- **Open-Source Ecosystem** — Built with React, Vite, React Router, Supabase (`@supabase/supabase-js`), Lucide React icons, and Oxlint.

---

## 📄 License, Repository & Contact Information

### License Status
No standalone `LICENSE` file is currently present in the repository, and [`package.json`](package.json) declares `"private": true`. All source code, institutional branding, and club photography belong to the **Drone & Robotics Club — ABES Engineering College** unless explicitly licensed otherwise by the maintainers.

### Repository & Club Contact
- **GitHub Repository**: https://github.com/utkarsh1906-keshari/Club-Website
- **Official Email**: `contact@droneandrobotics.club`
- **Lab & Flight Cage**: Robotics Innovation Hub, Lab 304, Aerospace & ECE Block, ABES Engineering College, Ghaziabad
- **Open Lab Hours**: Fridays at 4:00 PM (as listed on `/contact`)
