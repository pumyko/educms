# System Architecture - EduCMS

## Architecture Overview

EduCMS uses a cloud-based monorepo architecture with a separate frontend, backend API, shared validation package, PostgreSQL database, and cloud deployment.

```mermaid
flowchart TD
    Reader[Public Reader or Subscriber] --> PublicSite[Public EduCMS Site on Vercel]
    Staff[Admin, Editor, Author] --> AdminPanel[Admin Panel on Vercel]
    PublicSite --> API[Express API on Render]
    AdminPanel --> API
    API --> Auth[JWT Authentication and RBAC]
    API --> DB[(PostgreSQL on Render)]
    API --> Docs[Scalar OpenAPI Docs]
    API --> Media[Filesystem Upload Storage]
    GitHub[GitHub Repository] --> CI[GitHub Actions CI]
    CI --> Checks[Lint, Build, Migrate, Seed, API Tests, Web Tests]
```

## Frontend

The frontend is built with React, Vite, TypeScript, Tailwind CSS, shadcn/ui, React Router, TanStack Query, React Hook Form, Zod, TipTap, and Recharts. It provides two user-facing areas:

1. Public site for published educational content.
2. Admin CMS panel for authenticated content management.

The frontend follows feature folders. Each feature has typed API functions and hooks over the shared API client. Components do not fetch directly. Route guards protect authenticated and role-restricted screens.

## Backend

The backend is an Express REST API written in TypeScript. It uses a layered architecture:

```text
Routes -> Middleware -> Controllers -> Services -> Repositories -> PostgreSQL
```

Controllers handle HTTP concerns. Services own business logic, RBAC ownership checks, versioning, and activity logging. Repositories issue parameterized SQL queries.

## Shared Package

`packages/shared` contains constants, response envelope types, entity types, and Zod schemas used by both apps. This reduces validation drift between API requests and frontend forms.

## Data Flow: Publishing a Post

```mermaid
sequenceDiagram
    participant Editor
    participant Web as Vercel Frontend
    participant API as Render API
    participant DB as PostgreSQL
    Editor->>Web: Click Publish
    Web->>API: PATCH /api/posts/:id/publish with Bearer token
    API->>API: Validate token and reload user
    API->>API: requireRole(admin, editor)
    API->>DB: Update post status and activity log
    DB-->>API: Updated post
    API-->>Web: Success envelope
    Web->>Web: Invalidate posts and analytics queries
```

## Authentication and Authorization

EduCMS uses JWT authentication with four roles:

- Admin
- Editor
- Author
- Subscriber

The API reloads the user from the database on each authenticated request so deactivation and role changes take effect immediately. Authors also receive service-level ownership checks.

## Cloud Infrastructure

- Frontend: Vercel
- API: Render Node web service
- Database: Render PostgreSQL
- CI: GitHub Actions
- API docs: Scalar/OpenAPI served by the API

## Technology Justification

React and Vite are suitable for a responsive CMS interface with code-split admin features. Express provides a simple and explicit REST API. PostgreSQL is suitable because the domain is relational: users, posts, categories, tags, comments, media, versions, and logs. Vercel and Render provide accessible cloud deployment without changing the application architecture.

