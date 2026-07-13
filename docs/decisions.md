# Engineering decisions (condensed ADR log)

> Condensed from the internal decision log; process- and client-specific entries are omitted. IDs kept from the original log.

| ID | Decision | Reason |
|----|----------|--------|
| 002 | MVP = single n8n workflow, **draft-only** | Lowest-complexity real automation; publish stays human |
| 004 | Text via Anthropic Messages API, `claude-sonnet-4-6` | Cost/quality balance for an MVP |
| 005 | Secrets only in n8n Credentials + local `.env` | Repo holds only `.env.example`; workflows reference credentials by ID |
| 006 | No lyrics / no verbatim copyrighted text | Licensing risk |
| 007 | Drafts announced via Telegram bot | Human review gate before any publish |
| 009 | Split integration phase into Deezer / YouTube / assemble+AI | One phase mixing 3 integrations is unsafe to review as a unit |
| 010 | Define the data contract **before** prompts and workflow | Both depend on the JSON shape — contract-first prevents drift |
| 011 | Require `embeddable` video + fallback when none | Naive search risks broken/wrong embeds in drafts |
| 013 | Article uses only JSON facts; no fabricated data-source claims | The style reference cites data we don't have; use neutral popularity framing |
| 015 | Ranking API called app-only (no user login) | App-only data needs no OAuth user flow; secrets stay in one credential |
| 016 | YouTube: `search(videoEmbeddable)` + `videos.list` verify per track; halt on zero embeddable | Cheap correctness guard vs broken embeds (~505 quota units/run) |
| 017 | YouTube API key in an n8n Query-Auth credential | Keys never sit in node parameters |
| 018 | Anthropic call non-streaming, `max_tokens` 4000, HTML out, `stop_reason` handled | One-shot generation fits a single non-streaming call |
| 019 | `post_title` computed deterministically | Avoids brittle H1 parsing |
| 020 | ~~Test WP account = Administrator for `unfiltered_html`~~ | Superseded by 024 |
| 021 | H2 contract: song-section H2s == expected; total = +2 (outro+FAQ) | Prior literal rule contradicted the prompt structure — would always fail |
| 022 | Minimal Telegram notify pulled forward (before quality polish) | Every mid-pipeline halt was invisible until the notify phase existed |
| 023 | Pre-commit gate for `workflow/*.json`: strip pinned data + secret-pattern grep + credential-ID-only check | Committed exports are the one unverified secrets surface in an n8n repo |
| 024 | WP account = **Editor** on single-site (has `unfiltered_html`; least privilege) | Fact-check corrected 020 — Administrator isn't required on single-site |
| 025 | Guards split: hard halts (fabricated embed id, zero sections, non-EN) vs soft warnings (counts, word range, lyrics heuristic) | Broken content must not become a draft; imperfect-but-reviewable should, flagged |
| 026 | Second AI quality pass **deferred**; human review = primary gate | Don't overinvest in automated QA while a human is in the loop |
| 027 | Ranking source: **Deezer** replaces Spotify (`spotify` → `source` in the contract) | Live test: Spotify Web API returns 403 for new free-account apps; Deezer is keyless |
| 029 | Trigger = webhook (`GET /webhook/karaoke-draft?artist=...`) | Enables a remote build-test loop; a Form trigger can be added for handover |
| 030 | Deezer `limit=10` + dedupe by cleaned title, keep top-5 unique | Prevents duplicate sections ("Song" vs "Song (Acoustic)") |
| 031 | Halt mechanic = Code-node `throw` (not IF+StopAndError) | Identical semantics, simpler graph, fewer schema risks |
