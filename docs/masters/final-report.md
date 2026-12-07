# Final Report - EduCMS

## EduCMS - A Cloud-Based Educational Content Management System for Institutional Publishing and Learning Resource Governance

## 1. Introduction

EduCMS is a cloud-based educational content management system designed for institutions that need to publish learning resources, articles, announcements, and public educational content through a controlled digital workflow. The system combines a public content website with a secure role-based administration panel. It is implemented as a modern full-stack web application with a React/Vite frontend, an Express/TypeScript REST API, a PostgreSQL database, automated tests, API documentation, and public cloud deployment.

The project is positioned as a practical response to a common institutional problem: educational organizations need to communicate and publish reliably, but they also need governance. A simple website can display information, but it usually does not provide author ownership, editorial approval, version history, media management, comment moderation, analytics, or secure user roles. On the other hand, a full learning management system may be broader and heavier than necessary when the primary goal is public learning resource publishing. EduCMS fills this middle space.

## 2. Problem Statement

Educational institutions regularly need to publish and maintain digital learning content. This content may include articles, tutorials, announcements, resource pages, newsletters, and public learning material. In many institutions, publishing is shared across multiple people: administrators manage the system, editors review and publish content, authors write material, and readers or subscribers consume the content and interact through comments.

Without a structured system, this workflow can become insecure and inconsistent. Authors may have too much access, drafts may accidentally become public, old versions may be lost, comments may appear without moderation, and administrators may not have visibility into content performance. These risks are especially important in education, where published material represents institutional credibility and may be accessed by students, staff, parents, and external stakeholders.

EduCMS addresses this problem by providing a cloud-hosted CMS with a public site and a role-based admin panel. It supports draft, preview, publish, archive, comment moderation, user management, media management, SEO metadata, analytics, and API documentation.

## 3. Research and Literature Review

The design of EduCMS is informed by common themes in educational technology, content management, cloud computing, and application security. Educational publishing requires more than static web pages because institutional content is produced by multiple users and usually needs review before publication. This creates a need for role-based workflows and auditability.

Cloud-based systems are appropriate for this domain because institutional users may work from different locations and devices. Hosting the frontend, API, and database in cloud services makes the system accessible through public URLs and reduces the burden of local infrastructure management. EduCMS uses Vercel for the frontend and Render for the API and PostgreSQL database, which is sufficient for demonstration and small-scale institutional use.

Role-based access control is also central to this type of system. Administrators, editors, authors, and subscribers should not have the same permissions. EduCMS implements this with route-level role checks and service-level ownership checks. Authors can be limited to their own content, while editors and administrators can manage broader publishing workflows.

Security research and best practice also support the use of server-side validation, parameterized SQL, rate limiting, controlled CORS, secure headers, and careful file upload validation. EduCMS applies these principles through shared Zod schemas, a layered Express API, PostgreSQL parameterized queries, Helmet, CORS configuration, rate limiters, and MIME plus magic-byte validation for uploads.

## 4. Proposed Solution

EduCMS provides a complete educational CMS with two connected user experiences. The public site displays approved educational content, categories, tags, search, article pages, and approved comments. The admin panel provides authenticated workflows for managing posts, comments, media, users, and analytics.

The solution is designed around maintainability and correctness. The frontend uses feature folders, typed API services, TanStack Query hooks, and shared validation schemas. The backend uses routes, middleware, controllers, services, repositories, and PostgreSQL. The shared package acts as the contract between frontend and backend, reducing duplicate definitions and validation drift.

The proposed solution also deliberately avoids unnecessary platform complexity. The system does not require a monolithic enterprise CMS or a full learning management system because the core problem is structured publication, not course enrolment, grading, or assessment delivery. EduCMS therefore focuses on the workflows that matter for publishing governance: who can write, who can publish, what content is publicly visible, how comments are moderated, how media is controlled, and how administrators can observe system activity. This makes the system easier to understand, easier to deploy, and easier for a small institution to operate.

Another important design choice is the separation between the public site and the administrative interface. Both are served from the frontend application, but they use different routes and different API namespaces. The public site consumes public endpoints that only return published content and approved comments. The admin panel uses authenticated endpoints protected by JWT and role checks. This separation reduces the risk that a UI mistake exposes unpublished material, because the backend also enforces the boundary.

## 5. System Requirements

The main functional requirements are authentication, role-based access, content creation, content editing, draft preview, publishing, archiving, taxonomy management, media upload, comment moderation, user management, analytics, and public content browsing. The main non-functional requirements are security, maintainability, testability, cloud accessibility, scalability within a small-to-medium institutional context, and clear deployment documentation.

EduCMS also requires consistent API responses, validation of request data, database integrity, and protection against common risks such as unauthorized access, SQL injection, unsafe uploads, and accidental exposure of draft content.

The user roles translate these requirements into practical responsibilities. Administrators can manage users and higher-risk system resources. Editors can participate in publishing and moderation workflows. Authors can create and maintain their own content without gaining full administrative control. Subscribers can log in and interact with public content without accessing staff functions. This role model is intentionally simple enough for an educational institution to understand, while still supporting a realistic separation of duties.

The system also has deployment requirements. It must be accessible through public URLs, run in cloud infrastructure, expose API documentation, use environment variables for secrets, and be buildable from a clean repository. The included Vercel, Render, and GitHub Actions configuration addresses these requirements.

## 6. System Architecture

EduCMS is organized as an npm workspaces monorepo. `apps/web` contains the React/Vite frontend. `apps/api` contains the Express REST API. `packages/shared` contains shared constants, types, and Zod schemas. This structure allows the frontend and backend to evolve independently while sharing the definitions that must remain consistent.

The frontend is deployed to Vercel and communicates with the API through `VITE_API_URL`. The backend is deployed to Render and connects to PostgreSQL through `DATABASE_URL`. GitHub Actions provides CI by installing dependencies, linting, building, applying migrations, seeding a Postgres service container, and running backend and frontend tests.

The backend request flow is layered: routes mount authentication, role, validation, upload, and rate-limit middleware; controllers handle HTTP input/output; services implement business rules and ownership checks; repositories perform parameterized SQL queries. This structure makes the code easier to test and reduces coupling between web concerns and data access.

The frontend architecture is similarly modular. Feature folders group pages, API functions, and hooks by domain, such as auth, posts, comments, media, users, dashboard, analytics, taxonomy, and public content. This avoids a flat structure where unrelated files are difficult to trace. It also makes future extension more controlled, because adding a new CMS feature can follow the same pattern: define shared types or schemas where needed, add API services, wrap them with query hooks, and build UI components around those hooks.

The shared package is one of the most important architectural decisions. In many full-stack projects, client and server validation drift apart over time. EduCMS reduces that risk by putting role constants, status constants, response envelope types, entity types, and Zod schemas in `packages/shared`. The API validates incoming requests with the same schemas that the frontend uses for form resolvers. This is a practical example of using a monorepo to improve correctness rather than simply grouping code together.

## 7. Database Design

PostgreSQL stores the core entities: users, posts, categories, tags, post_tags, comments, media, post_versions, and activity_log. This relational model is appropriate because CMS data has strong relationships. Users author posts. Posts belong to categories and tags. Comments belong to posts. Media can be uploaded by users and attached as featured images. Post versions belong to posts and support rollback.

The schema uses constraints and indexes to protect integrity and performance. Roles and statuses use check constraints. Unique constraints protect usernames, emails, and slugs. Foreign keys enforce relationships. Indexes support common filters such as post status, author, category, comment status, and activity log time.

Post versioning is especially important for governance. Every content or SEO change can append a snapshot to `post_versions`, and rollback restores content while preserving a linear history. This supports institutional accountability because history is not silently overwritten.

The database design also reflects moderation and audit requirements. Comments carry status values rather than being immediately visible. Activity logging records important user actions so staff can understand recent changes. Media records store metadata separately from post content, allowing uploaded files to be reused or referenced safely. The schema intentionally supports deactivation rather than deletion for users with authored content, which preserves historical accountability.

From a scalability perspective, PostgreSQL is sufficient for the expected workload and gives the project a clear upgrade path. If the public site grows, published content queries can be cached. If search becomes more important, PostgreSQL full-text search can be added. If media volume grows, file storage can move to object storage while the database continues to store metadata.

## 8. Implementation

The implemented application includes a public educational content site and a secure CMS panel. The public site shows published articles only, supports content browsing, and keeps draft or archived content hidden. The admin panel includes dashboard statistics, post management, taxonomy management, comment moderation, media management, user management, and analytics.

Authentication uses JWTs, and the API reloads the authenticated user from the database on every request. This design means that deactivating a user or changing a role takes effect immediately, even if the user still has an old token. Authorization is enforced both at the route level and in services where ownership matters.

The frontend uses reusable shared components for loading, empty, error, status badge, role badge, stat card, and confirmation states. Feature pages use TanStack Query so mutations can invalidate the correct query families and keep the UI consistent.

API documentation is generated and served through Scalar/OpenAPI. This makes the API testable by evaluators and supports professional handoff because endpoints, request bodies, response formats, and authentication requirements are visible.

The implementation also includes operational details that are often missing from student projects. The API response format is consistent, using success and error envelopes. The error handler maps validation, authorization, database, and upload errors into predictable responses. The frontend handles loading, empty, error, and success states rather than assuming every request succeeds. The admin navigation is role-aware, so users do not see irrelevant tools. These details improve the professional quality of the system because they affect real usability and maintenance.

The public publishing workflow is a key demonstration of the system's purpose. A staff user can create a draft, preview the draft using the public article layout, publish it when ready, and then make it visible on the public site. A subscriber can comment, but the comment remains pending until moderation. This workflow directly reflects the institutional need for controlled public communication.

## 9. Security Considerations

EduCMS includes several security controls. Passwords are hashed with bcrypt. JWT secrets are configured through environment variables, and production refuses unsafe missing secrets. CORS is pinned to the frontend origin. Helmet is used for HTTP headers. Rate limiting protects general API access, login attempts, comments, and uploads. Validation is performed with Zod schemas shared across frontend and backend.

Database access uses parameterized SQL, reducing SQL injection risk. File uploads validate both MIME type and magic-byte signature, enforce size limits, and store randomized filenames. The public API namespace is separated from admin endpoints and only exposes published content and approved comments.

Remaining production hardening includes persistent object storage for uploads, stronger token lifecycle features such as refresh-token rotation or server-side revocation, and replacing public demo accounts with institution-specific accounts for real deployment.

The project also documents its limitations honestly. Demo accounts are suitable for evaluation but should be replaced in a real institution. Render free-tier storage is suitable for demonstration but not reliable long-term media retention. Render free-tier services may sleep, which affects first response time. These limitations do not invalidate the architecture; they identify the difference between a public checkpoint deployment and a fully funded production deployment.

## 10. Testing and Quality Assurance

EduCMS includes automated testing at multiple layers. Backend integration tests use Vitest and Supertest against the real Express application and a migrated/seeded PostgreSQL database. Frontend tests use Vitest, jsdom, and Testing Library. Browser QA uses Playwright to validate a real user journey through the public site and admin workflows.

The latest local audit pass recorded 89 backend integration tests, 22 frontend component tests, and a documented 17-step browser QA flow. CI runs lint, build, migrations, seed, backend tests, and frontend tests. This provides evidence that the system is not only implemented but repeatably verifiable.

The QA approach is aligned with risk. Backend tests cover business rules, RBAC, validation, public/private content boundaries, and database-backed behavior. Frontend tests focus on route guards, login behavior, navigation filtering, and reusable components. Browser QA covers the end-to-end experience that matters most for demonstration: public browsing, admin login, publishing, moderation, and cleanup. This layered approach is stronger than relying only on unit tests because EduCMS depends on the interaction between UI, API, authentication, and database state.

Before final submission, the recommended quality gate is to run `npm run lint`, `npm run build`, and `npm run test`, then run browser QA if both dev servers are available. Because backend tests require a migrated and seeded PostgreSQL database, the submission documentation explains the database prerequisite.

## 11. Cloud Deployment

The live frontend is deployed on Vercel at `https://educms-sandy.vercel.app`. The admin panel is available at `/admin`. The API is deployed on Render at `https://educms-api.onrender.com`, with interactive API docs at `/api/docs` and OpenAPI JSON at `/api/openapi.json`.

The deployment configuration is stored in `vercel.json` and `render.yaml`. Vercel builds the web workspace and serves the static SPA. Render builds the API, applies migrations, starts the Node server, and provisions PostgreSQL through the blueprint. Environment variables configure database access, JWT secrets, frontend CORS origin, upload directory, and file size limits.

The known limitation is that free-tier Render services may sleep after inactivity, causing the first API request to be slow. Uploads may also be ephemeral without persistent storage. These limitations are documented and acceptable for a checkpoint demo, but production deployment should use persistent disk or object storage.

The deployment model is intentionally portable. Although the live deployment uses Vercel and Render, the architecture could move to equivalent providers with minimal change. The frontend is a static Vite build. The API is a Node service. The database is PostgreSQL. This avoids lock-in to a single proprietary runtime. The main provider-specific files are configuration files, not application code.

For demonstration, the deployed API docs are especially useful. Evaluators can open the API docs, inspect endpoints, authenticate with a demo account, and test protected routes. This makes the backend visible rather than hidden behind the UI.

## 12. Evaluation

Against the checkpoint requirements, EduCMS is strong because it already exists as a deployed and tested system. It identifies a real-world educational publishing problem, implements the application, documents the architecture, uses cloud deployment, includes CI, and provides professional reports and presentation material.

The system demonstrates scalability in a practical sense: the frontend and API are separated, the API is stateless aside from database and upload storage, PostgreSQL handles relational integrity, and the codebase is modular. It demonstrates security through RBAC, validation, upload checks, and public/admin separation. It demonstrates maintainability through shared contracts, layered backend structure, feature-based frontend organization, and automated tests.

The most important evaluation result is that EduCMS is not merely a design proposal. It is a working system with public links, seeded demo accounts, API documentation, automated tests, and deployment configuration. This matters because the checkpoint asks for a robust, scalable, production-ready web application. EduCMS provides evidence across implementation, cloud deployment, QA, and documentation.

The evaluation also shows a clear boundary between completed requirements and future improvements. The current system is sufficient for the academic objective. Future enhancements such as object storage, refresh tokens, monitoring, and deeper analytics would improve production maturity, but they are not required to prove the core architecture and functionality.

## 13. Challenges

The main technical challenge in a CMS is avoiding drift between frontend forms and backend validation. EduCMS solves this with `@educms/shared`. Another challenge is permission revocation with JWTs. EduCMS solves this by reloading the user on each authenticated request rather than trusting token claims alone. Upload safety is also challenging because file extensions and client MIME headers cannot be trusted; EduCMS validates signatures and stores safe filenames.

For the checkpoint, the main challenge was packaging. The implementation already existed, but the academic evidence needed to be explicit: research framing, diagrams, security review, QA report, cloud deployment evidence, final report, and presentation script.

## 14. Future Improvements

Future improvements include S3-compatible object storage for media, persistent production monitoring, deeper audit search, full-text search with PostgreSQL `tsvector`, email notifications for moderation, richer analytics, refresh tokens, optional multi-institution tenancy, and accessibility audits across more viewport sizes.

These are future enhancements rather than blockers. The current system already demonstrates the required cloud-based web system design and implementation.

## 15. Conclusion

EduCMS is a professional cloud-based educational CMS that addresses a practical institutional problem. It provides secure role-based publishing, public content access, content workflows, moderation, media management, analytics, version history, API documentation, automated tests, CI, and cloud deployment.

The project should be submitted as a real deployed education CMS rather than a prototype. Its strongest quality is that the implementation and the academic evidence now align: the system works, the architecture is documented, the deployment is public, the security and QA posture are explained, and the final report and presentation are ready for evaluation.
