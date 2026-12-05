# ppu-paddle-ocr Wiki

Welcome. This wiki is a **task-oriented companion** to the [README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/README.md). The README is the API reference; the wiki shows you how to *do* things.

`ppu-paddle-ocr` is a lightweight PaddleOCR SDK for TypeScript (PP-OCRv6 by default, v3-v5 presets available) that runs in Node.js, Bun, Deno, web browsers, browser extensions, and React Native (iOS/Android). Same API everywhere; the browser entry point is `ppu-paddle-ocr/web` and the mobile entry point is `ppu-paddle-ocr/mobile`.

## Where to start

| If you want to...                                     | Read                                                              |
| :---------------------------------------------------- | :---------------------------------------------------------------- |
| Install and run your first OCR call                   | [[Getting Started]]                                               |
| OCR an image straight from the terminal               | [[Command-Line Interface]]                                        |
| Run OCR as a REST API / Docker container              | [[Docker and REST API]]                                           |
| OCR receipts, invoices, or scanned documents          | [[Receipt and Document OCR]]                                      |
| Get text bounding boxes or crops without recognition  | [[Receipt and Document OCR]] (detection only)                     |
| Read photos of curled, folded, or tilted paper        | [[Receipt and Document OCR]] (document unwarping)                 |
| Turn a page or a PDF into Markdown, tables, formulas  | [[Document Pipeline and PDF]]                                     |
| Recognize non-English text (Thai, Arabic, Cyrillic)   | [[Multilingual Setup]]                                            |
| Run OCR in a browser, a web worker, or an extension   | [[WebGPU and Browser]]                                            |
| Use server-grade, INT8, or your own trained models    | [[Custom Models]]                                                 |
| Diagnose slow inference, garbled output, or crashes   | [[Troubleshooting]]                                               |

## External resources

- **NPM**: <https://www.npmjs.com/package/ppu-paddle-ocr>
- **Model registry**: <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models>
- **Live comparison demo**: <https://paddle-ocr-comparison.snowfluke.workers.dev/>
- **Web demo**: <https://ppu-paddle-ocr.snowfluke.workers.dev/>
- **React Native example app**: <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-mobile-react-native-demo>
- **Slack community**: [Join here](https://join.slack.com/t/ppupaddleocrcommunity/shared_invite/zt-3uzp1uuma-lrkEq8OYBYhGdUtzRoVmUg)
- **Migration guide (v4 -> v5)**: [docs/MIGRATION-V4-V5.md](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/docs/MIGRATION-V4-V5.md)

## Reporting issues

File bugs and feature requests at <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/issues>. Include the runtime (Node/Bun/Deno/browser/React Native + version), the OS, and a minimal reproduction if possible.

## Recent highlights (v6.9.0)

- PP-DocLayoutV4 (v6.9.0) is an option for the document pipeline's layout stage: `model: { layout: LAYOUT_V4_MODEL_URL }`. PP-DocLayoutV3 stays the default. See [[Document Pipeline and PDF]].
- Document pipeline (v6.8.0): `recognizeDocument()` returns a page's blocks in reading order and the page as Markdown, with tables as HTML and formulas as LaTeX. `ppu-paddle-ocr/pdf` reads PDFs, using their own text where it can be trusted. It also reads right-to-left text, Hebrew, and vertical Japanese. Off by default. See [[Document Pipeline and PDF]].
- Document unwarping (v6.7.0): `unwarping: { enabled: true }` flattens a photo of a curled, folded, or tilted page before detection, and boxes stay in the coordinates of your image. Off by default. See [[Receipt and Document OCR]].
- `session.onSessionFallback` tells you when your execution providers failed and the session was rebuilt on CPU or WASM. See [[Troubleshooting]].
- Model downloads honour `Retry-After`, and `PPU_PADDLE_OCR_MODEL_MIRROR=1` falls back to the GitHub copy of the models when the Hugging Face mirror rate-limits you. See [[Troubleshooting]].
- A dictionary file without a final newline no longer decodes every character shifted by one. See [[Multilingual Setup]].
- One-shot `ocr()` and `detect()` on every entry point (v6.5.0): one call, no service lifecycle. See [[Getting Started]].
- Rotated pages: compose with [ppu-doc-correction](https://github.com/PT-Perkasa-Pilar-Utama/ppu-doc-correction) for orientation. Curled or folded pages now have the built-in unwarping stage above.
