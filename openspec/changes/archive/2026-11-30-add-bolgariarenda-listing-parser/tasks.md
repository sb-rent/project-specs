# Tasks

## 1. Latest-post fixture and model

- [x] 1.1 Fetch the latest `@bolgariarenda` post (resolve album siblings via `grouped_id` if present), save text fixtures and note media types under `tg-parser` (e.g. `tests/fixtures/bolgariarenda/`); verify the fixture set includes the captured text and documents whether photos/videos were present
- [x] 1.2 Add a `ParsedListing` (or equivalent) model with source ids, raw text, optional parsed fields, and `media_paths`; verify JSON serialization uses null/empty for missing optionals and an empty list when there is no media

## 2. Text extractor and media download

- [x] 2.1 Implement Bolgariarenda listing detection + field extraction from the fixture text; verify unit tests accept the fixture listing fields when present and skip clearly non-listing sample text
- [x] 2.2 Implement photo/video download for a Telethon message (and album siblings), writing files under `output/bolgariarenda/<message_id>/` (or the chosen run output dir); verify a dry-run/integration against the latest post (or a recorded message) creates files on disk and returns their paths
- [x] 2.3 Compose extract + download into one listings flow that attaches `media_paths` onto the listing or returns skip without writing media; verify skip path creates no listing JSON and listing path includes media paths when files exist

## 3. CLI listings mode (latest only)

- [x] 3.1 Add CLI `--listings` that targets `@bolgariarenda` (channel flag/env), processes only the latest post (+ album), writes `listing.json` and media under the output directory; verify help text and a successful run produce JSON + saved photo/video files when the latest post has them
- [x] 3.2 Confirm raw fetch path without `--listings` still writes the existing raw post JSON shape and does not require media download; verify with a short CLI run or unit test of that path
- [x] 3.3 Update README with the latest-post listings example, membership note, and that photos/videos are saved locally; verify the documented command matches the CLI

## Workflow follow-up

- Archive the change after apply and review so `telegram-rental-extraction` lands in main specs.
