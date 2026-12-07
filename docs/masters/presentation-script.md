# 10-Minute Presentation Script - EduCMS

## 0:00-1:00 - Introduction

Hello, my project is EduCMS, a cloud-based educational content management system for institutional publishing and learning resource governance. The system is designed for schools or educational organizations that need to publish articles, announcements, and learning resources while controlling roles, editorial workflows, moderation, media, SEO metadata, and analytics.

## 1:00-2:00 - Problem

Many institutions either use simple websites that lack governance or large learning platforms that are too broad for publishing-focused work. EduCMS solves the middle problem: secure educational publishing with role-based workflows. It supports administrators, editors, authors, and subscribers, so content creation and publication are controlled rather than informal.

## 2:00-3:00 - Solution Overview

EduCMS has two user-facing areas. The public site shows published educational content, categories, tags, search, articles, and approved comments. The admin panel allows staff to manage posts, comments, media, users, analytics, and content workflows. Drafts can be previewed before publication, and content changes are versioned.

## 3:00-4:15 - Architecture

The frontend is React, Vite, TypeScript, Tailwind, and shadcn/ui, deployed on Vercel. The backend is an Express TypeScript REST API deployed on Render. PostgreSQL stores users, posts, categories, tags, comments, media records, post versions, and activity logs. A shared package contains constants, types, and Zod schemas used by both frontend and backend.

The API follows routes, middleware, controllers, services, repositories, and PostgreSQL. This keeps the system maintainable and separates HTTP handling from business logic and SQL.

## 4:15-5:30 - Security and Governance

EduCMS uses JWT authentication and role-based access control. The API reloads the user on every authenticated request so deactivation and role changes take effect immediately. Authors are limited to their own content where appropriate. Public endpoints only return published content, and comments require moderation before public display.

The system also uses shared validation, parameterized SQL, Helmet, CORS, rate limiting, and upload validation with MIME and magic-byte checks.

## 5:30-6:45 - Database and Features

The database is relational because the domain is relational. Users author posts. Posts belong to categories and tags. Comments belong to posts. Media can be attached to content. Every content update creates a version snapshot so rollback is possible.

Key features include post workflows, taxonomy management, comment moderation, media library, user management, SEO metadata, dashboard analytics, activity logging, API documentation, and public reading pages.

## 6:45-7:45 - Testing and CI

The project includes backend integration tests, frontend component tests, and a browser QA suite. GitHub Actions runs lint, build, migrations, seed, backend tests, and frontend tests. This gives evidence that the system is not only built but also verifiable.

## 7:45-8:45 - Cloud Deployment

The live frontend is hosted on Vercel. The API and PostgreSQL database are hosted on Render. The API also exposes interactive Scalar/OpenAPI documentation. The deployment is accessible through public links, with documented environment variables and known free-tier limitations.

## 8:45-9:30 - Demo Flow

Before recording, wake the Render API by opening the API docs or health endpoint, then confirm login works with the demo account.

For the demo, I would open the public site, browse published articles, then log in to `/admin` using the admin demo account. I would show the dashboard, posts list, post editor, preview workflow, comments moderation, media page, users page, analytics, and API docs.

## 9:30-10:00 - Conclusion

EduCMS meets the cloud-based web system checkpoint by solving a real educational publishing problem with a secure, role-based, deployed, tested, and documented system. The remaining future improvements are production hardening items such as persistent object storage, richer search, and deeper monitoring.
