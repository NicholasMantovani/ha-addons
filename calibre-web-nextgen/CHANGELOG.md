# Changelog

All notable changes to this add-on are documented here. Entries for upstream
version bumps are added automatically by the `sync-upstream` workflow.

<!-- next-entry -->

## 4.1.110

- Bump Calibre-Web-NextGen to [v4.1.110](https://github.com/new-usemame/Calibre-Web-NextGen/releases/tag/v4.1.110) (upstream release of 2026-12-28).
  See the upstream release notes for details.

## 4.1.90

- Bump Calibre-Web-NextGen to [v4.1.90](https://github.com/new-usemame/Calibre-Web-NextGen/releases/tag/v4.1.90) (upstream release of 2026-12-21).
  See the upstream release notes for details.

## 4.1.84

- Bump Calibre-Web-NextGen to [v4.1.84](https://github.com/new-usemame/Calibre-Web-NextGen/releases/tag/v4.1.84) (upstream release of 2026-12-13).
  See the upstream release notes for details.

## 4.1.78

- Bump Calibre-Web-NextGen to [v4.1.78](https://github.com/new-usemame/Calibre-Web-NextGen/releases/tag/v4.1.78) (upstream release of 2026-12-07).
  See the upstream release notes for details.

## 4.1.76

- Initial release of the add-on, based on Calibre-Web NextGen
  [v4.1.76](https://github.com/new-usemame/Calibre-Web-NextGen/releases/tag/v4.1.76).
- Same setup as the Calibre-Web Automated add-on: library and ingest paths in
  `/share` or `/media` (bind-mounted, inotify-friendly), config persisted in
  the add-on data, PUID / PGID / timezone / extra environment variables.
- Home Assistant Ingress (also remotely) plus direct port 8083 for LAN, OPDS
  and Kobo Sync.
- Uses the upstream health check, which also covers the library database and
  the ingest and metadata services.
