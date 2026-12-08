# Docker and REST API

When the consumer isn't a JS/TS program - another language, a different service,
or you just want a language-agnostic HTTP boundary - run **`apps/serve`**: a
production-grade REST API around the library (Hono + Bun), shipped as a Docker
image with the models pre-baked.

For embedding the SDK in your own code use [[Getting Started]]; for a one-shot
terminal command use the [[Command-Line Interface]].

## Run it

### Published image (no clone)

Models are pre-baked, so there's zero cold-start download:

```bash
docker run -p 8080:8080 ghcr.io/pt-perkasa-pilar-utama/ppu-paddle-ocr/serve:latest
curl -F file=@receipt.jpg http://localhost:8080/v1/ocr
```

Images publish to GitHub Container Registry on each release (slimmed with
docker-slim). GPU users build the CUDA image from `Dockerfile.cuda`. Configure
with `-e` env vars (see [Configuration](#configuration)).

### From source

```bash
cd apps/serve
bun install
cp .env.example .env          # optional - sane defaults otherwise
bun run dev                   # watch mode on http://localhost:8080
```

Or build the image yourself, from the **repo root** (the build context):

```bash
docker compose -f apps/serve/docker-compose.yml up --build
```

Open **http://localhost:8080/docs** for the interactive Scalar API reference.

## Why a service (vs. the SDK)

The library is a building block; this wraps it as something you'd be comfortable
running in production: one warmed `PaddleOcrService` shared behind a **bounded
inference queue** (no OOM, no VRAM blow-up), graceful lifecycle, optional bearer
auth, rate limiting and IP rules, Prometheus metrics, and an OpenAPI spec.

## Endpoints

| Method | Path                      | Purpose                                                        |
| :----- | :------------------------ | :------------------------------------------------------------- |
| POST   | `/v1/ocr`                 | Sync OCR - `multipart/form-data` (`file`) or JSON `{ source }` |
| POST   | `/v1/detect`              | Detection only - boxes, no recognition (same input as `/v1/ocr`) |
| POST   | `/v1/document`            | Image or PDF to Markdown and blocks (needs `DOCUMENT_ENABLED=true`) |
| POST   | `/v1/ocr/batch`           | Sync batch - JSON `{ sources: string[] }`                      |
| POST   | `/v1/ocr/stream`          | SSE - one event per image as it finishes                       |
| POST   | `/v1/ocr/async`           | Enqueue a batch -> `202 { taskId }`                            |
| GET    | `/v1/tasks/:id`           | Task status                                                    |
| GET    | `/v1/tasks/:id/result`    | Task result (`409` until done)                                 |
| DELETE | `/v1/tasks/:id`           | Cancel a task                                                  |
| GET    | `/v1/models`              | Engines, strategies, defaults                                  |
| GET    | `/health` / `/ready`      | Liveness / readiness (`200` once warmed)                       |
| GET    | `/metrics`                | Prometheus                                                     |
| GET    | `/docs` / `/openapi.json` | Scalar UI / spec                                               |

### Input

`POST /v1/ocr` takes `multipart/form-data` with a `file` field, or JSON:

```jsonc
{
  "source": "data:image/jpeg;base64,...",  // data: URI, or an allowlisted https URL
  "strategy": "per-line",                 // per-box | per-line | cross-line
  "flatten": false,
  "engine": "opencv",                     // opencv | canvas-native
  "minimumConfidence": 0.5                // 0..1, overrides MIN_CONFIDENCE for this request (serve 0.4.0+)
}
```

`minimumConfidence` also works as a multipart form field and on the batch, stream, and async bodies. `0` disables the filter for that request.

JSON bodies are typed (serve 0.5.0+): send `minimumConfidence` as a number and `flatten` / `settle` as booleans, not as quoted strings. Multipart form fields are strings by nature and are coerced.

`source` must be a `data:` URI or an `https` URL whose host is in
`SOURCE_URL_ALLOWLIST` (empty = https disabled). **Local filesystem paths are
rejected** and URL fetches refuse redirects, so the API never reads arbitrary
host files or gets steered off-allowlist. Uploads are sniffed by magic bytes;
non-images get a `400`, not a `500`. An allowlisted host that cannot be reached
(DNS, TLS, refused, or a redirect) is a `502` naming the host, and malformed
JSON is a `400` in the usual error envelope (serve 0.5.0+).

`POST /v1/detect` takes the same input (`file` or `{ source, engine? }`;
`strategy`/`flatten` don't apply) and returns
`{ boxes: [{ x, y, width, height }] }` - detection inference only, no
recognition. Its `metadata` carries `speed`, `count`, and `engine`.

```bash
curl -F file=@receipt.jpg http://localhost:8080/v1/detect
```

### Response envelope

Every JSON response carries the request id (also in the `X-Request-Id` header):

```jsonc
// success
{
  "status": "success",
  "version": "0.2.0",
  "metadata": { "id": "<request-id>", "speed": 0.27, "confidence": 0.95, "engine": "opencv", "strategy": "per-line" },
  "data": { "text": "...", "lines": [ ... ], "confidence": 0.95 }
}
// error
{ "status": "error", "version": "0.2.0", "data": { "message": "...", "requestId": "<request-id>" } }
```

`/metrics` is the only exception (Prometheus text).

## Configuration

Set via `-e` (Docker) or `.env`. Full annotated list in `apps/serve/.env.example`.

| Var                                                   | Default            | Notes                                                               |
| :---------------------------------------------------- | :----------------- | :------------------------------------------------------------------ |
| `API_ENV`                                             | `development`      | `development` \| `production`                                       |
| `PORT` / `HOST`                                       | `8080` / `0.0.0.0` |                                                                     |
| `SECRET_KEY`                                          | -                  | If set, `Bearer <key>` required on `/v1/*` (`openssl rand -hex 32`) |
| `IP_WHITE_LIST` / `IP_DENY_LIST`                      | `*` / -            | Comma lists; `*` allows all (deny still applies)                    |
| `CORS_ORIGINS`                                        | `*`                | Comma list or `*`                                                   |
| `DOCS_ENABLED`                                        | `true`             | Serve `/docs` + `/openapi.json`                                     |
| `RATE_LIMIT_ENABLED`                                  | `true`             | Fixed-window per client IP on `/v1/*`                               |
| `RATE_LIMIT_PER_WINDOW` / `RATE_LIMIT_WINDOW_SECONDS` | `120` / `60`       | `429` + `Retry-After` past the limit                                |
| `REQUEST_TIMEOUT_SECONDS`                             | `30`               |                                                                     |
| `MAX_UPLOAD_BYTES`                                    | `10485760`         | Per-image cap (10 MiB)                                              |
| `MAX_BATCH_IMAGES`                                    | `32`               |                                                                     |
| `EXECUTION_PROVIDERS`                                 | `cpu`              | Comma list, e.g. `cuda,cpu`                                         |
| `DEFAULT_STRATEGY`                                    | `per-line`          | `per-box` \| `per-line` \| `cross-line`                             |
| `DEFAULT_ENGINE`                                      | `opencv`           | `opencv` \| `canvas-native`                                         |
| `UNWARPING_ENABLED`                                   | `false`            | Load the unwarping model at startup; flatten curled pages (+300 ms per image) |
| `MIN_CONFIDENCE`                                      | `0.5` (library)    | Drop recognized items below this confidence; `0` disables           |
| `MAX_SIDE_LENGTH`                                     | `auto` (library)   | Detection size cap in px, or `auto` (scales with the input)         |
| `MODEL_DETECTION` / `MODEL_RECOGNITION` / `MODEL_DICT`| default v6 tiny    | Override model sources                                              |
| `MAX_CONCURRENCY`                                     | `0` (auto)         | Auto = 1 on an accelerator, 4 on CPU                                |
| `MAX_QUEUE_DEPTH`                                     | `100`              | Excess inferences get `429` + `Retry-After`                         |
| `TASK_TTL_SECONDS`                                    | `600`              | Async task retention                                                |
| `SOURCE_URL_ALLOWLIST`                                | -                  | Comma list of allowed https hosts                                   |

## Notes and limits

- **Documents and PDFs.** `POST /v1/document` takes an image or a PDF, as a `file` upload or JSON `{ source }`, and returns `{ pages }` with each page's `markdown`, `text`, `blocks`, and `rotation`. The options are `engine`, `orientation`, `textlineOrientation`, `tables`, `formulas`, `includeFurniture`, `unwarp`, and `password`. Start the server with `DOCUMENT_ENABLED=true` to load the models (about 186 MB, downloaded on the first start, because the Docker images do not include them); without it, the route answers `400`. A PDF that is damaged, locked, or longer than `MAX_PDF_PAGES` (default 8) also gets a `400`. A page takes about 3 seconds on a laptop CPU, so raise `REQUEST_TIMEOUT_SECONDS` together with `MAX_PDF_PAGES`. `GET /v1/models` reports `document.enabled`. See [[Document Pipeline and PDF]].
- **Document unwarping.** Start the server with `UNWARPING_ENABLED=true` to load the unwarping model (about 30 MB) at startup; every request then flattens curled, folded, or tilted pages before detection. Send `"unwarp": false` to skip the stage for one request. `"unwarp": true` on a server started without `UNWARPING_ENABLED` returns a `400` that names the setting. The field works on `/v1/ocr`, `/v1/detect`, and the batch, stream, and async endpoints (JSON field or multipart form field), boxes stay in the coordinates of the image you sent, and `GET /v1/models` reports `unwarping.enabled`. See [[Receipt and Document OCR]] for what the stage does and costs. The playground has a "Page unwarping" checkbox.
- **Concurrency.** Single-image OCR flows through the shared queue; batch
  endpoints use `batchRecognize`'s own bounded concurrency.
- **Async tasks are in-memory** (per-instance). For multi-replica deployments,
  swap the `TaskStore` for Redis/BullMQ behind the same interface.
- **GPU** is the win for the CUDA image; on CPU, ONNX Runtime already saturates
  cores, so concurrency mainly bounds memory.
- The app imports the library from source via a tsconfig path, so dev needs no
  build step. It's a standalone package, kept out of the library's publish path.

Full details and architecture live in the
[`apps/serve` README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/apps/serve/README.md).
