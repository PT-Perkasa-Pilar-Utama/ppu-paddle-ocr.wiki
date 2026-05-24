# ppu-paddle-ocr Wiki

Welcome. This wiki is a **task-oriented companion** to the [README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/README.md). The README is the API reference; the wiki shows you how to *do* things.

`ppu-paddle-ocr` is a lightweight PaddleOCR (PP-OCRv5) SDK for TypeScript that runs in Node.js, Bun, Deno, web browsers, and browser extensions. Same API everywhere; the browser entry point is `ppu-paddle-ocr/web`.

## Where to start

| If you want to…                                       | Read                                                              |
| :---------------------------------------------------- | :---------------------------------------------------------------- |
| Install and run your first OCR call                   | [[Getting Started]]                                               |
| OCR an image straight from the terminal               | [[Command-Line Interface]]                                        |
| Run OCR as a REST API / Docker container              | [[Docker and REST API]]                                           |
| OCR receipts, invoices, or scanned documents          | [[Receipt and Document OCR]]                                      |
| Recognize non-English text (Thai, Arabic, Cyrillic, …)| [[Multilingual Setup]]                                            |
| Run OCR in a browser or browser extension             | [[WebGPU and Browser]]                                            |
| Use server-grade, INT8, or your own trained models    | [[Custom Models]]                                                 |
| Diagnose slow inference, garbled output, or crashes   | [[Troubleshooting]]                                               |

## External resources

- **NPM**: <https://www.npmjs.com/package/ppu-paddle-ocr>
- **Model registry**: <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models>
- **Live comparison demo**: <https://snowfluke.github.io/paddle-ocr-comparison/>
- **CDN demo**: <https://pt-perkasa-pilar-utama.github.io/ppu-paddle-ocr/>
- **Slack community**: [Join here](https://join.slack.com/t/ppupaddleocrcommunity/shared_invite/zt-3uzp1uuma-lrkEq8OYBYhGdUtzRoVmUg)
- **Migration guide (v4 → v5)**: [docs/MIGRATION-V4-V5.md](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/docs/MIGRATION-V4-V5.md)

## Reporting issues

File bugs and feature requests at <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/issues>. Include the runtime (Node/Bun/Deno/browser + version), the OS, and a minimal reproduction if possible.
