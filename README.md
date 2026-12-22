# Paperwork

**Your PDF, filled in.**

A quiet, local, single-file workspace for adding text, signatures, images, checkmarks, and dates to your PDFs—right in your browser, with no backend, no accounts, and no build step.

**[Try the live app →](https://paperwork.htmlhost.co)**

---

## Why Paperwork?

Most PDF form-filling tools require uploading sensitive documents to a remote server, creating an account, or installing heavy desktop software. Paperwork is a single static `index.html` file that processes your PDFs entirely in the browser and writes your additions directly onto the original pages without rasterizing them.

## Features

- **Text overlays** — Click anywhere to add selectable, multi-line text with inline editing on desktop and a keyboard-aware edit dock on mobile. Adjust font size (`6–144 pt`), width, bold weight, alignment (left/center/right), ink color presets or custom colors, and opacity (`10–100%`).
- **Drawn signatures** — Draw with a mouse, finger, or stylus. Signatures are automatically trimmed and saved as transparent PNGs in the reusable **Stamp tray**.
- **Images & PNG stamps** — Add PNG or JPG images (up to 12 MB / 20 MP) via picker or drag-and-drop. Preserves aspect ratio and PNG transparency, normalizes EXIF orientation, and lets you swap an image in place.
- **Checkmarks & dates** — Place crisp vector checkmarks and one-click localized dates.
- **Direct manipulation** — Drag to move, pull the corner handle to resize, nudge with arrow keys, inspect layers per page, navigate lazy-rendered page thumbnails, zoom (`Fit width`, `50%–200%`), and undo/redo up to 80 steps.
- **Built-in practice document** — Loads a generated 2-page sample intake form with clickable field guides and an approval stamp so you can try the workflow immediately.
- **Responsive & accessible** — Adapts across desktop, tablet, and phone screens with touch-friendly targets, keyboard navigation, ARIA live announcements, and `prefers-reduced-motion` support.

## How It Works & PDF Fidelity

Paperwork is designed as a careful **overlay editor** that respects the underlying PDF:

- **No rasterization** — On export, Paperwork reopens your untouched source PDF bytes with `pdf-lib` and appends your text, vector checkmarks, and images directly into the page content streams. Original text, vector artwork, page dimensions, rotations, and order remain intact.
- **Coordinate-accurate placement** — Overlay coordinates are mapped from viewport space back into PDF user space using affine transforms, accounting for `CropBox` offsets, page rotations, and `/UserUnit` scaling.
- **Selectable Unicode text** — Text is rendered and embedded using **Noto Sans** (Regular and Bold) with font subsetting via `@pdf-lib/fontkit`. Unsupported characters are flagged before export.
- **Pre-export checks & validation** — Flags overlays that overlap existing form fields or annotations (which can cover exported ink), and reloads the exported PDF to verify page count and geometry boxes (`MediaBox`, `CropBox`, `BleedBox`, `TrimBox`, `ArtBox`, `Rotate`, `UserUnit`) before triggering download as `<filename>-filled.pdf`. The original file is never overwritten.

## Privacy & Local Storage

- **Files stay in your browser** — Your PDFs and images are processed locally in memory and are never uploaded to a server.
- **Session-only by default** — Nothing is written to disk unless you click **Save draft on this device** (`Ctrl/⌘ S`), which stores one local draft (PDF bytes, overlays, and stamp tray items including signatures) in your browser's `IndexedDB` (`paperwork-local`) with autosave. You can delete it anytime from the **Help** dialog (`Delete saved draft from this browser`). Last-used text style preferences are saved in `localStorage`.
- **External assets on startup** — Libraries and fonts (`pdf.js`, `pdf-lib`, `fontkit`, Tailwind CSS, Lucide, Toastify, Noto Sans, Inter, Fraunces) load from jsDelivr and Google Fonts, so an internet connection is needed when opening the app. No document or image data is sent to those CDNs.

## Running Locally & Self-Hosting

Paperwork has **no build step and no dependencies to install**—the entire application lives in [`index.html`](./index.html).

Because it uses ES modules and `pdf.js` workers, serve the directory over a local HTTP server rather than opening `index.html` directly via `file://`:

```bash
# Using Python 3
python3 -m http.server 8000

# Or using Node.js
npx serve -l 8000 .
```

Then open `http://localhost:8000` in your browser.

To self-host, deploy `index.html` to any static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel, [htmlhost.co](https://htmlhost.co), etc.). For a completely offline/air-gapped setup, vendor the pinned CDN scripts and font files referenced in `index.html` and point the URLs to your local copies.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `T` | Switch to Text tool |
| `V` or `Esc` | Switch to Select tool / clear selection / exit inline editing |
| `Enter` | Edit selected text (or place at page center when page is focused) |
| `Ctrl/⌘ Enter` | Finish inline text editing |
| `Delete` / `Backspace` | Remove selected addition |
| `Arrow keys` | Nudge selected addition by 1 pt |
| `Shift + Arrow keys` | Nudge selected addition by 10 pt |
| `Ctrl/⌘ Z` | Undo |
| `Ctrl/⌘ Shift Z` or `Ctrl/⌘ Y` | Redo |
| `Ctrl/⌘ D` | Duplicate selected addition |
| `Ctrl/⌘ S` | Save local draft on this device |

## Limitations & Scope

Paperwork is intentionally scoped to doing one thing cleanly and transparently:

- **Overlay editor only** — It does not edit native PDF form fields (`AcroForm`) and is **not** a redaction tool.
- **Rewritten PDF output** — Exporting rewrites the PDF structure via `pdf-lib`; byte-for-byte identity, PDF/A compliance, and PDF accessibility tagging cannot be guaranteed (added content is not tagged). Keep your original file for archival or certified workflows.
- **Unsupported PDF types** — Encrypted/password-protected PDFs, XFA forms, certified (`DocMDP`) documents, and digitally signed PDFs are rejected on open so signatures and certifications are not silently invalidated.
- **Visual signatures only** — Drawn signatures are embedded as transparent PNG images, not cryptographic/digital certificate signatures.
- **Character support & file limits** — Text uses Noto Sans Regular/Bold; glyphs outside that character set are flagged rather than silently omitted. Supports PDFs up to **50 MB** / **500 pages** and PNG/JPG images up to **12 MB** / **20 megapixels**. White image backgrounds are not automatically removed.

## Tech Stack

Paperwork is built with vanilla HTML, CSS, and JavaScript in a single file, using pinned browser libraries:

| Library | Version | Purpose |
| --- | --- | --- |
| [PDF.js](https://mozilla.github.io/pdf.js/) (`pdfjs-dist`) | `5.4.624` | PDF page rendering & annotation inspection |
| [pdf-lib](https://pdf-lib.js.org/) | `1.17.1` | Non-rasterizing PDF editing, export & sample generation |
| [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) | `1.1.1` | Custom TrueType font metrics & subset embedding |
| [Tailwind CSS Browser](https://tailwindcss.com/) | `4.1.14` | Utility styling |
| [Lucide](https://lucide.dev/) | `0.468.0` | UI icons |
| [Toastify JS](https://apvarun.github.io/toastify-js/) | `1.12.0` | Accessible status & error notifications |
| Noto Sans / Fraunces / Inter | `1.3.0` / Google Fonts | Embedded PDF text & editorial UI typography |

## Contributing

Contributions, bug reports, and improvements are welcome! Since the entire app is contained in [`index.html`](./index.html), you can clone the repo, start a local server, and test changes immediately without any build tooling.

## License

<!-- Choose an open-source license (for example, MIT or Apache-2.0), add a LICENSE file to the repository, and update this section before publishing. -->
License to be added before publishing (e.g., MIT).
