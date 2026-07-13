# Phase T4b — Minimal Telegram notify (success + errors)

Goal: make EVERY run outcome visible in Telegram — pulled forward from T5 by council
consensus (3/5 advisors): until this exists, every halt in T3a–T3c dies silently.
Scope is minimal: one success message + one error workflow. Quality-check polish stays in T5.

## Secrets (n8n Credentials)
- n8n **Telegram** credential: `TELEGRAM_BOT_TOKEN`. `TELEGRAM_CHAT_ID` as node parameter
  (a chat id is an address, not a secret — but never commit the token).

## Part 1 — Success message (last node of the main workflow)
- **Telegram node** (sendMessage) after T4a, chat = `TELEGRAM_CHAT_ID`:

  ```
  ✅ Draft ready: {post_title}
  Artist query: "{generated_for}" → matched: "{artist}"   ← catches wrong-artist Spotify matches
  Sections: {expected_sections}/5{embed_warning ? " ⚠️ " + embed_warning : ""}
  {quality_warnings.length ? "⚠️ Quality: " + quality_warnings.join("; ") : ""}
  Review & publish: {edit_url}
  ```
- The `generated_for → artist` line is a review aid (Failure Critic): a wrong match is visible
  before anyone opens the draft.

## Part 2 — Error workflow (separate tiny workflow)
- New workflow `error-notify`: **Error Trigger** node → **Telegram** node.
- Set it as the **Error Workflow** of the main workflow (workflow settings) — it fires on any
  `Stop And Error` / node failure in T3a–T4a.
- Message: `❌ Karaoke run failed\nNode: {execution.lastNodeExecuted}\nError: {execution.error.message}\nRun: {execution.url}`.
- Export as `workflow/error-notify.json` (pre-commit gate applies — ADR 023).

## Manual test steps
1. Successful run → TG message arrives; `edit_url` opens the draft in WP admin.
2. Run with a 3-embeddable artist → message shows `3/5` + shortfall context.
3. Force "artist not found" (T3a test 2) → error workflow fires with node + reason.
4. Force a YouTube quota error (invalid key) → error workflow fires.

## Acceptance criteria
- Every run ends in exactly one Telegram message: ✅ with edit link, or ❌ with node + reason.
- Success message shows `generated_for` vs `artist` and the sections count.
- Bot token only in the n8n credential; chat id not committed anywhere as part of a secret pair.
