# Phase T3c — Assemble article_input + AI generation → article HTML

Goal: take the complete `article_input` (from T3a + T3b), call the Anthropic API with the
T2b prompts, and output the article HTML + post title for T4 (WordPress draft).

## Inputs
- Complete `article_input` per ./data-contract.md (tracks filled, `youtube.embeddable` set).
- Prompts from ../prompts/article-system.md and ../prompts/article-user.md.

## Secrets (n8n Credentials)
- `ANTHROPIC_API_KEY` in a **Header Auth** credential (header `x-api-key`) — never in the node.

## Nodes (in order)
1. **Finalize article_input** (Set / Function)
   - Ensure `meta.expected_sections` = count of `youtube.embeddable == true` (from T3b).
   - Set `meta.created_at` = current ISO timestamp.
   - Compute `post_title` = `"{expected_sections} most popular {artist} karaoke songs"`.
   - (T3b already halts when `expected_sections == 0`, so we never reach here with zero.)
2. **HTTP Request — "Anthropic generate"**
   - `POST https://api.anthropic.com/v1/messages`
   - Auth: the Anthropic Header Auth credential (`x-api-key`).
   - Headers: `anthropic-version: 2023-06-01`, `content-type: application/json`.
   - Body (JSON):
     - `model` = `claude-sonnet-4-6` (from `AI_MODEL`; **exact string, no date suffix**)
     - `max_tokens` = `4000` (article ~350–600 words + HTML; well under the timeout threshold → non-streaming OK)
     - `system` = the article-system.md system-prompt text
     - `messages` = `[{ "role": "user", "content": <article-user.md with {{ARTICLE_INPUT_JSON}} replaced by the finalized article_input JSON> }]`
     - *(optional)* `thinking` omitted — straightforward generation; add `{"type":"adaptive"}` only if quality needs it.
     - *(optional)* cache the stable `system` via `cache_control` if volume grows.
3. **Extract HTML** (Set / Function)
   - `article_html` = the first `text` block in `response.content[]`.
   - Check `response.stop_reason`:
     - `end_turn` → OK.
     - `max_tokens` → truncated: raise `max_tokens` and retry (or flag).
     - `refusal` → do NOT create a draft; flag in Telegram (T5).
4. **Output for T4**: `{ post_title, article_html, article_input }`.

## Notes / decisions
- `claude-sonnet-4-6` is exact (verified against the claude-api reference) — never append a date suffix.
- Non-streaming is fine (`max_tokens` 4000 ≪ ~16k timeout threshold).
- The AI returns HTML only (no Markdown, no wrapper) per the T2b system prompt.
- `post_title` is computed deterministically — avoids parsing the H1 out of the HTML.
- **JSON injection:** `article_input` must be JSON-stringified when replacing `{{ARTICLE_INPUT_JSON}}`; the outer request body must stay valid JSON (escape quotes). Don't hand-concatenate — build the body from a serialized object.
- **Untrusted input:** track/video titles come from Spotify/YouTube; they enter the prompt as data and the HTML as text. The system prompt says "use only JSON facts"; the real safety net is draft-only + human review. `youtube.title` is audit-only and never rendered.
- **WP embeds:** the emitted `<iframe>` survives the REST write only if the WP user has `unfiltered_html` — on single-site both **Editor and Administrator** have it (Editor = least privilege, preferred); on multisite only Super Admin — see ADR 020/024. Verify the video renders in the draft during T4 testing.

## Manual test steps
1. Feed a complete T3b `article_input` for `Hayley Williams` → clean HTML: H1 + 5×H2 (iframe + link) + outro + FAQ; `post_title` = "5 most popular Hayley Williams karaoke songs".
2. Feed input with `expected_sections = 3` → H1 says "3 most popular …" and exactly 3 song sections.
3. Simulate a `refusal` / non-200 → run halts, flagged, no draft.

## Acceptance criteria
- Output = `{ post_title, article_html, article_input }`; HTML valid, English, no lyrics; **song-section H2 count == `expected_sections`; total H2 count == `expected_sections + 2`** (outro + FAQ).
- `stop_reason` handled (`end_turn` / `max_tokens` / `refusal`).
- No secret in any node parameter (credential reference only).
- Ready for T4 to POST as a WordPress draft.
