# EduCMS User Manual

## Signing in

Open the app and enter your email and password. Demo accounts (seeded
environments) all use the password `Password123!`:

| Account | Email | Role |
| --- | --- | --- |
| Alice Nguyen | admin@educms.local | Admin |
| Edgar Reyes | editor@educms.local | Editor |
| Aisha Karim | author@educms.local | Author |
| Sofia Marin | subscriber@educms.local | Subscriber |

If your account is deactivated you'll see "Invalid email or password" — contact
an administrator.

## Roles at a glance

| Capability | Admin | Editor | Author | Subscriber |
| --- | :-: | :-: | :-: | :-: |
| Dashboard | ✓ | ✓ | ✓ | limited |
| Create/edit own posts | ✓ | ✓ | ✓ | |
| Edit anyone's posts | ✓ | ✓ | | |
| Publish / archive / restore versions | ✓ | ✓ | | |
| Delete posts | ✓ | | | |
| Moderate comments | ✓ | ✓ | | |
| Comment on published posts | ✓ | ✓ | ✓ | ✓ |
| Upload media / edit own media | ✓ | ✓ | ✓ | |
| Manage categories & tags | ✓ | | | |
| Manage users & roles | ✓ | | | |
| Analytics page | ✓ | ✓ | | |

## Dashboard

Your home page: post/draft/comment counts, the latest posts with status
badges, comments waiting for review, recent account activity, and quick
actions. The sidebar shows only the sections your role can use; it collapses
to icons (toggle in the header) and becomes a drawer on mobile.

## Writing posts

1. **Posts → New post.** Write the title and use the rich text editor
   (bold/italic, headings, lists, quotes).
2. In the sidebar panel, pick a **category**, toggle **tags**, choose a
   **featured image** from the media library, and optionally set a custom
   **slug** (otherwise it's generated from the title).
3. The **SEO** section holds the meta title, description, and keywords.
4. **Create draft** saves. Editors/admins then see **Publish**; published
   posts can be **Archived** (hidden from readers, restorable later).
   Publish/Archive are disabled while you have unsaved changes — save first.
5. **History** lists every saved version of the content. Editors/admins can
   **Restore** an older version; the current state is kept in history too.

Authors see and edit only their own posts and submit drafts for editors to
publish.

## Moderating comments

**Comments** opens on the Pending queue. Each row shows the comment, its post,
and author. Use **Approve**, **Spam**, or **Trash** (trash asks for
confirmation; everything is reversible — use the status filter to find spam or
trashed comments and **Restore** them).

## Media library

**Media → Upload file** accepts images (JPEG/PNG/GIF/WebP) and PDFs up to
5 MB. Click any item to preview it, edit its **alt text** (used by screen
readers) and caption, or delete it. You can only edit or delete files you
uploaded unless you're an editor or admin.

## Categories and tags (admin)

Create, rename, or delete from their pages. The Posts column shows usage;
deleting a category leaves its posts uncategorized, deleting a tag just
untags posts.

## Managing users (admin)

**Users → New user** creates an account with a role. From the row menu you can
edit details (leave the password blank to keep it), **change role** (takes
effect immediately, with confirmation), or **deactivate** — the user is logged
out instantly and can't sign in until reactivated. You can't demote or
deactivate yourself, or remove the last active administrator.

## Analytics (admin/editor)

Posts created per month, views by category, the most-viewed content, author
performance, and user/comment breakdowns.

## Tips

- Every destructive action asks for confirmation.
- Toasts confirm every save/publish/delete; red toasts explain failures
  (e.g. a slug that's already taken).
- If the app can't reach the server it shows a retry screen — your session
  is kept.

## The public website

Everything published is readable without an account at the site root: a
homepage with featured/latest articles and categories, `/articles` with
search and filters, article pages with tags, related articles, and approved
comments, plus category, tag, and search pages. Signed-in readers can comment
(comments appear after moderation). Staff reach the admin panel via the
Dashboard button in the public header.

## Previewing before publishing

In the post editor, **Preview** renders your saved draft exactly as readers
will see it — banner included so you know it isn't live. Preview never
publishes; use **Publish** in the editor when the article is ready, and
"View public page" from the posts table to open the live article.
