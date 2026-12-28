# Changelog

All notable changes to this add-on are documented here. Entries for upstream
version bumps are added automatically by the `sync-upstream` workflow.

<!-- next-entry -->

## 1.9.1

- Bump shelfmark to [v1.9.1](https://github.com/calibrain/shelfmark/releases/tag/v1.9.1) (upstream release of 2026-12-24).
  See the upstream release notes for details.

## 1.8.0

- Bump shelfmark to [v1.8.0](https://github.com/calibrain/shelfmark/releases/tag/v1.8.0) (upstream release of 2026-12-01).
  See the upstream release notes for details.

## 1.7.2

- Bump shelfmark to [v1.7.2](https://github.com/calibrain/shelfmark/releases/tag/v1.7.2) (upstream release of 2026-11-26).
  See the upstream release notes for details.

## 1.7.0.1

- Home Assistant Ingress: open Shelfmark from the Home Assistant sidebar,
  also remotely (Nabu Casa or your own HTTPS access to Home Assistant).
- The app now listens on 127.0.0.1 only; nginx serves both Ingress (8099)
  and the direct port 8084, adding the Ingress URL prefix automatically.

## 1.7.0

- Initial release of the add-on, based on Shelfmark
  [v1.7.0](https://github.com/calibrain/shelfmark/releases/tag/v1.7.0)
  (standard image).
- Downloads go to `/media/calibre/ingest` by default, so Calibre-Web Automated
  imports them automatically.
- Optional Library Check against the Calibre `metadata.db`.
- Network mode `direct` or `tor`.
- Configurable PUID, PGID, timezone, log level and extra environment variables.
