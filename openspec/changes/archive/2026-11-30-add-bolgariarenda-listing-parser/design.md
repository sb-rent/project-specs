# Design

## Context

See proposal.md for motivation. Today `tg-parser` only maps Telethon messages → `ParsedPost` (text, media flags, urls) and does not download files. `@bolgariarenda` is a Sunny Beach rental community entity (group/chat with a public username); Telethon can read it and download media when the session has access. v1 is deliberately one post: the latest message (expanding to album siblings via `grouped_id` when present).

## Goals / Non-Goals

**Goals:**
- Parse the latest `@bolgariarenda` post into a `ParsedListing`
- Download and persist that post’s photos and videos locally
- Keep raw fetch CLI working without media download
- Keep Bolgariarenda rules isolatable for later channels / bulk fetch

**Non-Goals:**
- Bulk/history parsing beyond the latest post
- Persist to `SB-rent-be` / PostgreSQL
- Scheduler / daemon
- Generic NLP / LLM extraction
- Other media types (voice, stickers, documents that are not video) beyond photo/video

## Decisions

### 1. Pipeline: fetch latest → resolve album → extract text → download media → write artifacts
- **Choice:** Fetch `limit=1` from `@bolgariarenda`. If the message has `grouped_id`, fetch sibling album messages and merge caption/text + all photo/video parts into one unit. Run Bolgariarenda text extractor; if accepted, download media, then write JSON + files.
- **Why:** Matches “start with one post” while not dropping multi-photo albums that Telegram splits across messages.
- **Alternatives:** Only the single message’s own media (loses album photos); always fetch N posts (out of v1 scope).

### 2. Media storage layout
- **Choice:** Write under something like `output/bolgariarenda/<primary_message_id>/` with files `photo_001.jpg`, `video_001.mp4`, … plus `listing.json` (or CLI `--output` directory as the root for that run).
- **Why:** One folder per listing; easy to inspect; paths embed cleanly in JSON.
- **Alternatives:** Flat directory with hashed names (harder to browse).

### 3. Download via Telethon on the original Message objects
- **Choice:** Keep Telethon `Message` handles (or re-fetch by id) available through the download step; do not try to download from `ParsedPost` alone. Text extraction still consumes normalized text/metadata.
- **Why:** Telethon needs the message/media object to `download_media`.
- **Alternatives:** Separate HTTP CDN URLs (fragile / auth).

### 4. Extractor module stays text-focused
- **Choice:** `extractors/bolgariarenda.py` returns listing fields or skip; a separate media helper saves files and returns paths attached onto the listing record.
- **Why:** Text rules stay testable with fixtures; download stays integration-tested lightly.
- **Alternatives:** One mega-function (harder unit tests).

### 5. Calibrate from the latest real post
- **Choice:** First implementation task fetches the latest post (+ album), saves text and media as fixtures, then encodes patterns as tests.
- **Why:** Public previews don’t show bodies; one real post is enough to bootstrap v1.
- **Alternatives:** Guess patterns from other channels (fragile).

### 6. CLI listings mode defaults to latest-only
- **Choice:** `--listings` implies `@bolgariarenda` (or `--channel`) and processes the latest post only in v1. Raw mode without `--listings` unchanged (including its existing `--limit` behavior).
- **Why:** Matches agreed scope; avoids accidental bulk downloads.
- **Alternatives:** Reuse `--limit` for listings now (deferred until bulk is in scope).

### 7. Listing model fields
- **Choice:** Required: `message_id` (primary), optional `message_ids` for album parts, `source` (`@bolgariarenda`), `posted_at`, `raw_text`, `media_paths` (list). Optional text fields: price/currency, rooms, contacts, location cue.
- **Why:** Enough for catalog later without mapping to BE Property yet.

## Risks / Trade-offs

- **[Risk] Latest post is chat noise** → Mitigation: clear skip result; operator re-runs later when a listing is newest.
- **[Risk] Large videos / slow download** → Mitigation: save under listing dir; surface Telethon errors; no parallel bulk in v1.
- **[Risk] Album caption on a non-latest sibling** → Mitigation: when resolving `grouped_id`, prefer the sibling that has text/caption if the latest message’s text is empty.
- **[Risk] Session cannot access group/media** → Mitigation: document membership; fail with a clear error.
- **[Trade-off] Regex heuristics over ML** → Lower accuracy; simpler ops.

## Migration Plan

- No data migration. Ship CLI listings mode.
- Operators: session must read `@bolgariarenda`, then run listings export once.
- Rollback: use raw path / prior package version; delete local output folders if needed.

## Open Questions

- Exact text templates on the latest post (answered during fixture capture).
- Preferred CLI flag names / whether `--output` is a directory vs a JSON file path (decide during CLI task; default to output directory containing `listing.json` + media).
