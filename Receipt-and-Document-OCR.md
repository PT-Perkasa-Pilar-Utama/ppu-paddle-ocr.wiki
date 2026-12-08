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

## Photos of curled, folded, or tilted paper

A camera photo of a curled receipt bends the text lines, and detection and recognition both degrade as the bend grows. Document unwarping flattens the page before detection so the lines are straight when they are detected and read. It is off by default.

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService({ unwarping: { enabled: true } });
await service.initialize(); // also loads the unwarping model (about 30 MB, downloaded once)

const { text, lines } = await service.recognize("/abs/path/curled-receipt.jpg");
```

Boxes in the result are in the coordinates of the image you passed in, not of the flattened page, so you can draw them on the original photo. Pass `{ unwarp: false }` to a single `recognize()` or `detect()` call to skip the stage for that image. `detect({ crop: true })` and `detect({ saveCropsTo })` cut their crops from the flattened page.

Use it for photos of paper that is not flat. Do not use it for flat scans and screenshots: the stage measures them as flat and skips them, so you pay for the model run and the image does not change.

The stage reads the page's shape twice. It keeps the correction only when the second look shows at most 95% of the first look's distortion. Otherwise it returns the input untouched, and `service.unwarp(image)` reports why: `flat`, `no-gain`, `folded`, `out-of-frame`, or `landscape`, with the measured `distortion` in degrees.

Since v6.10.0:

- `unwarping.flatLimitDegrees` sets the flat limit (default 1). Flat pages measured a median of 1.3 degrees, curled photos 5.0, so raise it to about 3 when every page goes through the stage.
- `unwarping.skipLandscape: true` leaves pages wider than tall alone; the model's input is portrait and squeezes a slide.
- `unwarping.method: "arbdr"` uses ArbDR (Apache-2.0, three models, about 95 MB) instead of UVDoc. With snow-ocr reading the pages, 130 DocUNet photos scored 0.8603 word F1 with it against 0.7794 with UVDoc, at about twice the time. Its flat check is the bend after scale and rotation are removed (default limit 2). On the synthetic curl below it read 97.4% against UVDoc's 98.2%.

Measured on `assets/receipt.jpg` (720 x 1280), default PP-OCRv6 tiny models, Apple Silicon CPU, character accuracy = 1 - Levenshtein distance / ground-truth length. The curled inputs are computed curls of that photo, not real photos of curled paper.

| Input                          | Stage off | Stage on | Stage outcome       |
| :----------------------------- | --------: | -------: | :------------------ |
| Flat original                  |     99.5% |    99.5% | skipped (`no-gain`) |
| Slight curl (bow 3% of height) |     90.1% |    90.1% | skipped (`no-gain`) |
| Curl 4%                        |     72.6% |    98.4% | unwarped            |
| Curl 5%                        |     27.9% |    97.4% | unwarped            |
| Curl 6%                        |     30.3% |    81.2% | unwarped            |
| Curl 8%                        |     29.8% |    98.2% | unwarped            |
| Curl 10%                       |     18.0% |    87.7% | unwarped            |
| Curl 14%                       |      1.0% |    96.3% | unwarped            |

Limits: one page per photo (no multi-page split); the acceptance thresholds were calibrated on the receipt fixture only; sizing the page from curve length corrects curl but leaves some perspective foreshortening on pages shot at a steep angle; React Native runs the same code path but has not been run on a device. The full option list is in the README section [Document Unwarping](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/README.md#document-unwarping).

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
