# english

A standalone, single-file SVG web browser built on the Freedombrowser UI, with browsing powered by a Wisp relay.

## File

- [`singlefile.svg`](singlefile.svg) — the entire browser in one 2.6 MB SVG file: UI, themes, icons, the Dino game, and the Wisp/libcurl transport are all embedded.

## Usage

1. Download `singlefile.svg`.
2. Open it in Chrome or Chromium (tested with `file://`).
3. Type a URL or search query into the address bar and press Enter.
4. Click the shortcut icons on the new-tab page to open them in new tabs.

### Shortcuts and features

- `!` toggles dark mode (when not typing in the address bar).
- `fb://dino` opens the embedded Dino game.
- Theme switches on the new-tab page toggle dark (slider 1) and hub/orange (slider 2) modes.
- Tabs, back/forward, reload, search-engine select, and an info modal are supported.
- Links, forms, and `window.open` inside fetched pages are bridged back to the browser.

## How it works

- The SVG wraps an XHTML document in `<foreignObject>` with a namespace/`getElementById` shim.
- Pages are fetched through `@mercuryworkshop/libcurl-transport` over Wisp relays (`wss://wisp.freewisp.org/` first, `wss://wisp.mercurywork.shop/` fallback).
- Fetched HTML is rewritten with inlined stylesheets and images and rendered into per-tab sandboxed iframes via `srcdoc`.
- Based on the Freedombrowser design/UI assets; the original Ultraviolet backend was replaced with the Wisp engine.
