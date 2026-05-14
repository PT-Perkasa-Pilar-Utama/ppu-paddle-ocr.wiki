# Receipt and Document OCR

The library is tuned for receipts, invoices, ID cards, and scanned documents. This guide covers the practical knobs you'll reach for when accuracy isn't quite where you want it.

## A good baseline

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService({
  recognition: { strategy: "per-line" },  // default — best accuracy/speed
  processing:  { engine: "opencv" },      // default — sharper detection boxes
});

await service.initialize();
const { text, lines } = await service.recognize("./receipt.jpg");
```

`per-line` + `opencv` measured **99.22% accuracy** on the bundled receipt benchmark.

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
| `per-box`    | When line grouping is wrong and you want each detected region scored independently. |
| `per-line`   | **Default.** Best accuracy/speed mix for receipts and forms.                  |
| `cross-line` | High-throughput pipelines where you'll accept ~1–3% accuracy drop for fewer inferences. |

Override at call time without re-initializing:

```ts
await service.recognize(image, { strategy: "cross-line" });
```

## Reading lines and boxes

```ts
const { lines } = await service.recognize(receipt);

for (const line of lines) {
  console.log(line.text, line.boxes.length);
  for (const box of line.boxes) {
    console.log(box.text, box.score, box.box);
  }
}
```

`box.box` gives the quadrilateral corners — useful for highlighting fields on top of the original image.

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
