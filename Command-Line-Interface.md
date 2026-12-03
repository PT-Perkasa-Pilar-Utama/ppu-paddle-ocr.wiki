# Command-Line Interface

`ppu-paddle-ocr` ships a `bin`, so you can OCR an image without writing a single
line of code. It exposes the **entire** library surface - single-image,
batch, and streaming recognition, detection-only boxes, plus model-cache
management - and runs via `bunx` / `npx`.

```bash
bunx ppu-paddle-ocr recognize receipt.jpg
```

```text
ALFAMART ARTHA GADING N / 081294665105
PT.SUMBER ALFARIA TRIJAYA, TBK
ALFA TOWER LT.12, ALAM SUTERA, TANGERANG
...
```

This page is the complete CLI reference. For the programmatic API see
[[Getting Started]] and the
[README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr/blob/main/README.md);
for a deployable HTTP service see [[Docker and REST API]].

## Install / how it resolves

In a project that already has `ppu-paddle-ocr` and `onnxruntime-node`
installed, `bunx`/`npx` resolve the local install directly:

```bash
bunx ppu-paddle-ocr <command> ...      # Bun
npx  ppu-paddle-ocr <command> ...      # npm
```

For **zero-install** runs (no local package), `onnxruntime-node` is an optional
peer dependency and is *not* pulled automatically - tell npx to fetch both:

```bash
npx -p onnxruntime-node -p ppu-paddle-ocr ppu-paddle-ocr recognize receipt.jpg
```

To pin a version (and dodge a stale runner cache - see [Troubleshooting](#troubleshooting)):

```bash
bunx ppu-paddle-ocr@latest recognize receipt.jpg
npx  ppu-paddle-ocr@6 recognize receipt.jpg
```

### Global install

Install globally to get a `ppu-paddle-ocr` command on your `PATH` - then run it
from any directory, no `bunx`/`npx`:

```bash
npm install -g ppu-paddle-ocr onnxruntime-node   # or: bun add -g ppu-paddle-ocr onnxruntime-node
ppu-paddle-ocr recognize receipt.jpg
ppu-paddle-ocr --version
```

The install creates an executable shim (`$(npm prefix -g)/bin/ppu-paddle-ocr`,
or `~/.bun/bin/ppu-paddle-ocr` for bun). Install `onnxruntime-node` alongside -
it's an optional peer dependency (about 258MB of native binaries), so it is not
pulled automatically. Things to know:

- **bun**: make sure `~/.bun/bin` is on your `PATH` (npm's global bin usually
  already is). If you get `command not found`, add it:
  `export PATH="$HOME/.bun/bin:$PATH"`.
- **Updates are manual** - a global install pins the version until you re-run
  `npm install -g ppu-paddle-ocr@latest`. (`bunx`/`npx` always fetch the latest,
  but can serve a stale cache - see [Troubleshooting](#troubleshooting); a global
  install avoids that, at the cost of owning upgrades yourself.)
- It's still the Node/Bun build - a global install gives you a global *command*,
  not a standalone binary, so Node or Bun must be installed.

**Runtime requirements:**

- **Node.js or Bun.** The CLI is the Node/Bun entry point - it is *not* for the
  browser. It uses only cross-runtime APIs, so the published bin runs under
  plain `node` (via `npx`) and under Bun (via `bunx`).
- **`onnxruntime-node`** is an optional *peer* dependency: install it alongside
  the package, or use `npx -p onnxruntime-node -p ppu-paddle-ocr ...` for
  zero-install runs. If it's missing, the CLI prints install instructions
  instead of a stack trace. On first use the CLI also downloads the default
  PP-OCRv6 models into `~/.cache/ppu-paddle-ocr`.

## Commands

| Command            | What it does                                                      |
| :----------------- | :---------------------------------------------------------------- |
| `recognize <img>`  | OCR one image - a file path or `http(s)` URL                      |
| `detect <img>`     | Detect text boxes only, no recognition (JSON to stdout)           |
| `batch <glob...>`  | OCR many images (globs or a list); results index-aligned to input |
| `stream <glob...>` | OCR many images, printing each result as soon as it finishes      |
| `document <glob...>` | Read whole pages (images or PDFs) as Markdown, or JSON with `--json` |
| `download-models`  | Pre-warm the model cache (`~/.cache/ppu-paddle-ocr`)              |
| `clear-cache`      | Delete the cached model files                                     |
| `models`           | Print the active models, defaults, and execution providers        |
| `help` / `version` | Show usage / the installed version (`-h` / `-v` work too)         |

### recognize

OCR a single image. Recognized text is written to **stdout**.

```bash
ppu-paddle-ocr recognize receipt.jpg
ppu-paddle-ocr recognize https://example.com/invoice.png --json --pretty
ppu-paddle-ocr recognize scan.png --strategy per-box --flatten -o out.json --json
ppu-paddle-ocr recognize curled-receipt.jpg --unwarp
```

The image argument is a local path (absolute or relative) or an `http(s)` URL.
`recognize` takes exactly one image - use `batch` for more.

### detect

Run only the detection model and print the bounding boxes as JSON - no
recognition. Useful for layout analysis or feeding crops into your own
pipeline.

```bash
ppu-paddle-ocr detect receipt.jpg --pretty
ppu-paddle-ocr detect receipt.jpg --save-crops ./regions
```

Output is an array of `{ x, y, width, height }` boxes in original image
coordinates. `--save-crops <dir>` additionally writes each region as
`crop_000.png`, `crop_001.png`, ... into the folder. The detection tuning
flags below (`--max-side-length`, `--min-area`, ...) apply here too. With
`--unwarp`, boxes are still in the coordinates of the input image, and
`--save-crops` writes crops cut from the flattened page.

### batch

OCR many images with bounded concurrency. Output is **index-aligned** to the
inputs, and a failing image is isolated rather than aborting the run.

```bash
ppu-paddle-ocr batch "scans/*.png" --json -o results.json
ppu-paddle-ocr batch a.jpg b.jpg c.jpg --strategy cross-line --concurrency 4
```

Glob patterns are expanded against the filesystem; plain paths and URLs pass
through verbatim. The process exits non-zero if any image failed (the others
still appear in the output).

### stream

Same inputs as `batch`, but prints each result the moment it completes
(completion order, not input order) - useful for long runs where you want
output to flow.

```bash
ppu-paddle-ocr stream "scans/*.png"
ppu-paddle-ocr stream "scans/*.png" --json     # NDJSON, one object per line
```

### document

Reads whole pages, images or PDFs, as Markdown: layout in reading order, tables as HTML, and formulas as LaTeX. It loads about 263 MB of models. PDF input needs the `@embedpdf/pdfium` package, and the standalone binaries include it.

```bash
ppu-paddle-ocr document report.pdf -o report.md
ppu-paddle-ocr document "scans/*.png" --json --pretty
ppu-paddle-ocr document page.png --scripts v5-arabic-mobile,hebrew
```

See [[Document Pipeline and PDF]] for what each stage does.

### download-models / clear-cache

Manage the on-disk model cache (`~/.cache/ppu-paddle-ocr`). Warm it ahead of
time in CI or a Docker build so the first `recognize` pays no download latency:

```bash
ppu-paddle-ocr download-models       # fetch the default v6 models into the cache
ppu-paddle-ocr clear-cache           # remove them (e.g. after a model upgrade)
ppu-paddle-ocr download-models --unwarp   # also cache the unwarping model (~30 MB)
ppu-paddle-ocr download-models --document # also cache the document models (~263 MB)
```

### models

Print the configuration that *would* be used, as JSON - resolved model
sources, strategy, engine, and execution providers. Honors the override flags,
so you can preview a config without running OCR:

```bash
ppu-paddle-ocr models --json
ppu-paddle-ocr models --json --engine canvas-native --strategy cross-line
```

The JSON includes `unwarping: { enabled, model }`.

## Flags

Every flag maps 1:1 onto a constructor (`PaddleOptions`) or per-call
(`RecognizeOptions`) field. Defaults match the SDK.

### Recognition (recognize / batch / stream)

| Flag                            | Default     | Meaning                                            |
| :------------------------------ | :---------- | :------------------------------------------------- |
| `--strategy <s>`                | `per-line`  | `per-box` \| `per-line` \| `cross-line`            |
| `--cross-line-width-factor <n>` | `1.0`       | Bin-pack width multiplier (cross-line only)        |
| `--engine <e>`                  | `opencv`    | `opencv` \| `canvas-native`                        |
| `--image-height <n>`            | `48`        | Recognition input height, px                       |
| `--min-confidence <n>`          | `0.5`       | Drop items below this confidence; `0` disables     |
| `--flatten`                     | off         | Flat results in reading order, not grouped lines   |
| `--no-cache`                    | off         | Bypass the in-memory result cache                  |

See [[Receipt and Document OCR]] for choosing a strategy.

### Model overrides

| Flag                          | Maps to                        |
| :---------------------------- | :----------------------------- |
| `--model <preset>`            | catalogue preset, e.g. `v6-tiny` (default), `v6-small`, `v5-en-mobile`, `v5-thai-mobile` (list them with `models --json`) |
| `--model-detection <path\|url>`   | detection model (overrides the preset's) |
| `--model-recognition <path\|url>` | recognition model (overrides the preset's) |
| `--model-dict <path\|url>`        | character dictionary (overrides the preset's) |

Pick a preset by name, or point the granular flags at language- or
accuracy-specific files - see [[Multilingual Setup]] and [[Custom Models]].

### Document unwarping (recognize / detect / batch / stream)

| Flag                          | Default | Meaning                                                                                  |
| :---------------------------- | :------ | :--------------------------------------------------------------------------------------- |
| `--unwarp`                    | off     | Flatten a curled, folded, or tilted page before detection; loads one more model (~30 MB). `download-models --unwarp` caches that model. |
| `--model-unwarping <path\|url>` | built-in | Override the unwarping model; needs `--unwarp` (without it the CLI exits with code 2)   |

Boxes stay in the coordinates of the input image. The stage leaves a flat page as it is. See [[Receipt and Document OCR]] for when it helps.

### Document pipeline (document)

| Flag                          | Meaning                                                            |
| :---------------------------- | :----------------------------------------------------------------- |
| `--no-orientation`            | Keep sideways and upside-down pages as they are                    |
| `--no-deskew`                 | Do not straighten tilted pages                                     |
| `--no-textline-orientation`   | Do not check for upside-down text lines                            |
| `--no-tables`                 | Return tables as text                                              |
| `--accurate-tables`           | Read tables with larger models (adds ~497 MB)                      |
| `--no-formulas`               | Do not read formulas as LaTeX (saves a ~118 MB model)              |
| `--scripts <presets>`         | Comma-separated presets, or `hebrew`, that also read every line    |
| `--include-furniture`         | Keep page headers, footers, and page numbers in the Markdown       |
| `--no-text-layer`             | (PDF) Read every page with OCR                                     |
| `--dpi <n>`                   | (PDF) Resolution the pages are rendered at (default 200)           |
| `--password <text>`           | (PDF) Password of an encrypted file                                |

### Detection tuning

| Flag                       | Default               |
| :------------------------- | :-------------------- |
| `--max-side-length <n\|auto>` | `auto`             |
| `--padding-vertical <n>`   | `0.4`                 |
| `--padding-horizontal <n>` | `0.6`                 |
| `--min-area <n>`           | `20`                  |
| `--mean <r,g,b>`           | `0.485,0.456,0.406`   |
| `--std <r,g,b>`            | `0.229,0.224,0.225`   |

Leave these alone unless you have a concrete detection problem (e.g. tiny text ->
the default `auto` already scales the cap with the input; pin a higher fixed value if small text still drops).

### Session / batch / output

| Flag                          | Applies to        | Meaning                                            |
| :---------------------------- | :---------------- | :------------------------------------------------- |
| `--execution-providers <list>`| all               | Comma list, e.g. `cpu` or `cuda,cpu`               |
| `--concurrency <n\|auto>`     | batch, stream     | Images in flight at once (`auto` = 1 on an accelerator, else a small CPU default) |
| `-o, --output <file>`         | all               | Write to a file instead of stdout                  |
| `--json`                      | all               | Structured JSON (NDJSON for `stream`)              |
| `--pretty`                    | all               | Indent JSON output                                 |
| `-q, --quiet`                 | all               | Suppress progress/logs on stderr                   |
| `--verbose`                   | all               | Log each processing step to stderr                 |
| `--debug` / `--debug-folder <dir>` | all          | Dump intermediate frames to disk (`out` by default)|
| `--save-crops <dir>`          | detect only       | Save each detected region as `crop_NNN.png`        |

## Output and exit codes

The CLI keeps streams clean so it composes in pipelines:

- **stdout** - recognized text (or JSON). Safe to redirect / pipe.
- **stderr** - progress, model-download `%`, and logs. Silence with `-q`.

```bash
# pipe just the text onward; logs stay on the terminal
ppu-paddle-ocr recognize receipt.jpg -q | grep TOTAL

# machine-readable, post-processed with jq
ppu-paddle-ocr recognize receipt.jpg --json -q | jq -r '.confidence'
```

| Exit code | Meaning                                                  |
| :-------- | :------------------------------------------------------- |
| `0`       | Success (including "no text detected" - empty output)    |
| `1`       | Runtime error (bad image, fetch failure, >=1 batch item failed) |
| `2`       | Usage error (unknown command/flag, wrong arg count, bad flag value) |

An image with no detected text is **success** with empty text - branch on the
output, don't treat it as an error.

### JSON shapes

`recognize --json` (grouped, default):

```jsonc
{
  "text": "line one\nline two",
  "lines": [
    [ { "text": "line", "confidence": 0.99, "box": { "x": 17, "y": 57, "width": 413, "height": 109 } } ]
  ],
  "confidence": 0.98
}
```

`recognize --json --flatten` (flat, reading order):

```jsonc
{
  "text": "line one line two",
  "results": [ { "text": "line", "confidence": 0.99, "box": { "x": 17, "y": 57, "width": 413, "height": 109 } } ],
  "confidence": 0.98
}
```

`batch --json` - an array, one entry per input image, index-aligned:

```jsonc
[
  { "file": "a.png", "status": "fulfilled", "result": { "text": "...", "lines": [ ... ], "confidence": 0.97 } },
  { "file": "b.png", "status": "rejected",  "error": "..." }
]
```

`stream --json` emits the same per-image objects as **NDJSON** (one JSON object
per line) in completion order.

## Recipes

**OCR a whole folder to one JSON file:**

```bash
ppu-paddle-ocr batch "invoices/*.{jpg,png}" --json -o invoices.json
```

**Throughput over accuracy on dense text:**

```bash
ppu-paddle-ocr batch "pages/*.png" --strategy cross-line --concurrency auto
```

**A language-specific v5 model (e.g. Thai) - one preset flag:**

```bash
ppu-paddle-ocr recognize thai.jpg --model v5-thai-mobile
```

(The default v6 models already cover 50+ languages; per-language presets are
for when a specialist script needs the dedicated model.) See
[[Multilingual Setup]] for the language list, and [[Custom Models]] for
server-grade and INT8 variants (also selectable via `--model` / `--model-*`).

**Detection boxes for a whole folder, one JSON per image:**

```bash
for f in scans/*.png; do
  ppu-paddle-ocr detect "$f" -q -o "boxes/$(basename "$f" .png).json"
done
```

**GPU (CUDA build of onnxruntime):**

```bash
ppu-paddle-ocr batch "pages/*.png" --execution-providers cuda,cpu
```

**Warm the cache in a CI step / Dockerfile** so runtime never blocks on a download:

```bash
ppu-paddle-ocr download-models
```

## Troubleshooting

**`onnxruntime-node` missing / backend not found** - since v6.0.1,
`onnxruntime-node` is an optional *peer* dependency and is not installed
automatically (it keeps the base install ~45MB instead of ~317MB). Install it
alongside the package, or make the runner fetch both:

```bash
npm install ppu-paddle-ocr onnxruntime-node
# zero-install:
npx -p onnxruntime-node -p ppu-paddle-ocr ppu-paddle-ocr recognize receipt.jpg
```

The CLI detects the missing backend and prints these instructions rather than
a module-resolution stack trace.

**`No such file: ...`** - the path is relative to your *current directory*. Pass a
correct path, or an `http(s)` URL.

**First run is slow / hangs offline** - it's downloading models. Pre-warm with
`download-models` (see [[Troubleshooting]] for proxy/offline and the cache path
per OS).

For everything else - slow inference, garbled output, empty results - see the
shared [[Troubleshooting]] guide; the CLI shares the SDK's engine and behaves
identically.

## Standalone binaries (v6.4+)

Every release attaches self-contained executables (no Node/Bun needed) for Linux x64/arm64, macOS Apple Silicon, and Windows x64, as `.tar.gz`/`.zip` archives (~50 MB), each with a `-slim` variant (no OpenCV engine, canvas-native only). Verify with `cosign verify-blob --bundle` or `gh attestation verify`. See the README's Standalone Binaries section for download and Gatekeeper/SmartScreen notes.

## New recognition flags (v6.4+)

| Flag | Default | Purpose |
| :--- | :--- | :--- |
| `--rec-batch-size <n>` | `6` | Crops per batched recognition inference (~35% faster); `1` = sequential |
| `--no-rotate-vertical-crops` | rotate on | Keep tall (vertical-text) crops unrotated |
| `--space-recovery` | off | Recover word spaces the CTC decode drops (Latin text) |
| `--max-crop-source-side-length <n>` | `2000` | Cap the recognition crop source on oversized scans |
| `--main-thread-yield-ms <n>` | `0` | Browser main-thread responsiveness pause (web-oriented) |

