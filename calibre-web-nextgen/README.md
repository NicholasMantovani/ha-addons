# Home Assistant Add-on: Calibre-Web NextGen

![Supports aarch64](https://img.shields.io/badge/aarch64-yes-green.svg)
![Supports amd64](https://img.shields.io/badge/amd64-yes-green.svg)

[Calibre-Web NextGen][cwng] is a community continuation of Calibre-Web
Automated: same data and folders, with frequent releases and many fixes and
features on top, including:

- a redesigned interface (the classic one is still available);
- improved Kobo Sync: choose the shelves to sync, they appear as collections
  on the device; highlights, reading position and metadata updates are kept
  in sync;
- KOReader sync (position, read status, highlights);
- per-user reading status, ratings and private reviews;
- automatic ingest, conversion and OPDS, as in Calibre-Web Automated.

Books are stored in `/share` or `/media`, so they are reachable via Samba and
the Media Browser. Opens inside Home Assistant through **Ingress** (also
remotely), plus a direct LAN port for OPDS and Kobo Sync.

Use either this add-on or **Calibre-Web Automated**, not both at the same
time on the same folders.

See the **Documentation** tab for setup and Kobo instructions.

[cwng]: https://github.com/new-usemame/Calibre-Web-NextGen
