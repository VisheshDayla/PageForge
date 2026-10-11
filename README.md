# 📄 PageForge — Free PDF & Image Toolkit

A multifunctional, **100% client-side** web app for editing PDFs and images. No sign-up, no file-size limits, no watermarks, and **your files never leave your device** — everything runs in the browser.

> Built as a learning project. Not affiliated with, or a copy of, iLovePDF or Pi7. Branding and design are original.

![Made with JavaScript](https://img.shields.io/badge/made%20with-vanilla%20JS-f7df1e)
![No backend](https://img.shields.io/badge/backend-none-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)


---

## ✨ Features

The app has two sections, switched with the tabs at the top.

### 📄 PDF Tools
| Tool | What it does |
|---|---|
| **Edit PDF** | Click any line of text and rewrite it (font family, bold/italic, size and colour are matched automatically). Find with exact or similar (fuzzy) matching, replace all, add text in a movable and resizable box, highlight, draw/sign, whiteout, box, and **true redaction** |
| **Merge PDF** | Combine PDFs in any order |
| **Split PDF** | Extract page ranges, or split every page into a ZIP |
| **Remove Pages** | Delete unwanted pages |
| **Rotate PDF** | Rotate all or selected pages |
| **Page Numbers** | Add page numbers (position and start number) |
| **Watermark** | Diagonal text watermark with opacity |
| **Images to PDF** | JPG/PNG/WebP to one PDF |
| **PDF to JPG** | Every page as an image (ZIP) |
| **Compress PDF** | Reduce file size (best for scans) |

### 🖼️ Image Tools
| Tool | What it does |
|---|---|
| **Image Editor** | Edit text inside images (auto line detection + font matching), add text in a movable and resizable box, pixelate, erase, draw, box |
| **Convert Image** | JPG, PNG, WebP, ICO (batch supported) |
| **Compress Image** | Shrink to a **target size in KB**, or by quality |
| **Resize Image** | px / cm / mm / inch with DPI; presets for passport photo, signature, A4, Instagram, WhatsApp DP, YouTube banner |
| **Upscale & Enhance** | 2×–4× with high-quality resampling + sharpening |
| **Crop & Shape** | Crop by %, square, circle, rounded corners |
| **Rotate & Flip** | 90°/180°/270° and mirror |
| **Effects & Border** | Grayscale, B&W, sepia, blur, pixelate, brightness/contrast/saturation, border |
| **Watermark** | Centre, corner or tiled text |
| **Join / Split Image** | Stack images, or cut into a grid (e.g. Instagram 3×1) |
| **Remove Metadata** | Strips EXIF/GPS by re-encoding |

---

## 🚀 Run it

It's a single static page — no build step.

**Option 1 — open locally**
```bash

```

**Option 2 — GitHub Pages (free hosting)**
1. Push `index.html` and `README.md` to a repo.
2. Repo → **Settings → Pages** → Source: `main` branch, `/ (root)`.
3. Your app will be live at `https://<your-username>.github.io/<repo>/`.

> An internet connection is needed on first load because the libraries below are loaded from a CDN.

---

## 🧰 Tech stack

- **Vanilla JavaScript, HTML, CSS** (one file, no framework)
- [pdf-lib](https://pdf-lib.js.org/) — create/modify PDFs
- [PDF.js](https://mozilla.github.io/pdf.js/) — render PDFs and read text positions
- [JSZip](https://stuk.github.io/jszip/) — ZIP output for batch results
- **Canvas API** — all image processing (resize, crop, filters, sharpen, ICO encoding)

## 🧠 How the interesting parts work

- **PDF text editing:** PDF.js returns each text fragment with its position, size and font name. Fragments on one baseline are merged into lines. The font name is mapped to the nearest standard font (Helvetica / Times / Courier, plus bold and italic), and text colour and background are sampled from the rendered page. On save, pdf-lib covers the old text and draws the new text.
- **Fuzzy search:** an approximate substring edit-distance (Sellers algorithm) ranks lines by similarity.
- **True redaction:** pages with redactions are flattened to images before saving, so the hidden text is actually destroyed.
- **Image text detection:** edge map, then horizontal smoothing, then connected components, then merging into text lines. When the text is known, the app tries Sans/Serif/Mono/Impact in regular and bold and picks the font whose width-fitted size also reproduces the measured text height.

---

## ⚠️ Known limitations

- **PDF fonts are approximated** with standard fonts, not the original embedded font. Only Latin characters can be typed into edited PDF text.
- Scanned PDFs have no text layer, so they can't be text-edited (use Add text over Whiteout).
- **Image text recognition (OCR):** the *🔎 Read text (AI)* button, which pre-fills the existing text of image lines, only works when the page runs inside Claude as an Artifact. In the standalone build, line detection still works. Click a dotted line and type the new text.
- Upscaling uses classic resampling, not AI, so it can't invent detail.
- Brightness/contrast/blur use canvas filters; Safari on iPhone may ignore them.
- Rotated PDF pages may place edits incorrectly.
- Not included (need a server or ML): Word/Excel/PowerPoint ↔ PDF, OCR, password protect/unlock, background removal.

## 🗺️ Roadmap

- [ ] Python backend (FastAPI) for Office ↔ PDF (LibreOffice), OCR (Tesseract), and PDF text editing with exact fonts (PyMuPDF)
- [ ] Automatic image OCR so text lines are pre-filled without any AI service
- [ ] Background removal (e.g. `rembg`)
- [ ] Password protect / unlock PDF
- [ ] Drag-to-reorder pages, crop PDF, image signature
- [ ] Split the single file into modules (`pdf/`, `image/`, `ui/`) and add tests

## 🤝 Contributing

Issues and pull requests are welcome. Good first tasks: add a new tool by copying an entry in the `TOOLS` / `IT` objects (each tool is `{ name, icon, description, options, run(files) }`).

## 📜 License

MIT. Use it, learn from it, build on it.

## 🙏 Acknowledgements

[pdf-lib](https://github.com/Hopding/pdf-lib), [PDF.js](https://github.com/mozilla/pdf.js), [JSZip](https://github.com/Stuk/jszip).
