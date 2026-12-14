# Getting Started

This guide walks you from `install` to your first recognized line of text. For the full API surface, see the [README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/README.md).

## 1. Install

Install the package together with the ONNX Runtime backend for your target. The runtimes are **optional peer dependencies**, so a plain `npm install ppu-paddle-ocr` stays small and you pick only the backend you need:

```bash
# Node.js / Bun / Deno
npm install ppu-paddle-ocr onnxruntime-node
bun add ppu-paddle-ocr onnxruntime-node

# Browser (import "ppu-paddle-ocr/web")
npm install ppu-paddle-ocr onnxruntime-web

# React Native (import "ppu-paddle-ocr/mobile")
npm install ppu-paddle-ocr onnxruntime-react-native @shopify/react-native-skia
```

The default models are **PP-OCRv6 tiny**: a fast multilingual detection + recognition pair (~6 MB). The small/medium tiers carry the full **50+ language** dictionary. On Node/Bun the first call to `initialize()` downloads them from the [Hugging Face mirror](https://huggingface.co/snowfluke/ppu-paddle-ocr-models) into `~/.cache/ppu-paddle-ocr` (see [[Troubleshooting]] for offline/CI setups).

If you target the browser, see [[WebGPU and Browser]].

## 2. Recognize text

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService();
await service.initialize();

const result = await service.recognize("./receipt.jpg");
console.log(result.text);

await service.destroy();
```

`recognize()` accepts an `ArrayBuffer`, a canvas object, an absolute file path, or an `http(s)` URL - whichever your runtime gives you. (Relative path strings are rejected; resolve them or read the file into a buffer first.)

## 3. One image, no lifecycle

For a single image, `ocr()` and `detect()` (v6.5.0+) create, initialize, use, and destroy a service for you. Nothing leaks between calls, and there is nothing to clean up.

```ts
import { detect, ocr } from "ppu-paddle-ocr"; // also exported from /web and /mobile

const result = await ocr(imageBuffer);
const { boxes } = await detect(imageBuffer);
```

Both take the same options bag as the constructor plus the per-call options, so `ocr(image, { processing: { engine: "canvas-native" }, flatten: true })` works. Every call pays the full `initialize()` cost, so for more than one image use the service below.

## 4. Lifecycle

The service has three required phases:

1. **`new PaddleOcrService(options?)`** - cheap, just stores configuration.
2. **`await service.initialize()`** - loads models and builds the ONNX sessions. Slow (hundreds of ms to a few seconds depending on cache state).
3. **`await service.destroy()`** - releases the ONNX sessions.

**Reuse the service.** Don't construct a new `PaddleOcrService` per request - `initialize()` is the expensive step. For servers, create one service at boot and call `recognize()` concurrently.

## 5. Output shape

```ts
// Grouped by detected text line (default)
const result = await service.recognize(image);
result.text;        // full text, lines joined with "\n"
result.lines;       // RecognitionResult[][] - one array per visual line, sorted left-to-right
result.confidence;  // mean confidence across all items, 0..1

// Flat list in reading order, when called with { flatten: true }
const flat = await service.recognize(image, { flatten: true });
flat.results;       // RecognitionResult[]
```

`recognize()` also takes per-call overrides (v6.5.0+): `strategy`, `minimumConfidence`, `spaceRecovery`, `rotateVerticalCrops`, `recBatchSize`, plus `dictionary` and `noCache`. They apply to that call only and leave the service defaults alone.

```ts
// Same warm service, two thresholds
const lenient = await service.recognize(image, { minimumConfidence: 0 });
const strict = await service.recognize(image, { minimumConfidence: 0.9 });
```

Any call that sets one of these skips the result cache. The cache key is the image plus the detection session, recognition session, dictionary, and unwarping state in use, so two service instances do not share entries.

Each `RecognitionResult` is:

```ts
{
  text: string;
  confidence: number;                                    // 0..1
  box: { x: number; y: number; width: number; height: number };  // original image px
}
```

## 6. Detection only

If you only need to know **where** the text is - layout analysis, region cropping, feeding your own recognizer - skip recognition entirely with `detect()`:

```ts
const { boxes } = await service.detect(image);
// boxes: { x, y, width, height }[] in original image coordinates, in reading order (v6.12.0)

// PNG crops of each region, index-aligned with boxes
const { crops } = await service.detect(image, { crop: true });

// Or write them to a folder as crop_000.png, crop_001.png, ... (Node/Bun only)
await service.detect(image, { saveCropsTo: "./regions" });
```

Per-call detection tuning (`maxSideLength`, `minimumAreaThreshold`, paddings) is accepted in the same options object.

## 7. Recognition at given boxes

The other half: if another detector already found the lines, `recognizeBoxes()` (v6.11.0) reads them with this service's recognizer, without running detection:

```ts
const results = await service.recognizeBoxes(image, boxes);
// results[i]: { text, confidence, box: boxes[i] }
```

It returns one result per box, in the order given. Boxes are read as given, so pad them yourself if your detector's boxes are tighter than this one's. Nothing is sorted, grouped into lines, dropped for low confidence, or cached.

## 8. Single stages

For a service used only for page orientation or unwarping, `text: { enabled: false }` (v6.11.0) skips the detection and recognition models:

```ts
const service = new PaddleOcrService({
  text: { enabled: false },
  pageOrientation: { enabled: true }, // about 7 MB
});
await service.initialize();
const { rotation, confidence } = await service.orient(image); // 0 | 90 | 180 | 270
```

`rotation` is how far to turn the page counter-clockwise to make it upright: a page lying a quarter turn clockwise gives 90. ppu-indra-ocr counts the other way. With text off, `recognize()`, `detect()` and `recognizeBoxes()` throw.

## 9. Next steps

- Skip the code - OCR from the terminal -> [[Command-Line Interface]]
- Run OCR as a REST API / Docker container -> [[Docker and REST API]]
- Add preprocessing for noisy scans, or flatten photos of curled paper with `unwarping: { enabled: true }` -> [[Receipt and Document OCR]]
- Work with non-English or per-language models -> [[Multilingual Setup]]
- Run in a browser -> [[WebGPU and Browser]]
- Try server-grade or INT8 models -> [[Custom Models]]
