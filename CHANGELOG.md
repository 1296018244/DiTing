# Changelog

All notable changes to this project will be documented in this file.

The format is inspired by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Historical changes before this file was introduced are not backfilled; entries below start on 2026-04-23.

## [Unreleased]

## [2026-04-23]

### Added

- Q&A now supports multimodal turns with pasted/uploaded images, preview before sending, attachment persistence, and history display.
- Windows desktop startup now goes through `scripts/start_desktop.py`, and `scripts/StartSilent.vbs` / `scripts/Start.bat` can auto-check and install the desktop tray dependency on first launch.
- Added regression coverage for desktop startup, Q&A attachments, multimodal message building, and multipart request parsing.

### Changed

- Q&A answers now prioritize transcript, images, and conversation context together; when the transcript is incomplete, the assistant can supplement with image content, common sense, and general knowledge while explicitly distinguishing supplemental information from video-derived content.
- Preferred LLM model selection is now remembered across Q&A, AI Notes, and AI Summary, so users do not need to reselect the model every time they switch views.
- Windows desktop usage is now centered on double-click startup (`scripts/StartSilent.vbs`) with `scripts/Start.bat` as the visible troubleshooting entry.

### Fixed

- Fixed a backend multipart parsing bug where pasted/uploaded images could be filtered out before reaching the model because the runtime upload type came from Starlette rather than FastAPI.
- Q&A now correctly enforces the 4-image limit while still recognizing valid image uploads and pasted screenshots.
