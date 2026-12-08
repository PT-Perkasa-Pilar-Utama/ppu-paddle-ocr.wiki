# Troubleshooting

Common issues, ordered roughly by how often people hit them.

## `onnxruntime-node` not found

Since v6.0.1, `onnxruntime-node` is an **optional peer dependency** - it is not
installed automatically (keeping the base install ~45MB instead of ~317MB).
Install it alongside the package:

```bash
npm install ppu-paddle-ocr onnxruntime-node
# zero-install CLI runs need both packages:
npx -p onnxruntime-node -p ppu-paddle-ocr ppu-paddle-ocr recognize receipt.jpg
```

The same applies per target: `onnxruntime-web` for browsers,
`onnxruntime-react-native` for mobile. See the [[Command-Line Interface]] page
for the full command reference.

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

Each file lands in a subdirectory named after a digest of its source URL, so two
models that share a file name never collide, and pointing a model at a different
host downloads it again rather than reading the old host's copy.

## `HTTP 429 Too Many Requests` while downloading models

The default models download from the Hugging Face mirror, which rate-limits by IP address. Shared addresses such as CI runners hit that limit first.

Since v6.6.0 a failed download waits for the host's `Retry-After` header, capped at 60 seconds, before it retries. If every retry still fails, Node and Bun can fall back to the GitHub copy of the models repo, which serves the same files:

```bash
PPU_PADDLE_OCR_MODEL_MIRROR=1 bun run your-script.ts
```

The fallback is off by default. GitHub LFS bandwidth is a monthly budget that every download draws on, so turn it on only where your request volume is small and known, such as CI. It never rewrites a model URL you pass yourself.

In CI, caching `~/.cache/ppu-paddle-ocr` between runs avoids the download entirely.

## Browser: "No 'Access-Control-Allow-Origin' header is present" on a model URL

Read this one carefully, because the message names the wrong thing. Some hosts
answer a model request with `404` when the request carries a referer from an
origin they blocklist. A 404 response has no CORS headers, so the browser
reports the missing header rather than the status that is missing it. It is a
hotlink block, not a CORS misconfiguration, and not COEP either: cors-mode
requests are exempt from `require-corp`.

Confirm it in one step. Open the model URL directly in a new tab: if it
downloads, the URL and the host are fine and the referer is the difference.

Send no referer from the page. This works on every version, and also covers
the other cross-origin fetches your page makes:

```html
<meta name="referrer" content="no-referrer" />
```

or as a response header, which also covers requests the meta tag misses:

```
Referrer-Policy: no-referrer
```

The default policy is not enough: `strict-origin-when-cross-origin` still sends
the bare origin, and an origin is what gets blocklisted.

The library asks for `no-referrer` on its own model downloads as well, so on a
current version the page-level header is belt and braces rather than the fix.

## Web Worker: "document is not defined" / "HTMLCanvasElement is not defined"

A worker scope exposes neither global. Older versions of this package called
`document.createElement("canvas")` and tested `image instanceof HTMLCanvasElement`,
so both threw on the first `recognize()` inside a worker.

Update the package and delete any shim like this one:

```ts
// no longer needed - remove it
self.HTMLCanvasElement ??= class HTMLCanvasElement {};
self.document ??= { createElement: () => new OffscreenCanvas(300, 150) };
```

Canvas allocation now goes through `OffscreenCanvas`. See [[WebGPU and Browser]]
for the worker setup.

## Browser: "Failed to load WASM" / missing `.wasm` files

ONNX Runtime needs its WASM artifacts at a URL it can `fetch`. When you leave
`ort.env.wasm.wasmPaths` unset, the web build falls back to the jsDelivr copy of
the `onnxruntime-web` version you loaded. That covers most bundlers, but some
(Next.js App Router, strict CSP setups, air-gapped deploys) need the files
served from your own origin.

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
2. **Strategy**: switch from `per-box` -> `per-line` -> `cross-line` for higher throughput. See [[Receipt and Document OCR]].
3. **WebGPU available but not used?** Check `await isWebGpuAvailable()`. If it returns false, your browser/OS doesn't support it.
4. **INT8 on Apple Silicon**: INT8 is slower than FP32 on M-series chips. Use FP32. See [[Custom Models]].
5. **Engine**: `canvas-native` is lighter to load but `opencv` produces slightly tighter detection boxes. The speed delta on small images is small.
6. **Did a GPU provider fall back to CPU?** With `executionProviders: ["cuda", "cpu"]`, a CUDA session that fails to build is rebuilt on CPU without throwing. Pass `session.onSessionFallback` (v6.6.0+) to find out. It receives the original error, once for each model session that fell back. To put only some models on the GPU, use `sessions` (v6.10.0); see [[Custom Models]].

## Garbled or missing text on a photo of curled or tilted paper

Curved text lines degrade both detection and recognition, and a larger model does not fix that. Enable document unwarping, which flattens the page before detection:

```ts
const service = new PaddleOcrService({ unwarping: { enabled: true } });
```

If the result is unchanged, check what the stage did with `await service.unwarp(image)`. A `{ status: "skipped", reason }` result means the input was read as it was: `flat` (under 1 degree of distortion), `no-gain` (the second prediction did not measure at most 95% of the first one's distortion), `folded` (the predicted grid crosses itself), or `out-of-frame` (most of the page lies outside the photo). The stage handles one page per photo. See [[Receipt and Document OCR]].

## "Unwarping is not available on this service"

A call passed `unwarp: true` to a service that was built without the stage. The model loads only during `initialize()`, so set the option in the constructor:

```ts
const service = new PaddleOcrService({ unwarping: { enabled: true } });
await service.initialize();
```

On the CLI, pass `--unwarp`. `--model-unwarping` alone is a usage error (exit code 2).

## Garbled output, off-by-one characters

**On v6.5.1 or earlier**, a custom dictionary file without a final newline decodes every character shifted by one. Upgrade to v6.6.0, which aligns the dictionary to the model however its first and last lines are laid out, or make sure the file ends with `\n`:

```bash
# Quick check
tail -c 1 my-dict.txt | xxd     # should show 0a
```

**On v6.6.0 or later**, shifted output means the dictionary does not belong to the recognition model. Load the dictionary that ships with that model; see [[Custom Models]].

## "OpenCV not initialized" in a browser extension

`ppu-paddle-ocr/web` doesn't bundle OpenCV.js - it uses `canvas-native`. Make sure you're importing from `/web`, not the main entry point:

```ts
import { PaddleOcrService } from "ppu-paddle-ocr/web";  // correct
// not: import { PaddleOcrService } from "ppu-paddle-ocr";
```

If you also use `ppu-ocv` for preprocessing, import from `ppu-ocv/canvas-web` for extensions.

## Memory grows over time

Each `recognize()` call allocates canvas buffers. The library releases them, but if you're holding references to the result's `boxes` or rendering them onto canvases, those won't be GC'd until you drop them.

If you're done with the service entirely (e.g., a one-shot script), call `await service.destroy()` to release the ONNX session.

## Empty result on a clearly readable image

1. **Resolution too low.** Detection's `maxSideLength` defaults to `"auto"` (scales the cap with the input, at least 960). Text smaller than ~10px after downscale won't be detected; pin a higher fixed value for very small text on mid-size images.
2. **Contrast too low.** Run a `.grayscale().blur()` preprocessing pass (see [[Receipt and Document OCR]]).
3. **Unsupported script.** The default v6 models cover 50+ languages, but a specialist script may still do better with its dedicated per-language model. See [[Multilingual Setup]].
4. **Detection finds regions but recognition returns nothing?** Run `service.detect(image)` (or `ppu-paddle-ocr detect img.jpg`) to see the boxes - if boxes exist, the problem is on the recognition side (script/model); if not, it's detection tuning.

## Still stuck

- File an issue: <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/issues>
- Slack: <https://join.slack.com/t/ppupaddleocrcommunity/shared_invite/zt-3uzp1uuma-lrkEq8OYBYhGdUtzRoVmUg>

Include runtime + version (`node -v`, `bun -v`, browser), OS, and a minimal repro.
