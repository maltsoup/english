# english

Ad-free Opium single-file SVG browser, patched from the original Opium single-file SVG.

## Changes

- Removed the "Read me" / ads notice popup and changelog notice.
- Removed ad loaders, ad containers, sponsored-AI footer, and analytics/gtag injection.
- Kept the normal Opium browser UI, tabs, settings, Lumin game SDK, opmBlox, cheats, and the client-side ad-block setting.
- Patched browser assets are served from the `maltsoup/storage` fork (pinned to a fixed commit).

## Files

- [`opium.svg`](opium.svg) — ad-free single-file SVG wrapper.
- [`singlefile.svg`](singlefile.svg) — same ad-free single-file SVG wrapper under the original filename.
- [`app.html`](app.html), [`sw.js`](sw.js), [`relay/`](relay/) — bootstrap, service worker, and relay layer used by the SVG.
- [`relay/boot-v2.js`](relay/boot-v2.js) — self-contained relay bootstrap that opens the pinned ad-free app page.

## Usage

Open either link in Chrome or Chromium and wait for the browser UI to load:

- jsDelivr: https://cdn.jsdelivr.net/gh/maltsoup/english@main/opium.svg
- GitHub Pages: https://maltsoup.github.io/english/singlefile.svg

You can also download `singlefile.svg` / `opium.svg` and open it locally in Chrome or Chromium.

Do not use the raw.githubusercontent.com link directly — its `Content-Security-Policy` blocks SVG scripts.
