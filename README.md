# PDF Watermarker

A lightweight, browser-based tool to watermark PDFs before sharing — no install, no server, no data leaves your machine.

## Features

- **Personalized watermark** — adds receiver name, release date, inquiries contact, and a sharing notice to every page
- **Drag to position** — place the watermark anywhere on the page
- **Rotate** — angle the watermark (−180° to +180°)
- **Resize** — adjust font size with a slider
- **Color & opacity** — full color picker and transparency control
- **Page navigator** — scrollable thumbnail strip for multi-page PDFs
- **100% local** — all processing happens in your browser; your PDF is never uploaded anywhere

## Usage

1. Open `index.html` in any modern browser (Chrome, Firefox, Safari)
2. Drop or select a PDF
3. Fill in the receiver name, release date, and inquiries contact
4. Drag the watermark to the desired position, adjust angle/size/color as needed
5. Click **Watermark & Download**

## Privacy & Security

Your PDF never leaves your machine. The only network requests are one-time loads of two open-source libraries from public CDNs:

- [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla — PDF rendering
- [pdf-lib](https://pdf-lib.js.org/) — PDF editing

## Requirements

No installation required. Works in any modern browser with an internet connection (for the CDN libraries on first load).
