# Photo Boom

A clickable web prototype of a photo album and photo print ordering app, built from the Figma design.

## Try it

Open `index.html` in a browser. There is nothing to install or build.

To share a link, turn on GitHub Pages: Settings, Pages, Deploy from a branch, `main`, `/ (root)`.

## What works

- Albums: format, size, page count, automatic or manual photo placement, five page layouts, drag and drop
- Cover, inscription, song code, captions and album preview
- Prints: one to four, with backgrounds and a back side
- Drafts, delivery form, demo payment and order tracking
- Four app colour versions, and eleven backgrounds for covers and prints

## What is only a demo

Payments, login, share links, song codes and sending orders to a printer. Photos stay in the tester's own browser.

On GitHub Pages, feedback cannot be sent straight from the page. Testers tap "Copy text" and send it themselves.

## Where to change things

Everything is in `index.html`.

- Prices, sizes, delivery and countries: "Business settings"
- Cover and print colours: `COVERS` and `PBG`
- App colour versions: `COLS`, and the `[data-c=...]` rules at the top of the styles

Placeholder values to confirm: price differences by size, the 20-page 4:3 price, the euro rate and delivery abroad.
