# Screenshots — drop-in instructions

The three files in this folder are **placeholders** referenced by the screenshots
section on `index.html`:

- `screenshot-safe-to-spend.png`
- `screenshot-companion.png`
- `screenshot-insights.png`

They're simple generated mockups (phone outline + brand colors) so the landing
page isn't broken while real App Store screenshots are pending — not real
product screenshots, and not to be used anywhere else.

## To replace with real screenshots

1. Capture real screenshots from the app (iPhone simulator or device), matching
   the same three moments: the safe-to-spend number, the companion screen, and
   an insights/calm-nudge screen.
2. Export at a reasonable web size (roughly 780×1688 for @2x, or smaller —
   these are for the marketing page, not App Store submission, so they don't
   need to match ASC's exact required dimensions).
3. Keep the same three filenames so `index.html` doesn't need editing, or
   update the `src` attributes in the `<section class="screens">` block of
   `index.html` if you rename them.
4. Re-run basic checks: file size reasonable (under ~300KB each, optimize with
   any PNG/JPEG compressor), `alt` text on each `<img>` still describes what's
   shown.

No other page references these images.
