# Phase T4a — WordPress: create DRAFT + verify

Goal: take `{ post_title, article_html, article_input }` from T3c, create a WordPress
**draft** via REST, and verify BOTH invariants: `status == "draft"` AND the embeds survived.

## Secrets (n8n Credentials)
- **Basic Auth** credential: `WP_USERNAME` + `WP_APP_PASSWORD` (WordPress Application Password).
- `WP_BASE_URL` — test WP over **HTTPS** (Basic auth over plain HTTP leaks the password).
- WP account role: **Editor** on single-site (has `unfiltered_html` → iframes survive; least
  privilege — Administrator not required). See ADR 020/024.

## Nodes (in order)
1. **HTTP Request — "WP create draft"**
   - `POST {WP_BASE_URL}/wp-json/wp/v2/posts`
   - Auth: the Basic Auth credential. Header: `Content-Type: application/json`.
   - Body: `{ "title": post_title, "content": article_html, "status": "draft" }`
   - Response (authenticated → `context=edit` fields): `id`, `link`, `status`, `content.raw`.
2. **Verify status** (IF node)
   - `response.status == "draft"` → continue.
   - Anything else (incl. `publish`) → **Stop And Error** "WP returned status={status}, expected draft" → Error Workflow (T4b) notifies. Never leave a non-draft standing unreported.
3. **Verify embeds** (Function/IF)
   - Count occurrences of `youtube.com/embed/` in `response.content.raw`.
   - `count == article_input.meta.expected_sections` → OK.
   - Mismatch → do NOT delete the draft; set `embed_warning = "embeds: {count}/{expected}"` and pass through — the human reviews a flagged draft (this catches KSES stripping, ADR 020).
4. **Build output for T4b**
   - `edit_url = {WP_BASE_URL}/wp-admin/post.php?post={id}&action=edit`
   - Output: `{ post_id, post_title, edit_url, link, expected_sections, embed_warning|null, quality_warnings (passthrough from T5), generated_for, artist }`.

## Edge cases
- `401` → bad/revoked Application Password → Stop And Error.
- `403 rest_cannot_create` → role lacks `publish_posts`-adjacent caps → Stop And Error.
- Site unreachable (client site is closed — we use OUR test WP) → Stop And Error.
- Draft-only guarantee is dual: we always send `status:"draft"` AND verify the response.

## Manual test steps
1. Feed a real T3c output → draft appears in WP admin with `status=draft`, title correct, 5 iframes render, nothing published on the site front.
2. Open the draft as the Editor user → videos playable in the editor preview.
3. Negative: temporarily run as an Author-role user → embeds get stripped → step 3 flags `embed_warning` (proves the check works). Switch back to Editor.
4. Negative: break the app password → run halts with a clear 401 error.

## Acceptance criteria
- Post exists with `status == "draft"` (verified from the response, not assumed).
- `youtube.com/embed/` count in `content.raw` == `expected_sections`, else `embed_warning` is set (draft kept, flagged).
- Output carries `edit_url` + `generated_for` vs `artist` for the Telegram message.
- No secret in any node parameter; HTTPS only.
