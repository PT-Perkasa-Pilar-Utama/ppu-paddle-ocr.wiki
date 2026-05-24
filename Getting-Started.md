# Getting Started

This guide walks you from `install` to your first recognized line of text. For the full API surface, see the [README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/README.md).

## 1. Install

```bash
# bun
bun add ppu-paddle-ocr

# npm
npm install ppu-paddle-ocr

# pnpm
pnpm add ppu-paddle-ocr

# yarn
yarn add ppu-paddle-ocr
```

The Node/Bun entry point (`ppu-paddle-ocr`) ships with the default PP-OCRv5 mobile models for English. The first call to `initialize()` downloads them into `~/.cache/ppu-paddle-ocr` (see [[Troubleshooting]] for offline/CI setups).

If you target the browser instead, see [[WebGPU and Browser]].

## 2. Recognize text

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService();
await service.initialize();

const result = await service.recognize("./receipt.jpg");
console.log(result.text);

await service.destroy();
```

`recognize()` accepts a file path, a `Buffer`/`ArrayBuffer`, a URL string, or a canvas object — whichever your runtime gives you.

## 3. Lifecycle

The service has three required phases:

1. **`new PaddleOcrService(options?)`** — cheap, just stores configuration.
2. **`await service.initialize()`** — loads models, warms the ONNX session, runs a dummy inference for graph optimization. Slow (hundreds of ms to a few seconds depending on cache state).
3. **`await service.destroy()`** — releases ONNX sessions and OpenCV/canvas resources.

**Reuse the service.** Don't construct a new `PaddleOcrService` per request — `initialize()` is the expensive step. For servers, create one service at boot and call `recognize()` concurrently.

## 4. Output shape

```ts
const result = await service.recognize(image);

// Grouped by detected text line (default)
result.lines;       // Array<{ text: string; boxes: Array<{ text, score, box }> }>
result.text;        // Joined text with line breaks

// Flat per-box, when called with { flatten: true }
const flat = await service.recognize(image, { flatten: true });
flat.boxes;         // Array<{ text, score, box }>
```

The `box` is `[[x1,y1],[x2,y2],[x3,y3],[x4,y4]]` — the four corners of the detected quadrilateral, in image-pixel coordinates.

## 5. Next steps

- Skip the code — OCR from the terminal → [[Command-Line Interface|CLI]]
- Run OCR as a REST API / Docker container → [[Docker & REST API|Docker and REST API]]
- Add preprocessing for noisy scans → [[Receipt and Document OCR]]
- Switch to a non-English language → [[Multilingual Setup]]
- Run in a browser → [[WebGPU and Browser]]
- Try server-grade or INT8 models → [[Custom Models]]
