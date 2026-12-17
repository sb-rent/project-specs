# Proposal

## Why

`tg-parser` already fetches raw Telegram posts but does not turn them into rental listings or keep their media. SB Rent needs structured offers from `@bolgariarenda` (Sunny Beach rentals), including photos and videos, so we can later feed the catalog without manual copy-paste. Starting with the single latest post keeps the first slice small and verifiable.

## What Changes

- Add a rental-listing extractor for posts from `@bolgariarenda`
- In v1, fetch and process **only the latest post** from `@bolgariarenda` (plus sibling messages in the same media album/group when the latest message belongs to one)
- Produce a structured listing record (price, rooms, contacts, location cues, description, source message ids) from that post’s free text
- Download and save **photos and videos** attached to that post/album to local disk, and reference their paths on the listing record
- Expose this via CLI listings mode (default: latest post only)
- Skip with an explicit result when the latest post is not a rental listing
- Keep existing raw `ParsedPost` fetch path working unchanged

## Capabilities

### New Capabilities
- `telegram-rental-extraction`: Extract structured rental listing data (including local media files) from Telegram posts, starting with the `@bolgariarenda` source rules

### Modified Capabilities
- (none — no main specs exist yet)

## Impact

- **Code**: `tg-parser` (`models`, extractor module(s), media download helper, CLI flags/output layout)
- **Disk**: local output directory for listing JSON + downloaded photo/video files
- **Config**: channel `@bolgariarenda`; no new secrets beyond existing Telethon credentials
- **Out of scope**: bulk/history parsing beyond the latest post, pushing listings into `SB-rent-be`, scheduling/cron, multi-channel extractors beyond `@bolgariarenda`
- **Assumption**: `@bolgariarenda` is a Telethon entity username (group or channel); the logged-in session must be able to read its history and download media
