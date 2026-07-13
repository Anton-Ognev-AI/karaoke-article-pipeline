# Phase T5 — Deterministic quality-check guards

Goal: validate T3c output BEFORE the WordPress write. One Code node, fully deterministic —
no extra API calls, no AI. The optional second AI pass (score 1–10) stays **deferred**:
draft-only + human review is the primary quality gate (council-confirmed, twice).

Position in the pipeline: **T3c → T5 (this) → T4a (WP draft) → T4b (Telegram)**.

## Node: "Quality guards" (Code, Run Once for All Items)
Input: `{ post_title, article_html, article_input }`.

### Hard failures → Stop And Error (no draft; ❌ via T4b error workflow)
| # | Check | Rule |
|---|---|---|
| H1 | Embed integrity | Every `youtube.com/embed/{id}` in the HTML must use an `id` from `article_input.tracks[].youtube.video_id` where `embeddable == true`. Unknown id = the AI fabricated a URL → halt. |
| H2 | Zero song sections | Numbered song H2s (`<h2>\s*\d+\.\s`) count == 0 → halt (article is not an article). |
| H3 | Non-English | Cyrillic (or other non-Latin script) characters present in the body text → halt. |

### Soft warnings → proceed, append to `quality_warnings[]` (draft created, ⚠️ in TG)
| # | Check | Rule |
|---|---|---|
| S1 | Song H2 count | Numbered H2 count != `meta.expected_sections` (per ADR 021). |
| S2 | Total H2 count | != `expected_sections + 2` (outro + FAQ missing/extra). |
| S3 | Embed count | `youtube.com/embed/` occurrences != `expected_sections`. |
| S4 | Word count | Visible text outside 300–800 words (target ~350–600). |
| S5 | H1/title match | Exactly one `<h1>`; its text == `post_title`. |
| S6 | Lyrics suspicion | `<blockquote>` present, or a quoted run > 120 chars — cheap heuristic only; the human reviewer is the real lyrics gate. |

Output: input passthrough + `quality_warnings: string[]` (empty = clean).

## Downstream contract updates
- **T4a** passes `quality_warnings` through untouched.
- **T4b** success message appends, when non-empty:
  `⚠️ Quality: {quality_warnings.join("; ")}`

## Manual test steps
1. Clean run → `quality_warnings = []`, draft created, ✅ message without ⚠️.
2. Tamper: delete one `<iframe>` from `article_html` before the node → S3 warning; draft still created and flagged.
3. Tamper: replace one embed id with `XXXXXXXXXXX` → H1 hard halt, ❌ in Telegram, no draft.
4. Tamper: inject a Cyrillic paragraph → H3 hard halt.
5. Tamper: wrap two sentences in `<blockquote>` → S6 warning only.

## Acceptance criteria
- Single Code node; zero external calls; all checks reproducible from the same input.
- Hard failures never reach WordPress; soft issues always reach the reviewer flagged.
- `quality_warnings` visible verbatim in the ✅ Telegram message.
- No secrets involved anywhere in this phase.
