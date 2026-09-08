# Receipt and Document OCR

The library is tuned for receipts, invoices, ID cards, and scanned documents. This guide covers the practical knobs you'll reach for when accuracy isn't quite where you want it.

## A good baseline

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService({
  recognition: { strategy: "per-line" },  // default - line context, fewer inferences
  processing:  { engine: "opencv" },     // default - sharper detection boxes
});

await service.initialize();
const { text, lines } = await service.recognize("./receipt.jpg");
```

The defaults measured **99.22% accuracy** on the bundled receipt benchmark.

## Preprocess noisy scans

Faded thermal receipts, photos with shadows, and skewed scans benefit from preprocessing **before** passing the image to `recognize()`. Use [`ppu-ocv`](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv):

```ts
import { ImageProcessor } from "ppu-ocv";
import { PaddleOcrService } from "ppu-paddle-ocr";

const processor = new ImageProcessor(sourceCanvas);
const cleaned = processor
  .grayscale()
  .blur()
  .toCanvas();
processor.destroy();

const result = await service.recognize(cleaned);
```

For browser extensions or environments where OpenCV.js can't load, swap `ImageProcessor` for `CanvasProcessor` from `ppu-ocv/canvas`.

## Pick a recognition strategy

| Strategy     | When to use                                                                   |
| :----------- | :---------------------------------------------------------------------------- |
| `per-box`    | Each detected region recognized in isolation - for scattered, line-less text. |
| `per-line`   | **Default.** Faster - same-line boxes are merged into one inference. Good accuracy/speed mix. |
| `cross-line` | High-throughput pipelines where you'll accept a small accuracy drop for the fewest inferences. |

Override at call time without re-initializing:

```ts
await service.recognize(image, { strategy: "cross-line" });
```

The same per-call bag takes `minimumConfidence`, `spaceRecovery`, `rotateVerticalCrops`, and `recBatchSize` (v6.5.0+). A receipt pipeline that wants everything for review and only sure hits for totals can do both from one warm service:

```ts
const forReview = await service.recognize(image, { minimumConfidence: 0 });
const forTotals = await service.recognize(image, { minimumConfidence: 0.9 });
```

## Reading lines and boxes

```ts
const { lines } = await service.recognize(receipt);

for (const line of lines) {           // line: RecognitionResult[]
  for (const item of line) {
    console.log(item.text, item.confidence, item.box);
    // item.box = { x, y, width, height } in original image pixels
  }
}
```

The boxes are axis-aligned rectangles in original image coordinates - useful for highlighting fields on top of the original image.

## Detection only: boxes and crops

When you want the regions but not the text - highlighting, layout analysis, cropping fields for a downstream model - `detect()` runs just the detection stage:

```ts
// Bounding boxes only (fast: skips all recognition inferences)
const { boxes } = await service.detect(receipt);

// PNG crops of each region, index-aligned with boxes
const { crops } = await service.detect(receipt, { crop: true });

// Or write them to a folder (Node/Bun only)
await service.detect(receipt, { saveCropsTo: "./fields" });
```

Detection tuning fields (`minimumAreaThreshold`, `maxSideLength`, paddings) can be passed per call in the same options object - handy for experimenting without rebuilding the service.

## Tuning detection padding

Tight crops can clip ascenders/descenders; loose crops add noise. The defaults work for most receipts but you can adjust:

```ts
const service = new PaddleOcrService({
  detection: {
    paddingVertical: 0.4,    // default
    paddingHorizontal: 0.6,  // default
    minimumAreaThreshold: 50,
  },
});
```

If short tokens (like a single `$` or `%`) are being dropped, lower `minimumAreaThreshold`. If recognized text is missing the first/last character, increase the matching padding axis.

## Debug what was detected

```ts
const service = new PaddleOcrService({
  debugging: { debug: true, verbose: true, debugFolder: "./out" },
});
```

`debug: true` writes intermediate frames (binarized detection map, cropped lines, etc.) to `debugFolder`. `verbose: true` logs per-step timing. Both are off by default.
