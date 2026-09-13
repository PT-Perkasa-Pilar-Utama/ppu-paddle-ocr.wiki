# WebGPU and Browser

The web entry point is `ppu-paddle-ocr/web`. Install `onnxruntime-web` alongside the package (`npm install ppu-paddle-ocr onnxruntime-web` - it's an optional peer dependency). It uses browser-native canvas (`HTMLCanvasElement` / `OffscreenCanvas`) and `fetch` for model loading, and **does not bundle OpenCV.js** - image processing runs on `canvas-native`.

## Bundler setup (Vite / Webpack / Next.js)

```ts
import { PaddleOcrService } from "ppu-paddle-ocr/web";

const service = new PaddleOcrService();
await service.initialize();

const file = document.querySelector<HTMLInputElement>("#upload")!.files![0];
const img = new Image();
img.src = URL.createObjectURL(file);
await new Promise((r) => (img.onload = r));

const canvas = document.createElement("canvas");
canvas.width = img.width;
canvas.height = img.height;
canvas.getContext("2d")!.drawImage(img, 0, 0);

const result = await service.recognize(canvas);
console.log(result.text);

await service.destroy();
```

Most bundlers handle the ONNX Runtime WASM assets automatically. If your build complains about missing `.wasm` files, see [[Troubleshooting]].

## CDN, no bundler

A complete ESM-via-CDN example is live at <https://pt-perkasa-pilar-utama.github.io/ppu-paddle-ocr/>. View the page source for the exact import map and CDN URLs.

## Web Workers

`ppu-paddle-ocr/web` runs unchanged in a dedicated worker, a shared worker, or an MV3 extension service worker. Every canvas it allocates is an `OffscreenCanvas`, so it never touches `document` or `HTMLCanvasElement` and needs no shims.

Move the whole service into the worker and transfer image bytes in, so inference never blocks the UI thread:

```ts
// worker.ts
import { PaddleOcrService } from "ppu-paddle-ocr/web";

const service = new PaddleOcrService();
const ready = service.initialize();

self.onmessage = async (event: MessageEvent<ArrayBuffer>) => {
  await ready;
  self.postMessage(await service.recognize(event.data));
};
```

```ts
// main.ts
const worker = new Worker(new URL("./worker.ts", import.meta.url), { type: "module" });
worker.onmessage = (event) => console.log(event.data.text);

const bytes = await file.arrayBuffer();
worker.postMessage(bytes, [bytes]); // transferred, not copied
```

`recognize()` also takes an `OffscreenCanvas` directly, which is what `canvas.transferControlToOffscreen()` hands the worker.

Two things to know:

- Cross-origin isolation still governs WASM threading. It is a property of the page that spawned the worker, not of the worker.
- `isWebWorker()` is exported if your own code needs to branch on the scope.

## WebGPU acceleration

On WebGPU-capable browsers (Chrome/Edge on Windows/Linux/macOS, Firefox Nightly), inference automatically runs on the GPU - typically **2-5x faster** than WASM with no code changes. The library silently falls back to WASM if WebGPU initialization fails. Pass `session.onSessionFallback` (v6.6.0+) to be told when that happens; it receives the original error.

```ts
import { isWebGpuAvailable, getDefaultWebExecutionProviders }
  from "ppu-paddle-ocr/web";

if (await isWebGpuAvailable()) {
  console.log("WebGPU supported");
}
```

### Forcing WASM

```ts
const service = new PaddleOcrService({
  session: {
    executionProviders: ["wasm"],
    graphOptimizationLevel: "all",
  },
});
```

The WASM binaries are required even when WebGPU is the primary provider - they handle graph optimization and act as the fallback path. When `ort.env.wasm.wasmPaths` is unset, pages and workers fall back to the jsDelivr copy of the exact `onnxruntime-web` version you loaded, so the binaries and the loader always agree. If you self-host the WASM artifacts, set `ort.env.wasm.wasmPaths` **before** calling `initialize()`.

## Browser extensions

In MV3 service workers and content scripts, OpenCV.js often can't load (no `eval`, CSP restrictions). `ppu-paddle-ocr/web` is the right entry point: it uses `canvas-native` exclusively.

An MV3 service worker is a worker scope, so the [Web Workers](#web-workers) notes apply there too: no `document`, no `HTMLCanvasElement`, and no shims required.

If you need image preprocessing inside an extension, use `CanvasProcessor` from `ppu-ocv/canvas-web` rather than `ImageProcessor`.

## Persisting models offline

In the browser, model files are fetched on every page load and rely on the HTTP cache. For genuine offline support:

- **Service Worker**: cache the model URLs in a `CacheStorage` instance and intercept fetches.
- **IndexedDB**: download the models once, store as `ArrayBuffer`, and pass the buffers to `PaddleOcrService` via `model.detection` / `model.recognition` / `model.charactersDictionary`.

Both approaches are compatible with `ppu-paddle-ocr/web` since all three model fields accept `ArrayBuffer`.

## Main-thread usage without a worker (v6.4+)

If you call `recognize()` on the page's main thread, the web entry now pauses ~10 ms before each recognition inference (`recognition.mainThreadYieldMs`, `0` disables) so the tab keeps painting instead of freezing. A Web Worker is still the recommended setup. With batched recognition (`recBatchSize`, default 6) the pause fires once per batch.
