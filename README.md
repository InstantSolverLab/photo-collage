# Photo Collage

**Make photo collages in your browser. Free, private, and it works offline.**

Put your photos into a grid or mosaic, add gaps, rounded corners, a background colour, a filter and a title, then save the collage as a full-size JPEG or PNG. Everything happens on your own device. Your photos are never uploaded anywhere.

### ▶ [Open Photo Collage](https://instantsolverlab.github.io/photo-collage/)

There's nothing to install and no account to create.

![Photo Collage making a 9-photo collage of the Canadian Rockies](screenshot.jpg)

---

## Features

- **23 layouts plus Mosaic.** Choose from side-by-side and stacked pairs, one big photo with smaller ones around it, and grids of up to 16. **Mosaic** keeps each photo's original shape and fits them together like tiles instead of cropping them.
- **Fills itself in.** Add several photos at once and the app picks a layout that fits how many you added, then fills the boxes in order.
- **Arrange by hand.** Drag a photo inside its box to choose which part shows. Scroll or pinch to zoom. Drag one photo onto another to swap them. **Shuffle photos** mixes up the order.
- **Sizes for every use:**
  - Instagram square and portrait (4:5), stories (9:16), wide 16:9, Facebook cover and Pinterest (2:3)
  - Prints: 4 × 6, 5 × 7 and 8 × 10 in, each wide or tall, plus Letter and A4 pages
  - Any custom size from 200 to 8000 px
- **Style:**
  - Sliders for the space between photos, the outer border and rounded corners
  - Background swatches or any colour you like
  - One filter applied to every photo: black & white, sepia, warm, cool, vivid or faded
- **Text.** Add as many titles as you like. Each has its own size and colour, five font styles (sans, serif, script, poster, typewriter), and bold, shadow and box-behind options. Drag text anywhere on the collage.
- **Full-size export.** The saved file is the full size you picked, not the small preview on screen. A square Instagram collage is 2160 × 2160 px.
- **Undo and redo**, plus autosave. Your collage is kept in your browser, so it's still there if you close the tab and come back later.

## How to use it

1. Open **[instantsolverlab.github.io/photo-collage](https://instantsolverlab.github.io/photo-collage/)**.
2. Click **Choose photos** and pick several at once. You can also drag them onto the page or paste them.
3. Pick a **Layout** on the right, or **Mosaic** to keep each photo's shape.
4. Arrange your photos:
   - Drag a photo to reposition it inside its box, or onto another box to swap.
   - Scroll or pinch to zoom.
   - Click a photo for zoom, **Replace…**, **Reset** and **Remove**.
   - With a box selected, tap a photo in the row below the collage to put it there, or drag it from that row onto any box.
5. Choose a **Size**, then adjust spacing, border, corners, background and filter under **Style**.
6. Click **+ Add text** for a title, if you want one.
7. Click **Save JPEG**, or **PNG** for lossless quality.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl` / `⌘` + `Z` | Undo |
| `Ctrl` / `⌘` + `Shift` + `Z` | Redo |
| `Delete` / `Backspace` | Remove the selected photo or text |
| `Ctrl` / `⌘` + `V` | Paste images from the clipboard |
| Double-click text | Edit it |

## Use it offline

The whole app is a single file, `index.html`, with no external scripts, fonts or images. You can use it without an internet connection in either of these ways:

- Open the link once and **save the page** (`Ctrl` + `S` / `⌘` + `S`). Open the saved file any time.
- Or download `index.html` from this repository and open it in any modern browser.

## Privacy

- Photos are opened and drawn locally with the browser's canvas. Nothing is sent to a server.
- The page's Content Security Policy blocks all network requests (`default-src 'none'`), so it *can't* upload anything.
- Your current collage and its photos are stored in your browser's IndexedDB so your work survives a reload. **New** clears them.
- Very large photos are scaled down to 4000 px on their longest side when added, which keeps the app fast. Saved collages are still exported at the full output size.

## Browser support

Photo Collage works in current versions of Chrome, Edge, Firefox and Safari, on both desktop and mobile.

**Filters and Safari:** filters use the canvas `filter` feature, which Safari may not support yet. In a browser without it, everything else works, but your photos show and save without the filter.

## Run or host it yourself

There's no build step. To host your own copy:

1. Fork this repository.
2. In **Settings → Pages**, choose to deploy from the `main` branch, root folder.
3. Your copy will be live at `https://<your-username>.github.io/photo-collage/`.

To work on it locally, open `index.html` directly, or serve the folder with any static server (for example `python3 -m http.server`).

## License

[MIT](https://opensource.org/licenses/MIT). Free to use, change and share.
