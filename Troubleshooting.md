# Troubleshooting

Common issues, ordered roughly by how often people hit them.

## CLI: `ERR_MODULE_NOT_FOUND: onnxruntime-node`

A `bunx`/`npx ppu-paddle-ocr` run crashes importing `onnxruntime-node`. This is
a **stale runner cache** — the package was cached before `onnxruntime-node`
became an auto-installed optional dependency, so the cached copy lacks it.

```bash
bun pm cache rm        # clears Bun's install cache + cached bunx packages
# or pin a version (fresh cache key):
bunx ppu-paddle-ocr@latest recognize receipt.jpg
```

A fresh install on any other machine already works. See the [[Command-Line Interface]] page for the
full command reference.

## "ENOENT" or hang on first `initialize()` (Node/Bun)

The library downloads default models to `~/.cache/ppu-paddle-ocr` on first run. If you're behind a corporate proxy or running offline, that download fails.

**Warm the cache once with network access:**

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";
await PaddleOcrService.downloadModels();
```

For Docker / CI, run that in the image build step. The cache directory:

| OS      | Path                                        |
| :------ | :------------------------------------------ |
| macOS   | `~/.cache/ppu-paddle-ocr`                   |
| Linux   | `~/.cache/ppu-paddle-ocr`                   |
| Windows | `C:\Users\<username>\.cache\ppu-paddle-ocr` |

## Browser: "Failed to load WASM" / missing `.wasm` files

ONNX Runtime needs its WASM artifacts at a URL it can `fetch`. Most bundlers handle this, but some (Next.js App Router, strict CSP setups) don't.

```ts
import * as ort from "onnxruntime-web";

ort.env.wasm.wasmPaths = "/ort/";  // serve the .wasm files from /public/ort/

// then construct the service
const service = new PaddleOcrService();
await service.initialize();
```

Set `wasmPaths` **before** `initialize()`.

## Inference is slower than expected

Check, in order:

1. **Are you re-initializing per request?** `new PaddleOcrService()` + `initialize()` is the slow part. Reuse one instance per process.
2. **Strategy**: switch from `per-box` → `per-line` → `cross-line` for higher throughput. See [[Receipt and Document OCR]].
3. **WebGPU available but not used?** Check `await isWebGpuAvailable()`. If it returns false, your browser/OS doesn't support it.
4. **INT8 on Apple Silicon**: INT8 is slower than FP32 on M-series chips. Use FP32. See [[Custom Models]].
5. **Engine**: `canvas-native` is lighter to load but `opencv` produces slightly tighter detection boxes. The speed delta on small images is small.

## Garbled output, off-by-one characters

Your custom dictionary likely has no trailing newline. The decoder treats the last line as the CTC blank token; without the trailing newline, every character is decoded shifted by one.

Fix: ensure the file ends with `\n`.

```bash
# Quick check
tail -c 1 my-dict.txt | xxd     # should show 0a
```

## "OpenCV not initialized" in a browser extension

`ppu-paddle-ocr/web` doesn't bundle OpenCV.js — it uses `canvas-native`. Make sure you're importing from `/web`, not the main entry point:

```ts
import { PaddleOcrService } from "ppu-paddle-ocr/web";  // ✓
// not: import { PaddleOcrService } from "ppu-paddle-ocr";
```

If you also use `ppu-ocv` for preprocessing, import from `ppu-ocv/canvas-web` for extensions.

## Memory grows over time

Each `recognize()` call allocates canvas buffers. The library releases them, but if you're holding references to the result's `boxes` or rendering them onto canvases, those won't be GC'd until you drop them.

If you're done with the service entirely (e.g., a one-shot script), call `await service.destroy()` to release the ONNX session.

## Empty result on a clearly readable image

1. **Resolution too low.** Detection's `maxSideLength` defaults to 640 — text smaller than ~12px after that downscale won't be detected. For tiny text, increase `maxSideLength` to 960 or 1280.
2. **Contrast too low.** Run a `.grayscale().blur()` preprocessing pass (see [[Receipt and Document OCR]]).
3. **Wrong script.** The default models are English; non-Latin text won't recognize even if detected. See [[Multilingual Setup]].

## Still stuck

- File an issue: <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/issues>
- Slack: <https://join.slack.com/t/ppupaddleocrcommunity/shared_invite/zt-3uzp1uuma-lrkEq8OYBYhGdUtzRoVmUg>

Include runtime + version (`node -v`, `bun -v`, browser), OS, and a minimal repro.
