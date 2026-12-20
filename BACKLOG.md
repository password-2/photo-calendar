# Backlog

v1 (tag `v1-2027`, build "17:00 v1.1") made the 2027 calendar in Dec 2026.
Review this around March 2027; next calendar (2028) is due Dec 2027.
See README.md for how the app works and the v1 decisions.

## 0. Feedback from making the 2027 calendar

Technical notes only (this repo is public):

-

## 1. Never checked in v1

- Mac Safari: side-by-side colour check of an export against the original in
  Preview (skin, sky); drag-in from Photos and Finder; trackpad pinch and wheel
  zoom; sequential downloads.
- One full 13-page export with a real photo on every page (only the cover plus
  a few months were exported in testing).
- 48 MP (HEIF Max) photos: the test was dropped; 24 MP works. The `<img>` decode
  fallback exists if Safari refuses a big photo, but it's untested on a device.

## 2. High value

- **Backup / restore.** The project lives only in one browser's IndexedDB, and
  Safari wipes site data after 7 days unused (unless on the Home Screen). Export
  the project (layout JSON + originals, e.g. a zip) and import it back; would
  also let the phone and the Mac share a project.
- **Copy layout to all pages** (or to chosen pages), keeping each page's photos.
- **Bigger editing area on the phone**: the page has a 20% margin on each side,
  so it's small; maybe a smaller margin on narrow screens or a full-screen edit mode.
- **Frame order**: bring to front / send to back for overlapping frames.
- **Pinch-scale snapping** in Frame mode (move and resize snap; pinch doesn't).

## 3. Smaller tidy-ups

- The tray's x (remove) sits close to where a drag starts; maybe long-press to remove.
- Toasts sit over the middle of the page; move them clear of the work area.
- Show the gutter in the page-strip minis.
- Option for an outer margin at the trim (gutter is between photos only).
- A "fill grid" quick action (one frame per grid cell, photos reflowed), now
  that the presets are gone.
- The tray: show which pages each photo is on; sort or filter it.
- Preview mode with the overflow hidden (original nice-to-have N6).
- Rotate 90 degrees (N5). Mac zip download (N2).

## 4. v2 (parked in the original brief)

- Service profiles (aspect, px, page count) so other printers work.
- Reusable year to year; projects saved as files; git.
- Server-hosted version (e.g. FastAPI + HTMX) for several users on a local network.
- Automatic WhatsApp-to-original matching by perceptual hash.
- Text and date captions per photo; pulling straight from the shared album.
