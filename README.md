# Karaoke Article Pipeline

> n8n + Claude pipeline: an artist name in → a quality-gated WordPress **draft** out, announced to Telegram for human review. Draft-only by design — a human approves everything before publish.

Built as a real client MVP and live-tested end-to-end (5/5 video embeds survived, draft status verified, error path exercised).

## The problem

Content sites want a steady stream of "top karaoke songs" articles. Writing them by hand is slow; naive AI generation is worse — it fabricates facts, embeds broken or non-embeddable videos, and publishes junk unreviewed. The pipeline has to be fast **and** provably safe to hand to an editor.

## What it does

```
artist name (webhook)
   │
   ▼
Deezer top tracks ──────── keyless API · limit 10 → dedupe by cleaned title → top 5
   │
   ▼
YouTube karaoke video ──── search(videoEmbeddable) + videos.list VERIFY per track
   │                        (halt if zero embeddable — no broken embeds in drafts)
   ▼
Claude article ──────────── strict constraints: only supplied JSON facts,
   │                        English HTML, no lyrics, fixed section structure
   ▼
Quality guards ──────────── HARD halts: fabricated embed IDs · zero sections · non-EN
   │                        SOFT warnings: section counts · word range · lyrics heuristic
   ▼
WordPress draft ─────────── POST /wp/v2/posts status=draft, then VERIFY the response
   │                        (status still draft? all embeds survived KSES?)
   ▼
Telegram notification ───── human review gate; a separate error workflow
                            reports every failure with workflow/node/error details
```

## Quality guards — the interesting part

- **Draft-only, enforced twice:** the request sends `status=draft`, and a verification node re-checks the API response — a wrong status halts the run.
- **No fabricated embeds:** every YouTube ID in the article is checked against the IDs actually supplied; embed survival is re-counted after WordPress saves the post.
- **Hard/soft split:** broken content (fake embed IDs, empty sections, wrong language) must never become a draft; imperfect-but-reviewable content should — flagged with warnings in the Telegram message.
- **Error path is a first-class workflow:** any node failure triggers a second n8n workflow that reports workflow, node, and error to Telegram.

## Stack

n8n (self-hosted on Railway) · Deezer API (keyless) · YouTube Data API v3 · Anthropic Messages API (`claude-sonnet-4-6`) · WordPress REST API (Application Passwords) · Telegram Bot API

## Setup

```bash
# 1. Keys & where to get them — documented inline:
cp .env.example .env
#    Fill values in n8n Credentials (mapping documented inside .env.example);
#    the repo never holds secrets — workflows reference credentials by ID only.

# 2. Import both workflows into n8n:
#    workflow/karaoke-draft.json  +  workflow/error-notify.json
#    (set your Telegram chat id and WP base URL placeholders)

# 3. Run:
#    GET /webhook/karaoke-draft?artist=Hayley%20Williams
#    → review the draft in WP, get the summary in Telegram
```

## Repo guide

- [`workflow/`](workflow/) — the n8n exports + the pre-commit secret-gate rules for them
- [`docs/data-contract.md`](docs/data-contract.md) — the JSON contract every stage honors
- [`docs/phase-*.md`](docs/) — per-phase specs with manual test plans and acceptance criteria
- [`docs/decisions.md`](docs/decisions.md) — condensed engineering decision log (ADRs)
- [`prompts/`](prompts/) — the system/user prompts and their constraints
- [`samples/`](samples/) — a real generated article + the voice reference it calibrates against

## Engineering notes

- **Testing is manual-by-design** for an n8n MVP: each phase doc carries a test plan and acceptance criteria; the whole pipeline was live-verified end-to-end. A human review gate is the primary QA (a second AI quality pass was considered and deliberately deferred — see decisions.md).
- **Costs measured on real runs:** ≈ $0.04–0.05 per article (Sonnet), YouTube quota ≈ 505 units/run.
- **API pragmatism:** the ranking source pivoted from Spotify to keyless Deezer after Spotify's API started requiring Premium for new apps — documented in decisions.md, contract updated (`spotify` → `source`).

## License

[MIT](LICENSE) © 2026 Anton Ognev
