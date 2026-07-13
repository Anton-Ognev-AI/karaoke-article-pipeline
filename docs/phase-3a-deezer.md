# Phase T3a — Deezer: artist → top-5 tracks

Goal: from an artist name, produce the `tracks[]` (source part) + `artist` of
`article_input` (see ./data-contract.md). YouTube fields stay `null` here — filled in T3b.

> Replaces the Spotify variant (`phase-3a-spotify.md`, superseded — ADR 027): Spotify Web API
> now requires a Premium subscription for new apps (verified live: 403 "Active premium
> subscription required"). Deezer needs **no key, no registration, no credential**.

## Secrets
- **None.** Deezer's public API is keyless. (One credential fewer in n8n.)

## Nodes (in order)
1. **Trigger** — Manual Trigger, or Form Trigger with one field `artist` (string).
2. **HTTP Request — "Deezer search artist"**
   - `GET https://api.deezer.com/search/artist`
   - Query: `q = {{artist}}`, `limit = 1`. No auth.
   - `data[]` empty → **IF → Stop And Error** "artist not found: {{artist}}" (Error Workflow notifies).
3. **Set — "artistId + name"**
   - `artistId = data[0].id`
   - `artistName = data[0].name` (canonical spelling → becomes `article_input.artist`)
4. **HTTP Request — "Deezer top tracks"**
   - `GET https://api.deezer.com/artist/{{artistId}}/top`
   - Query: `limit = 5`.
   - ⚠️ **Verified live 2026-07-01: the response order is NOT strictly by `rank`** — sort
     explicitly in the next step; never trust the API order.
5. **Build "tracks[]"** (Set / item-mapping) — **first sort by `track.rank` desc**, then for `rank = 1..5`:
   - `rank`
   - `title` = cleaned track title (see Title cleaning)
   - `source.platform = "deezer"`
   - `source.track_id = track.id`
   - `source.popularity = track.rank` (Deezer popularity score, large integer)
   - `source.url = track.link`
   - `youtube = { video_id: null, url: null, embeddable: false, title: null }` (placeholder for T3b)
   Object root: `artist = artistName`, `market = "US"` (hardcoded in the Set node — used only by
   YouTube `regionCode` in T3b), `generated_for = {{trigger.artist}}`,
   `meta.lang = "en"`, `meta.expected_sections` = (set after T3b), `meta.site_name/cta_url = null`,
   `meta.created_at = null` (T3c sets it — single writer).

## Title cleaning (spec, applied to `track.title`, case-insensitive)
Strip trailing / parenthetical variants:
- `- Remaster(ed)…`, `- YYYY Remaster`, `- Radio Edit`, `- Live`, `- Mono/Stereo`
- `(feat. …)`, `(with …)`
- `(Acoustic)`, `- Acoustic`, `(Live)` — verified live: Deezer top returned "Simmer (Acoustic)";
  the karaoke YouTube search needs the canonical title "Simmer".
- Deezer also exposes `title_short`, which often already drops these; prefer `title_short`
  when present, then apply the strip rules.
Keep the core title. Be conservative — if unsure, leave as-is.

## Edge cases / decisions
- Artist not found → halt + flag (no draft).
- Fewer than 5 top tracks → take what's available; `expected_sections` adjusts downstream.
- Rate limit: 50 requests / 5 s per IP — irrelevant at manual volume.
- No token handling at all (keyless API).

## Manual test steps
1. artist = `Hayley Williams` → 5 tracks, sorted by `source.popularity` DESC (the node's sort, not API order), titles cleaned (e.g. "Simmer (Acoustic)" → "Simmer"), each with `source.url`; `artist = "Hayley Williams"`.
2. artist = `asdfqwer nonexistent` → Stop And Error "artist not found", nothing downstream.
3. artist = `Queen` → titles like `Bohemian Rhapsody` without `- Remastered 2011`.

## Acceptance criteria
- Valid artist → partial `article_input` per the contract, `tracks[]` length ≤ 5, `youtube.*` null.
- No credential used anywhere (keyless).
- Not-found and <5-track cases handled without breaking the run.
- Output ready for T3b to fill `youtube.*`.
