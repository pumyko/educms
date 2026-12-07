# Research Review - EduCMS

## Problem Context

Educational institutions regularly publish learning resources, announcements, articles, event updates, policy notices, and knowledge-base material for students and staff. A basic website can publish pages, but it often lacks controlled editorial workflows, content ownership, moderation, auditability, analytics, and secure administration. A full learning management system can be too broad when the immediate need is publication governance rather than course delivery.

EduCMS addresses this middle ground: a cloud-based content management system focused on institutional publishing and learning resource governance. It provides a public educational content site and a protected administration panel where different roles can create, review, publish, moderate, and analyze content.

## Relevant Themes

### Educational Content Management

Education publishing requires more than page editing. Institutions need repeatable workflows for drafts, review, publication, archiving, version history, and media reuse. Content is also often produced by multiple contributors, which creates a need for role separation between administrators, editors, authors, and readers. EduCMS implements this through post statuses, role-based navigation, service-level ownership checks, and version snapshots.

### Cloud-Based Access

Cloud deployment supports remote access, lower setup cost, and easier demonstration to stakeholders. A frontend hosted on Vercel and an API/database hosted on Render separates static delivery from server-side data management. This is appropriate for a small to medium institutional CMS because the frontend can scale independently while the API owns authentication, validation, and persistence.

### Role-Based Access Control

Role-based access control is important in education systems because administrative actions should not be available to every authenticated user. EduCMS uses four roles: admin, editor, author, and subscriber. Route-level guards protect broad endpoint categories, while service-level checks protect ownership-sensitive behavior such as author access to posts and media.

### Moderation and Governance

Public comment spaces in education require moderation. EduCMS places reader comments into a pending state and exposes approval, spam, and trash workflows to staff. This reduces the risk of harmful or irrelevant public content and gives the institution control over public discussion.

### Security and Data Integrity

Institutional systems need predictable validation and secure storage patterns. EduCMS uses shared Zod schemas across frontend and backend, parameterized SQL, JWT authentication, user reload on every authenticated request, rate limiting, CORS controls, Helmet headers, MIME and magic-byte upload validation, and environment variables for secrets.

### Analytics and Continuous Improvement

Content analytics help institutions understand what resources are being read and which material needs improvement. EduCMS includes dashboard and analytics views for content performance, user activity, and post engagement.

## Research-Driven Design Implications

The research context supports EduCMS's current design:

- A CMS is appropriate because the problem is recurring institutional publishing.
- Cloud deployment is appropriate because the system must be accessible outside one local machine.
- RBAC is required because content governance depends on different permissions.
- PostgreSQL is appropriate because posts, users, comments, media, taxonomies, and versions are relational.
- A REST API is appropriate because the frontend, API docs, and future clients can use the same interface.
- Automated tests and CI are appropriate because submission quality depends on repeatability.

## Conclusion

EduCMS is technically aligned with the needs of educational content governance. It does not attempt to replace an LMS; instead, it fills a practical gap between a simple website and a full course management platform by providing secure, cloud-hosted, role-based publishing workflows.

