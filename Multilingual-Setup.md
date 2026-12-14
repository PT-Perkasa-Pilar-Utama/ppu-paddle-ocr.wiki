# Multilingual Setup

Since v6, the default models are **already multilingual**: the PP-OCRv6 family is multilingual. The tiny default covers the major scripts with a ~6.9k-character dictionary; `V6_SMALL_MODEL` carries the full **50+ language** dictionary across Latin, Cyrillic, Arabic, Indic, CJK, and Thai scripts. For most non-English workloads you don't need to configure anything - just `recognize()`.

Reach for a **per-language PP-OCRv5 model** when a specialist script needs the dedicated recognizer (or you want to compare accuracy on a specific language). The detection model is script-agnostic; only the recognition model and dictionary change.

## The easy path: presets

Every pre-converted model bundle is exposed as a named preset - import it and pass it as `model`:

```ts
import { PaddleOcrService, V5_THAI_MOBILE_MODEL } from "ppu-paddle-ocr";

const service = new PaddleOcrService({ model: V5_THAI_MOBILE_MODEL });
await service.initialize();
```

Available language presets: `V5_ARABIC_MOBILE_MODEL`, `V5_CYRILLIC_MOBILE_MODEL`, `V5_DEVANAGARI_MOBILE_MODEL`, `V5_GREEK_MOBILE_MODEL`, `V5_ESLAV_MOBILE_MODEL`, `V5_KOREAN_MOBILE_MODEL`, `V5_LATIN_MOBILE_MODEL`, `V5_TAMIL_MOBILE_MODEL`, `V5_TELUGU_MOBILE_MODEL`, `V5_THAI_MOBILE_MODEL`, plus `V3_JAPANESE_MOBILE_MODEL`. On the CLI, the same presets are kebab-case: `--model v5-thai-mobile`.

## The manual path: raw URLs

Pre-converted ONNX models are hosted at <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models>. One base covers every model and dictionary:

```ts
const BASE = "https://huggingface.co/snowfluke/ppu-paddle-ocr-models/resolve/main";

const service = new PaddleOcrService({
  model: {
    detection: `${BASE}/detection/PP-OCRv5_mobile_det_infer.onnx`,
    recognition: `${BASE}/recognition/multi/th/v5/th_PP-OCRv5_mobile_rec_infer.onnx`,
    charactersDictionary: `${BASE}/recognition/multi/th/v5/ppocrv5_th_dict.txt`,
  },
});
```

Models and dictionaries share one base on the Hugging Face mirror, which is where the library's own defaults resolve from. The [GitHub repository](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models) remains the source of truth and serves the same paths, models from `media.githubusercontent.com` (Git LFS) and dictionaries from `raw.githubusercontent.com` (plain text), but it sits behind a Git LFS bandwidth budget that the mirror does not. On Node and Bun, v6.6.0 can fall back to that GitHub copy by itself when the Hugging Face mirror rate-limits you: set `PPU_PADDLE_OCR_MODEL_MIRROR=1` (see [[Troubleshooting]]). Directory and file names differ per language (Thai is under `multi/th/v5/`, Cyrillic under `multi/cyrillic/v5/`), so copy exact URLs from a preset such as `V5_CYRILLIC_MOBILE_MODEL.recognition`, or print them with `ppu-paddle-ocr models --json --model v5-cyrillic-mobile`.

## Switching languages at runtime

You don't need to construct a new service to switch languages:

```ts
import { V5_CYRILLIC_MOBILE_MODEL } from "ppu-paddle-ocr";

await service.changeRecognitionModel(V5_CYRILLIC_MOBILE_MODEL.recognition);
await service.changeTextDictionary(V5_CYRILLIC_MOBILE_MODEL.charactersDictionary);
```

The detection model can stay put.

## Custom dictionaries

If your domain has a fixed vocabulary (license plates, SKUs, medical abbreviations), passing a custom dictionary can sharpen results:

```ts
const result = await service.recognize(image, {
  dictionary: "./my-domain.txt",  // disables result cache for this call
});
```

**Dictionary file layout does not matter on v6.6.0+.** A leading blank line and a final newline are both optional, and the library aligns the file to the model either way. On v6.5.1 and earlier, keep a final newline in the file, or every character decodes shifted by one.

## Supported scripts

| Script          | Examples                                                   |
| :-------------- | :--------------------------------------------------------- |
| Latin           | English, French, German, Italian, Spanish, Portuguese, +40 |
| Cyrillic        | Russian, Ukrainian, Bulgarian, Kazakh, Serbian, +30        |
| Arabic          | Arabic, Persian, Urdu, Kurdish                              |
| Indic           | Hindi (Devanagari), Tamil, Telugu                           |
| East Asian      | Korean, Japanese                                            |
| Southeast Asian | Thai                                                        |

Browse the full list under `recognition/multi/` in the [models repo](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models).

## Pages that mix scripts

In the document pipeline (v6.8.0), `document.scripts` adds readers for other scripts, and each line keeps its best reading. Arabic and Hebrew come out in reading order. Hebrew has its own reader, `"hebrew"`, which is not a preset:

```ts
new PaddleOcrService({ document: { enabled: true, scripts: ["v5-arabic-mobile", "hebrew"] } });
```

Since v6.12.0, `recognize()` reads vertical Chinese and Japanese with every strategy, column by column from the right, after any horizontal lines. It also reads a short vertical line beside horizontal text, such as a title or a two-character label, and `recognizeDocument()` places those lines by layout. Vertical Japanese needs `model: MODEL_PRESETS["v5-mobile"]`; the default models have no kana. A two-character column whose characters are only strokes, such as one-two, can still be missed. See [[Document Pipeline and PDF]].
