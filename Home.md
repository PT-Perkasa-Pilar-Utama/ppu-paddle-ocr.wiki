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

## Recent highlights (unreleased on main)

- Batched recognition inference: ~35% faster at equal-or-better accuracy (default on, `recognition.recBatchSize`)
- `recognition.rotateVerticalCrops` reads vertical text lines with no orientation model; opt-in `spaceRecovery` for dropped word gaps
- `recognition.maxCropSourceSideLength` fixes multi-second stalls on full-resolution scans
- Standalone CLI binaries (full and slim) attached to every release, signed and provenance-attested
- Rotated or warped pages: compose with [ppu-doc-correction](https://github.com/PT-Perkasa-Pilar-Utama/ppu-doc-correction)
