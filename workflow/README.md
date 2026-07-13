# Workflow — PLACEHOLDER (Phase 3–4)

Exported n8n workflow (`karaoke-draft.json`) goes here, plus the small error-notify
workflow (`error-notify.json`, T4b).

## Pre-commit gate (MANDATORY before any export lands in the repo — ADR 023)
1. **Strip pinned data**: in n8n, remove pinned execution data from every node before export
   (pinned data embeds real API responses into the JSON).
2. **Secret scan**: grep the export for `key`, `token`, `password`, `secret`, `Bearer`,
   `client_id`, `chat_id` values — none may appear as literals.
3. **Credential check**: every node must reference credentials by **ID/name only**
   (`"credentials": {"...": {"id": "...", "name": "..."}}`) — never inline values.
4. Only after 1–3 pass may the JSON be committed. This repo is portfolio-facing — assume public.
