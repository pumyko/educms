# Database Design - EduCMS

## Overview

EduCMS uses PostgreSQL as the system of record. The database is managed through `node-pg-migrate`, with migrations in `apps/api/migrations` and seed data in `apps/api/src/database/seed.ts`.

## Entity Relationship Summary

```mermaid
erDiagram
    USERS ||--o{ POSTS : authors
    USERS ||--o{ COMMENTS : writes
    USERS ||--o{ MEDIA : uploads
    USERS ||--o{ ACTIVITY_LOG : performs
    CATEGORIES ||--o{ POSTS : classifies
    POSTS ||--o{ COMMENTS : receives
    POSTS ||--o{ POST_VERSIONS : snapshots
    POSTS ||--o{ POST_TAGS : has
    TAGS ||--o{ POST_TAGS : labels
    MEDIA ||--o{ POSTS : featured_image
```

## Core Tables

- `users`: accounts, roles, active status, and password hashes.
- `posts`: educational content, status, SEO fields, view counts, publication timestamp, author, category, and featured image.
- `categories` and `tags`: content organization.
- `post_tags`: many-to-many relationship between posts and tags.
- `comments`: moderated discussion with pending, approved, spam, and trash states.
- `media`: uploaded file metadata.
- `post_versions`: content snapshots for version history and rollback.
- `activity_log`: append-only operational history.

## Integrity Controls

The schema uses foreign keys, status/role check constraints, unique constraints, and indexes for common filters. Posts restrict deletion of users who authored content; users are deactivated instead. Category and media references use `SET NULL` where preserving content is more important than preserving the relationship. Tag links cascade through the join table.

## Seed Data

The seed creates demo accounts, categories, tags, posts, post versions, and comments. It refuses production seeding and guards remote seeding behind `ALLOW_REMOTE_SEED=true`.

## Design Justification

PostgreSQL is a good fit because EduCMS depends on structured relationships and transactional updates. Post creation/update involves posts, tags, and version snapshots, which benefits from ACID transactions. Relational constraints also strengthen the correctness of RBAC workflows, comment moderation, and content organization.

