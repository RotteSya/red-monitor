# Changelog

This project follows Keep a Changelog and Semantic Versioning.

## [Unreleased]

## [2.0.1] - 2026-12-23

### Changed

- The content script now scans notes incrementally instead of rescanning the whole page on every DOM change, which cuts its main-thread time by one to two orders of magnitude.
- The leaderboard refreshes at most every 250ms and only when its rows change.
- While cards keep streaming in, new badges and copy buttons can appear up to about 200ms later.

## [2.0.0] - 2026-05-30

### Changed

- Re-scoped the project to a Xiaohongshu-only Manifest V3 extension.
- Kept the loadable package focused on heat badges, page leaderboard, Markdown copy, i18n, and popup settings.

### Removed

- Removed unused non-Xiaohongshu runtime trees, historical docs, and marketing assets.
