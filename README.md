# Offline Image Compressor

![Zero dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)
![Runs 100% offline](https://img.shields.io/badge/runs-100%25%20offline-blue)
![Single file](https://img.shields.io/badge/single--file-index.html-lightgrey)
![License MIT](https://img.shields.io/badge/license-MIT-informational)

Resize and compress PNG/JPEG images entirely in your browser — no upload, no install, no server. Drop images in, get smaller files out, in under a second.

**[Try it now →](https://arecavn.github.io/offline-image-compressor/)** — just open the link, no download needed.

## What it does

- Resize images to a max width
- Compress to a target file size (e.g. under 2MB) — automatically switches to JPEG and lowers quality step by step until it fits
- Works on a single image, multiple images, or a whole folder — drag-and-drop or file picker
- Download results one by one, or all at once as a single `.zip`
- English / Vietnamese interface

## Example

A real 3200×2800px screenshot (1.26 MB PNG) compressed down to 502 KB — still fully legible, light enough to paste into Notion, Confluence, Outline, or any handbook page with an upload size limit:

![Compressed screenshot example, 502 KB, text still fully legible](./docs/example-after.jpg)

Native Retina screenshots from macOS often start at 8–12 MB; those compress down by an even larger margin, since PNG handles gradients and photos far worse than JPEG does.

## Speed

Resizing and compressing a 12 MB screenshot finishes in well under a second — measured directly in the browser. It's one `<canvas>` draw plus one `toBlob()` call; there's no network round trip to wait on.

## Why

Most "compress image" tools online require uploading your files to a server first. This one doesn't — resizing and compression run in your browser using the Canvas API. Your images never leave your device, whether you use the hosted page above or the file directly.

## Run it fully offline

If you'd rather not depend on any hosted page at all:

1. Download [`index.html`](./index.html) — right-click the link → Save As
2. Open the file in any browser
3. Drop your images in

One file, no build step, no dependencies, no install. Works without internet after that one download.

## Screenshot

![screenshot](./screenshot.png)

## How it works

- Resize/compress: native `<canvas>` + `canvas.toBlob()`, no libraries
- Batch download: a small pure-JS ZIP writer bundles results into one file — no dependencies
- Nothing is sent over the network; check the DevTools Network tab while using it and it stays empty

## License

MIT — see [LICENSE](./LICENSE).

---

Feedback and PRs welcome.
