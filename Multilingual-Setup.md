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

Pre-converted ONNX models are hosted at <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models>. Two CDN bases:

```ts
const MODEL_BASE =
  "https://media.githubusercontent.com/media/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models/refs/heads/main";
const DICT_BASE =
  "https://raw.githubusercontent.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models/refs/heads/main";

const service = new PaddleOcrService({
  model: {
    detection: `${MODEL_BASE}/detection/PP-OCRv5_mobile_det_infer.onnx`,
    recognition: `${MODEL_BASE}/recognition/multi/thai/v5/th_PP-OCRv5_mobile_rec_infer.onnx`,
    charactersDictionary: `${DICT_BASE}/recognition/multi/thai/v5/ppocrv5_th_dict.txt`,
  },
});
```

Models are stored with Git LFS (hence `media.githubusercontent.com`); dictionaries are plain text (hence `raw.githubusercontent.com`). The structure is the same for every language - swap `thai/th` with the script and language code (`cyrillic/ru`, `arabic/ar`, `devanagari/hi`, `korean/ko`, etc.).

## Switching languages at runtime

You don't need to construct a new service to switch languages:

```ts
await service.changeRecognitionModel(`${MODEL_BASE}/.../ru_PP-OCRv5_mobile_rec_infer.onnx`);
await service.changeTextDictionary(`${DICT_BASE}/.../ppocrv5_ru_dict.txt`);
```

The detection model can stay put.

## Custom dictionaries

If your domain has a fixed vocabulary (license plates, SKUs, medical abbreviations), passing a custom dictionary can sharpen results:

```ts
const result = await service.recognize(image, {
  dictionary: "./my-domain.txt",  // disables result cache for this call
});
```

**Leave a trailing newline in the dictionary file.** The decoder treats the final line as the blank/CTC token; missing newline shifts every character by one.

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
