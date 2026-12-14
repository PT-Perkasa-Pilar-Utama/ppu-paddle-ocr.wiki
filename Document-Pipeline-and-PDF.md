# Document Pipeline and PDF

`recognizeDocument()` (v6.8.0) reads a whole page and returns its blocks in reading order, with the page as Markdown. Tables come out as HTML and formulas as LaTeX. It is off by default, and it does not change `recognize()` or `detect()`.

## Read a page

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService({ document: { enabled: true } });
await service.initialize(); // also loads the document models (about 186 MB, cached on Node and Bun)

const page = await service.recognizeDocument(imageBuffer);
console.log(page.markdown);

for (const block of page.blocks) {
  if (block.type === "table") console.log(block.html, block.cells);
  if (block.type === "formula") console.log(block.latex);
}
await service.destroy();
```

`blocks` is a union on `type`: `"text"`, `"heading"`, `"code"`, `"figure"`, `"table"`, and `"formula"`. Check `type` before you read a field that only one kind has. Boxes are in the coordinates of the image you passed in, and `rotation` is how far the page was turned counter-clockwise to make it upright (a page lying a quarter turn clockwise gives 90). `orient()` gives the same value alone, without layout or recognition; see [[Getting Started]].

For one page without a service to manage, use `ocrDocument(image, options)`. For many pages, `batchRecognizeDocument()` and `batchRecognizeDocumentStream()` take the same controls as `batchRecognize()`.

## Stages

| Stage                                   | Model                       |   Size | Turn off with                |
| :-------------------------------------- | :-------------------------- | -----: | :--------------------------- |
| Page orientation                        | PP-LCNet_x1_0_doc_ori       |   7 MB | `orientation: false`         |
| Straighten a tilted page                | none                        |      - | `deskew: false`              |
| Layout and reading order                | PP-DocLayoutV3              | 130 MB | always on                    |
| Formulas to LaTeX                       | pix2text-mfr int8           |  41 MB | `formulas: false`            |
| Upside-down text lines                  | PP-LCNet_x0_25_textline_ori |   1 MB | `textlineOrientation: false` |
| Tables as HTML                          | SLANet_plus                 |   8 MB | `tables: false`              |
| More accurate tables                    | SLANeXt_wired, RT-DETR-L    | 497 MB | on with `tables: "accurate"` |

PP-DocLayoutV4 (v6.9.0, 134 MB) can replace PP-DocLayoutV3 with `model: { layout: LAYOUT_V4_MODEL_URL }`. V3 stays the default because the table stage passes fewer checks after V4: 81 of 105 against 87 with V3, on 20 benchmark table pages that were not used for tuning.

Since v6.10.0 the formula model is pix2text-mfr with int8 weights and a decoder cache, about 15 times faster per formula than the 118 MB fp32 files, at the same accuracy on 315 OmniDocBench formulas. A `model.formulaDecoder` given without `model.formulaDecoderWithPast` decodes without a cache.

Set a stage to `false` in the constructor to skip its download, or in one call to skip it for that page. Asking a call for a stage that was not loaded throws. `downloadModels({ document: true })` fills the cache for CI or a Docker build, and `downloadModels({ accurateTables: true })` adds the large table models.

## PDF input

PDF input lives in `ppu-paddle-ocr/pdf` and needs one more package:

```bash
npm install @embedpdf/pdfium
```

```ts
import { recognizePdf, recognizePdfStream } from "ppu-paddle-ocr/pdf";

const pages = await recognizePdf(service, pdfBytes);
for await (const page of recognizePdfStream(service, pdfBytes, { dpi: 150 })) {
  console.log(page.pageNumber, page.source, page.markdown);
}
```

The PDF's own text is used where it can be trusted, and OCR reads what it does not cover, so a scan with a digital stamp keeps both. `source` is `"text-layer"` or `"ocr"`. Set `textLayer: "never"` to use OCR only, and `password` for an encrypted file. Pages render at `dpi` (default 200). `recognizePdf()` also finds headers and footers that repeat across pages; they stay out of `markdown` unless you set `includeFurniture: true`.

`pages: [5, 6, 7]` (v6.10.0) reads only those pages, from 1, in the order given, so several processes can share one PDF. Use `countPdfPages()` to split it. Header and footer labels and heading levels need every page, so merge the parts read by `recognizePdfStream()` and call `finishPages(pages)` once:

```ts
import { countPdfPages, finishPages, recognizePdfStream } from "ppu-paddle-ocr/pdf";

const parts = [];
for await (const page of recognizePdfStream(service, pdfBytes, { pages: [1, 2, 3] })) parts.push(page);
// ...the other processes' pages, in page order
const pages = finishPages(parts);
```

A wrapper passed instead of the service can return more fields than a document page; each yielded page keeps them, typed as `PdfPage<T>`.

## A second OCR engine inside the pipeline

`recognizeDocument()` and `recognizeDocumentPage()` take two hooks (v6.10.0):

```ts
await service.recognizeDocument(image, {
  // After orientation, unwarping and layout. A line with text keeps it; the others are recognized.
  textLines: async ({ canvas, sameFrame, regions, formulasRead }) => [{ box }, { box, text, confidence }],
  // false reads the formula region as text.
  readFormula: ({ region, regions, sameFrame }) => true,
});
```

`canvas` is the page text is read from, with the formulas that were read painted over. `sameFrame` is true when the page was not turned, straightened or flattened, so boxes found on the input image still fit. Lines on known text or on a formula that was read are dropped.

## Other scripts, right-to-left, and vertical text

`document.scripts` lists more readers. Each one reads every line, and each line keeps its best reading, judged by confidence and length:

```ts
new PaddleOcrService({ document: { enabled: true, scripts: ["v5-arabic-mobile", "hebrew"] } });
```

- Each entry is a model preset name, or `"hebrew"`. Each one loads one more model.
- Arabic and Hebrew text come out in reading order, and numbers and Latin words inside them keep their own order.
- `"hebrew"` loads the light-svtrv2small model of [Rivok/paddleocr-hebrew](https://huggingface.co/Rivok/paddleocr-hebrew) (about 55 MB, Apache-2.0). It is not a PaddleOCR model.
- Vertical Japanese and Chinese are read column by column from the right, and since v6.12.0 so is a short vertical line beside horizontal text, such as a title or a two-character label. The default models have no kana, so read Japanese with `model: MODEL_PRESETS["v5-mobile"]`.

See [[Multilingual Setup]] for the presets.

## Accuracy

On olmOCR-bench (allenai/olmocr f7cfe4c), split by document before any tuning, the mean of the category scores was 65.8% on 693 pages never used to tune the pipeline. Scans of old handwritten pages score lowest (19.6%), because no model here reads handwriting.

## Limits

- There is no handwriting, chart, or seal-text model.
- A table without ruled lines can lose columns. Text outside every layout region is kept, in blocks labelled `"unassigned"`.
- A formula longer than 256 tokens is read as plain text.
- An upside-down page of Hebrew is not turned, because the orientation model takes it for upright.
- Results are not cached, unlike those of `recognize()`.

## From the terminal and the REST server

```bash
ppu-paddle-ocr document report.pdf -o report.md
ppu-paddle-ocr download-models --document
```

See [[Command-Line Interface]] for the flags, and [[Docker and REST API]] for `POST /v1/document`.
