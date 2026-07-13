# Phase T3b — YouTube: karaoke video per track

Goal: for each track in the T3a `article_input`, find ONE embeddable karaoke video and
fill `youtube.{video_id,url,embeddable,title}` (see ./data-contract.md). Then set
`meta.expected_sections` = number of tracks with `embeddable=true`.

## Secrets (n8n Credentials)
- `YOUTUBE_API_KEY` stored in a **Query Auth** credential (param `key`) — never in node params.

## Per-track flow (iterate `tracks[]`)
1. **HTTP Request — "YouTube search"**
   - `GET https://www.googleapis.com/youtube/v3/search`
   - Query: `part=snippet`, `q = "{title} {artist} karaoke"`, `type=video`,
     `videoEmbeddable=true`, `videoSyndicated=true`, `maxResults=3`,
     `safeSearch=moderate`, `relevanceLanguage=en`, `regionCode={market}`
   - Cost: 100 quota units per call.
2. **HTTP Request — "YouTube verify"** (one call, all candidate ids)
   - `GET https://www.googleapis.com/youtube/v3/videos`
   - Query: `part=status,snippet,contentDetails`, `id={id1,id2,id3}`
   - Cost: 1 unit.
3. **Pick best valid candidate** (Function / Set):
   - Valid = `status.embeddable == true` AND `status.privacyStatus == "public"` AND `status.uploadStatus == "processed"`.
   - Reject if `snippet.title` matches (case-insens.) `cover|live|reaction|remix` and NOT `karaoke`.
   - Among valid, soft-prefer a known karaoke channel (optional tiebreaker): Sing King, KaraFun, ZZang KARAOKE, Karaoke Version, Singa. Otherwise take the first valid.
   - Fill: `video_id`, `url = https://www.youtube.com/watch?v={video_id}`, `embeddable=true`, `title = snippet.title`.
   - If none valid → leave `video_id=null`, `url=null`, `embeddable=false`, `title=null`.

## n8n item mechanics (so the builder doesn't invent the merge)
1. **Split Out** node on `tracks[]` → one n8n item per track (keep `artist` on each item for the search query).
2. Per item: `YouTube search` → `YouTube verify` → `Pick best valid` (the chain above) — n8n runs HTTP Request nodes once per item automatically.
3. **Code node (Run Once for All Items)** — rebuild the single `article_input`: collect all items back into `tracks[]` (rank order), attach the root fields (`artist`, `market`, `generated_for`, `meta`), and compute `meta.expected_sections`. (n8n's Aggregate node can collect items, but the Code node does collect+reshape+count in one step.)
- Halt mechanic (here and pipeline-wide): **IF node → Stop And Error** branch with a descriptive message — the Error Workflow (T4b) picks it up and notifies Telegram.

## Aggregate (after all tracks)
- `meta.expected_sections` = count of tracks with `youtube.embeddable == true`.
- `expected_sections == 0` → **halt** + flag "no karaoke videos found" (T5). No draft.
- `0 < expected_sections < 5` → proceed; flag the shortfall in the Telegram message (T5).

## Edge cases / decisions
- Quota exceeded (HTTP 403 `quotaExceeded`) → halt + flag; do not emit a partial article.
- Region-blocked / age-restricted videos may slip past `embeddable` → residual risk, caught by the human draft review.
- ~505 quota units per run (5 × 100 search + 5 × 1 verify); default 10,000/day ≈ 19 runs/day. Fine for MVP.

## Manual test steps
1. Feed T3a output for `Hayley Williams` → each track gets an embeddable karaoke video; `expected_sections = 5`.
2. Include an obscure track with no karaoke version → that track `embeddable=false`, excluded; `expected_sections` drops accordingly.
3. Temporarily use an invalid/exhausted key → graceful halt, no partial draft.

## Acceptance criteria
- Every track is either filled with a verified embeddable karaoke video OR marked `embeddable=false` and excluded.
- `meta.expected_sections` equals the count of embeddable tracks; `0` → halt.
- No secret in any node parameter (credential reference only).
- Output = complete `article_input` ready for T3c (AI generation).
