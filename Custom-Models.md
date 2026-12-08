# Custom Models

The default models (PP-OCRv6 tiny) cover most cases; the small/medium tiers add the full 50+ language dictionary. Reach for other models when you need higher accuracy, faster inference on specific hardware, or recognition of domain-specific glyphs.

## Presets: the catalogue

Every pre-converted bundle is a named export - pass it as `model` and skip URL bookkeeping:

```ts
import { PaddleOcrService, V6_TINY_MODEL, V5_EN_SERVER_MODEL } from "ppu-paddle-ocr";

// smaller/faster v6 variant
const fast = new PaddleOcrService({ model: V6_TINY_MODEL });

// server-grade v5 English for maximum accuracy
const accurate = new PaddleOcrService({ model: V5_EN_SERVER_MODEL });
```

The catalogue spans `V6_TINY_MODEL` (default) / `V6_SMALL_MODEL` / `V6_MEDIUM_MODEL`, the v5 mobile/server/INT8 English variants, per-language v5 models (see [[Multilingual Setup]]), and v3/v4 legacy bundles. List them from the CLI with `ppu-paddle-ocr models --json`.

## Server-grade models

PP-OCRv5 ships in **mobile** and **server** variants. Server models are several times larger but noticeably more accurate on small text and unusual fonts.

```ts
const BASE = "https://huggingface.co/snowfluke/ppu-paddle-ocr-models/resolve/main";

const service = new PaddleOcrService({
  model: {
    detection: `${BASE}/detection/PP-OCRv5_server_det_infer.onnx`,
    recognition: `${BASE}/recognition/PP-OCRv5_server_rec_infer.onnx`,
    charactersDictionary: `${BASE}/recognition/ppocrv5_dict.txt`,
  },
});
```

These are the files `V5_EN_SERVER_MODEL` loads: the general v5 server recognizer with the full `ppocrv5_dict.txt`. There is no English-only v5 server recognizer.

You can mix-and-match - e.g., mobile detection + server recognition if detection is fine but recognition needs the upgrade.

## INT8 quantization

Dynamically quantizing the recognition model's transformer MatMul ops to INT8 yields **20-50% speedup** on:

- x86-64 CPUs with VNNI (most Intel from Ice Lake, AMD Zen 4+)
- WebAssembly (browsers, Cloudflare Workers, etc.)

Measured accuracy on the bundled benchmark: **99.22% -> 99.22%** (no loss).

**Apple Silicon (M-series) is the exception.** The FP32 NEON/Accelerate kernels outperform the INT8 MLAS path. Stick with FP32 on macOS ARM64.

### Quantize a model

```bash
pip install onnxruntime onnx sympy
python examples/quantize-onnx.py /path/to/en_PP-OCRv5_mobile_rec_infer.onnx
# emits en_PP-OCRv5_mobile_rec_infer_int8.onnx
```

Use it:

```ts
const service = new PaddleOcrService({
  model: {
    recognition: "https://example.com/en_PP-OCRv5_mobile_rec_infer_int8.onnx",
  },
});
```

Pre-quantized INT8 `.ort` variants are available in the [models repo](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models).

## Bring your own model

Custom PaddlePaddle models need to be converted to ONNX first. See [examples/convert-onnx.ipynb](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/examples/convert-onnx.ipynb) for a runnable notebook.

Once converted, point the service at the files (paths, URLs, or `ArrayBuffer`s):

```ts
const service = new PaddleOcrService({
  model: {
    detection: "./models/custom-det.onnx",
    recognition: "https://example.com/models/custom-rec.onnx",
    charactersDictionary: dictArrayBuffer,
  },
});
```

## Unwarping model

Document unwarping loads its own model, only when `unwarping: { enabled: true }` is set. The default is `UNWARPING_MODEL_URL` (`https://huggingface.co/snowfluke/ppu-paddle-ocr-models/resolve/main/correction/UVDoc_grid.onnx`, 31,587,333 bytes). Override it with `model.unwarping`, a path, URL, or `ArrayBuffer`:

```ts
const service = new PaddleOcrService({
  unwarping: { enabled: true },
  model: { unwarping: "./models/UVDoc_grid.onnx" },
});
```

The model must take a `[1, 3, 712, 488]` image and return the deformation grid as `[1, 2, rows, columns]`. The stock PaddleOCR `UVDoc.onnx` returns a corrected image and is rejected. `examples/export-unwarping-grid-onnx.py` in the repo cuts it at the grid and leaves the weights unchanged. See [[Receipt and Document OCR]] for when to enable the stage.

With `unwarping.method: "arbdr"` (v6.10.0) the stage loads ArbDR's three models instead, from `ARBDR_MODEL`. Override them with `model.arbdrLnet`, `model.arbdrCnet` and `model.arbdrFnet`; `model.unwarping` is the UVDoc file and throws with ArbDR. `downloadModels({ arbdr: true })` caches them.

## Document pipeline models

Each model of the document pipeline can be replaced through `model`, as a path, URL, or `ArrayBuffer`: `layout`, `orientation`, `textlineOrientation`, `table`, `accurateTable`, `tableCells`, `formulaEncoder`, `formulaDecoder`, `formulaDecoderWithPast`, and `formulaTokenizer`. The default links are in `DOCUMENT_MODEL_URLS` and `ACCURATE_TABLE_MODEL`, and the Hebrew reader's in `HEBREW_MODEL`. See [[Document Pipeline and PDF]].

## One model on another device

`sessions` (v6.10.0) sets ONNX Runtime options for one model, by its key in `model`, over `session`. Fixed-shape models such as layout and unwarping get faster on CUDA, while models fed text lines of many widths get slower:

```ts
new PaddleOcrService({
  session: { executionProviders: ["cpu"] },
  sessions: { layout: { executionProviders: ["cuda"] }, unwarping: { executionProviders: ["cuda"] } },
});
```

The recognizers of `document.scripts` count as `recognition`, both formula decoder files as `formulaDecoder`, and ArbDR's three files as `unwarping`. When one model's providers fail, the fallback changes only the list that model used.

## Hot-swapping models

```ts
await service.changeDetectionModel("./models/new-det.onnx");
await service.changeRecognitionModel("./models/new-rec.onnx");
await service.changeTextDictionary("./models/new-dict.txt");
```

Useful for multi-tenant servers where each tenant has their own fine-tuned recognizer.

## Known limitations

- **Tables**: `recognize()` detects the text inside cells but does not keep the rows and columns. Use `recognizeDocument()` to get tables as HTML. See [[Document Pipeline and PDF]].
- **Math formulas**: not supported by the standard recognition models.
- **Hand-writing**: PP-OCR models are trained primarily on printed text; cursive and rough handwriting will score poorly.
