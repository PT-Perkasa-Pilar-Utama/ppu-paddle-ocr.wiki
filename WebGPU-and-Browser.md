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

## WebGPU acceleration

On WebGPU-capable browsers (Chrome/Edge on Windows/Linux/macOS, Firefox Nightly), inference automatically runs on the GPU - typically **2-5x faster** than WASM with no code changes. The library silently falls back to WASM if WebGPU initialization fails.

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

The WASM binaries are required even when WebGPU is the primary provider - they handle graph optimization and act as the fallback path. If you self-host the WASM artifacts, set `ort.env.wasm.wasmPaths` **before** calling `initialize()`.

## Browser extensions

In MV3 service workers and content scripts, OpenCV.js often can't load (no `eval`, CSP restrictions). `ppu-paddle-ocr/web` is the right entry point: it uses `canvas-native` exclusively.

If you need image preprocessing inside an extension, use `CanvasProcessor` from `ppu-ocv/canvas-web` rather than `ImageProcessor`.

## Persisting models offline

In the browser, model files are fetched on every page load and rely on the HTTP cache. For genuine offline support:

- **Service Worker**: cache the model URLs in a `CacheStorage` instance and intercept fetches.
- **IndexedDB**: download the models once, store as `ArrayBuffer`, and pass the buffers to `PaddleOcrService` via `model.detection` / `model.recognition` / `model.charactersDictionary`.

Both approaches are compatible with `ppu-paddle-ocr/web` since all three model fields accept `ArrayBuffer`.
