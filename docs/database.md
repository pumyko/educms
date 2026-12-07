# EduCMS Database

PostgreSQL schema managed with [node-pg-migrate](https://github.com/salsita/node-pg-migrate). Migrations live in `apps/api/migrations/`.

## Commands

Run from the repository root (or inside `apps/api` without the `-w` flag):

```bash
npm run migrate -w apps/api          # apply pending migrations
npm run migrate:down -w apps/api     # roll back the last migration
npm run migrate:create -w apps/api -- <name>   # create a new migration file
npm run seed -w apps/api             # reset and seed development data
```

The connection string comes from `DATABASE_URL` in `apps/api/.env`. The seed script refuses to run when `NODE_ENV=production` and truncates all tables before inserting.

## Tables

### users

| Column | Type | Notes |
| --- | --- | --- |
| id | serial PK | |
| username | varchar(50) | unique, not null |
| email | varchar(255) | unique, not null |
| password_hash | varchar(255) | bcrypt, never returned by the API |
| first_name, last_name | varchar(100) | |
| role | varchar(20) | check: admin, editor, author, subscriber; default subscriber |
| is_active | boolean | default true; deactivation instead of deletion |
| created_at, updated_at | timestamptz | |

### categories

id, name (unique), slug (unique), description, timestamps.

### tags

id, name (unique), slug (unique), timestamps.

### media

id, filename (unique), original_name, mime_type, size_bytes, path, alt_text, caption, uploaded_by → users (SET NULL), timestamps.

### posts

| Column | Type | Notes |
| --- | --- | --- |
| id | serial PK | |
| title | varchar(255) | not null |
| slug | varchar(280) | unique, not null |
| excerpt | text | |
| content | text | not null, default '' |
| status | varchar(20) | check: draft, published, archived; default draft |
| author_id | integer | → users, RESTRICT (authors with posts can't be deleted; deactivate instead) |
| category_id | integer | → categories, SET NULL |
| featured_image_id | integer | → media, SET NULL |
| meta_title, meta_description, meta_keywords | varchar | SEO fields |
| view_count | integer | default 0 |
| published_at | timestamptz | set when published |
| created_at, updated_at | timestamptz | |

### post_tags

Join table: post_id → posts (CASCADE), tag_id → tags (CASCADE), composite PK.

### comments

id, post_id → posts (CASCADE), user_id → users (SET NULL, nullable for guest/spam entries), content, status (check: pending, approved, spam, trash; default pending), timestamps.

### post_versions

A snapshot is created for every post content update (and version 1 at creation).

id, post_id → posts (CASCADE), version_number (unique per post), title, content, excerpt, meta_title, meta_description, meta_keywords, status, created_by → users (SET NULL), created_at.

### activity_log

Audit trail; rows are never deleted.

id, user_id → users (SET NULL), action, entity_type, entity_id, details (jsonb), created_at.

## Indexes

Beyond the unique indexes on usernames, emails, and slugs:

- users.role
- posts.status, posts.author_id, posts.category_id, posts.published_at
- post_tags.tag_id
- comments.post_id, comments.status
- media.uploaded_by
- activity_log.user_id, activity_log.created_at

## Seed Data

`npm run seed -w apps/api` creates:

- 5 users: `admin`, `editor`, `author`, `author2`, `subscriber` (password `Password123!` unless `SEED_PASSWORD` is set)
- 5 categories, 8 tags
- 10 posts (6 published, 3 drafts, 1 archived) with SEO fields, tags, and an initial version each
- 10 comments across all moderation statuses

Media and activity_log are left empty; they are populated by real application usage (uploads in Phase 9, audit logging from Phase 4 onward).
