# photo-calendar

Lays out a 13-page photo calendar (cover + 12 months) and exports one JPEG per
page for upload to a print service. Single self-contained `index.html`
(inline CSS/JS, no dependencies, no build), hosted on GitHub Pages:

https://password-2.github.io/photo-calendar/

Photos never leave the device. Everything is client-side; work autosaves to
IndexedDB on the device you use (no sync between phone and Mac).

## Using it

- **+ Photo** (bottom left, pick several) fills the tray. Tap a tray photo to put it in the
  selected frame, or drag it up onto the page (onto a photo = swap, onto empty
  space = new frame filling that grid cell).
- **Sort** (by the tray) switches the tray between the order added and date taken
  (EXIF DateTimeOriginal from JPEG or HEIC, oldest first, a yy-Mmm divider per month,
  undated photos last). Photos added before this build get their dates read on next open.
- **Photo** mode: drag to pan, pinch / wheel / trackpad to zoom. **Frame** mode:
  move frames, drag the 8 handles to resize, pinch to scale.
- Toolbar: row 1 = how you're editing (Undo|Redo, Frame|Photo, Grid, Gutter);
  row 2 = the selected frame (Replace, Delete) and output (Originals, Export);
  **+ Photo** and **+ Frame** sit with the tray at the bottom.
- **Grid** cycles 1x1, 2x1, 3x2, Custom (set in Settings); frame edges and centres
  snap to grid lines, the trim and other frames. **+ Frame** (by the tray) fills the next empty
  cell. **Gutter** gives each photo half a gutter (background colour) on every
  edge inside the page, so touching photos show one full gutter; nothing at the trim.
- Red **LOW** = source long edge below 3000 px (WhatsApp / old shared-album copy).
  **Originals** lists the LOW photos that are on a page (unused tray photos are left
  out), oldest first, with the date and time taken to find each one in Photos.
  AirDrop the original, then Replace: every frame using it updates in place, framing kept.
- **Replace** swaps the photo in one frame, keeping the framing (refits if the
  shape differs). **Undo / Redo** (Cmd+Z / Shift+Cmd+Z on the Mac).
- **Export** -> Render all 13 (or this page) -> iPhone: Save 13 to Photos (share
  sheet -> Save 13 Images); Mac: Download. Files: `00_cover.jpg`, `01_jan.jpg` ...
  `12_dec.jpg`.
- **Log** (status line) shows the last 20 messages, survives a crash, has Copy.
- Safari deletes a site's data after 7 days unused: open it at least weekly, or
  add it to the Home Screen.

## Output spec (v1, confirmed with test uploads Dec 2026)

- Long edge 4032 px on every page. Months 297:210 -> 4032 x 2851. Cover 210:244 ->
  3470 x 4032. Both aspects are settings.
- JPEG quality 0.95, sRGB canvas. A minimal EXIF block is written on export:
  Orientation = 1, ColorSpace = sRGB, DateTimeOriginal = export time + page index
  seconds, so the pages sort cover-first in Photos and in the print service's picker.
  Each save re-dates the files so repeat saves don't interleave.

## How it works (for next year)

Sections in `index.html`, in order: CSS, HTML shell, error log (own script tag),
constants and state, storage (IndexedDB), ingest, geometry, editor (DOM),
gestures, export, boot.

- Data model: `project = { version, settings, images, pages[13] }`. Frames are page
  fractions (`x, y, w, h`, may overflow); crops are fractions of the source.
  Invariant: crop pixel aspect == frame pixel aspect; the photo always covers its frame.
- Ingest: `createImageBitmap` with an `<img>` fallback for photos Safari refuses.
  EXIF/HEIF orientation is read from the file and a probe checks whether the
  browser already rotated it; if not, the app rotates (`drawOriented`). Editing uses
  ~2048 px previews and ~300 px thumbs; the full-res original is decoded only at
  export, one page and one bitmap at a time.
- Storage: originals stored as ArrayBuffer copies; autosave 300 ms after the last
  change (at most ~1 s); falls back to memory with a red NO AUTOSAVE if IndexedDB
  is unavailable (e.g. an in-app preview).
- Undo/redo snapshots pages + settings (not photo blobs: a photo removed from the
  pool stays removed).
- Build stamp (`BUILD`) shows in the status line. GitHub Pages is cached by Safari
  for ~10 minutes: open with `?v=<anything new>` to get the latest.

## Backlog

See [BACKLOG.md](BACKLOG.md): feedback from making the 2027 calendar, unchecked items, next changes, v2.

## v1 decisions that differ from the original brief

- The 1-up / 2-up / 1 big + 2 small presets became the grid + gutter toggle
  (2x1 = 2-up; 3x2 with one frame across four cells = 1 big + 2 small).
- The 48 MP export test was dropped (24 MP is the default capture and works).
- iPhone export is share sheet only (downloads go to Files and cancel each other).

## Not yet checked / not built

- Mac-only checks: side-by-side colour comparison in Preview, drag-in from Photos
  or Finder, trackpad zoom, sequential downloads.
- Nice-to-haves not built: Mac zip download, copy layout to all pages, rotate 90,
  preview with overflow hidden, JSON layout export/backup.

## v2 parked

Service profiles (aspect, px, page count) for other printers; reusable year to
year with projects saved as files; a server-hosted version (e.g. FastAPI + HTMX)
for several users on a local network; automatic WhatsApp-to-original matching by perceptual hash;
captions; pulling straight from the shared album.
