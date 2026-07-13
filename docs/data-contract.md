# Data Contract — Article Input (node → node)

> Single source of truth for the JSON shape passed between n8n nodes.
> Prompts (T2b) and the workflow (T3a–T3c) MUST both conform to this.
> Shape only — no logic here.

## Object: `article_input`

```json
{
  "artist": "string — canonical artist name as returned by the ranking source (Deezer)",
  "market": "string — ISO country, e.g. US; used only by YouTube regionCode (hardcoded US for MVP)",
  "generated_for": "string — the raw artist query the operator entered",
  "tracks": [
    {
      "rank": "number — 1..5, position in Spotify top-tracks",
      "title": "string — cleaned title (strip '- Remastered', '(feat. …)')",
      "source": {
        "platform": "string — 'deezer' (ranking source; was 'spotify', ADR 027)",
        "track_id": "string | number",
        "popularity": "number — platform popularity score (Deezer: track.rank)",
        "url": "string — track page URL on the platform"
      },
      "youtube": {
        "video_id": "string | null",
        "url": "string | null — watch URL of an embeddable version",
        "embeddable": "boolean — MUST be true to be used in the article",
        "title": "string | null — chosen video title (for audit)"
      }
    }
  ],
  "meta": {
    "lang": "en",
    "expected_sections": "number — count of tracks with embeddable=true (target 5)",
    "site_name": "string | null — client brand for the closing CTA; null = generic CTA, no link",
    "cta_url": "string | null — signup/karaoke CTA URL; null = no link",
    "created_at": "string — ISO timestamp, set by the workflow"
  }
}
```

## Rules
- `tracks` target length = 5. Only tracks with `youtube.embeddable = true` become H2 sections.
- Fewer than 5 embeddable tracks → proceed with what is valid, set `meta.expected_sections`, and flag the shortfall in the Telegram notification.
- No lyrics / no verbatim copyrighted text anywhere in the contract or the article.
- The AI prompt receives this object as-is; the article's **song-section** H2 count MUST equal
  `meta.expected_sections`. Total H2 count = `expected_sections + 2` (outro + FAQ per the
  Singa-reference structure in `../prompts/article-system.md`).
- `meta.expected_sections == 0` → **halt the run, no draft** (enforced in T3b, holds pipeline-wide).

## YouTube selection (requirement for T3b)
- Search query: `"{track.title} {artist} karaoke"`.
- Require `videoEmbeddable=true` in the search, then verify `status.embeddable == true` on the chosen video.
- If no embeddable result: set `youtube.video_id = null`, `embeddable = false`, exclude the track from sections.
