# telegram-rental-extraction Specification

## Purpose

Turns Telegram posts from rental sources into structured listing records with saved media files that operators can inspect and that later pipelines can ingest without re-reading free text or re-downloading attachments.

## Requirements

### Requirement: Extract the latest Bolgariarenda listing
The system SHALL extract a structured rental listing from the latest Telegram post sourced from `@bolgariarenda`. When that post belongs to a media album/group, the system SHALL treat the album’s caption/text and media as one listing unit.

#### Scenario: Latest listing post yields a structured record
- **GIVEN** the latest post from `@bolgariarenda` describes a rental offer
- **WHEN** the Bolgariarenda listings mode runs
- **THEN** the system produces one listing record that includes the source message id(s), source channel username `@bolgariarenda`, the original post text, and any fields successfully parsed from the text

#### Scenario: Latest post is not a listing
- **GIVEN** the latest post from `@bolgariarenda` is not a rental listing
- **WHEN** the Bolgariarenda listings mode runs
- **THEN** the system MUST NOT write a listing record for that post
- **AND** the system reports that the post was skipped as non-listing

### Requirement: Parsed listing fields
When a post is accepted as a listing, the system SHALL populate a listing record with: source message id(s), source `@bolgariarenda`, posted timestamp when available, raw text, local paths of saved media files, and best-effort parsed values for price amount and currency, room count, contact phone or Telegram handle, and a short location or complex cue when those values appear in the text.

#### Scenario: Price and rooms present in text
- **GIVEN** a listing post whose text includes a price with currency and a room count
- **WHEN** the extractor parses the post
- **THEN** the listing record includes those price, currency, and room values

#### Scenario: Missing optional fields stay empty
- **GIVEN** a listing post that omits contact or location details
- **WHEN** the extractor parses the post
- **THEN** the listing record is still produced
- **AND** the missing optional text fields are empty or null rather than invented

### Requirement: Save listing photos and videos
When a listing is extracted, the system SHALL download photo and video attachments from that post (and from other messages in the same media album/group, when applicable) to a local output directory and include those file paths on the listing record.

#### Scenario: Photos and videos are saved
- **GIVEN** the latest listing post (or its album) includes photos and videos
- **WHEN** listings mode completes successfully
- **THEN** each photo and video file is stored under the listing’s local output directory
- **AND** the listing record lists the local paths for those files

#### Scenario: Listing without media still succeeds
- **GIVEN** the latest listing post has text but no photo or video attachments
- **WHEN** listings mode completes successfully
- **THEN** the listing record is still produced
- **AND** its media path list is empty

### Requirement: Operator can export the latest Bolgariarenda listing
The system SHALL provide a CLI listings mode that fetches the latest post from `@bolgariarenda`, extracts a listing when applicable, saves media, and writes the listing record to a JSON file.

#### Scenario: Export latest listing JSON with media
- **WHEN** an operator runs the CLI against `@bolgariarenda` in listings mode with an output path
- **THEN** the system processes only the latest post (plus album siblings when needed)
- **AND** if extraction succeeds, writes one listing JSON record that references the saved media paths
- **AND** skipped non-listing posts do not produce a listing JSON record

### Requirement: Raw fetch remains available
The system SHALL continue to support fetching raw normalized Telegram posts without requiring listing extraction or media download.

#### Scenario: Raw posts mode unchanged
- **WHEN** an operator runs the existing raw fetch path for a channel
- **THEN** the system still produces the current raw post output shape
- **AND** listing extraction and media download are not required for that path to succeed
