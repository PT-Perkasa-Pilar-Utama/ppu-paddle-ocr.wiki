# Multilingual Setup

The default models recognize **English**. PP-OCRv5 supports 40+ languages across Latin, Cyrillic, Arabic, Indic, CJK, and Thai scripts — you opt in by pointing the service at the matching recognition model and dictionary.

The detection model is **script-agnostic**: one detection model finds text regardless of language. Only the recognition model and dictionary need to change.

## Where the models live

Pre-converted ONNX models are hosted at <https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models>.

Two CDN bases you'll use:

```ts
const MODEL_BASE =
  "https://media.githubusercontent.com/media/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models/refs/heads/main";
const DICT_BASE =
  "https://raw.githubusercontent.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models/refs/heads/main";
```

Models are stored with Git LFS (hence `media.githubusercontent.com`); dictionaries are plain text (hence `raw.githubusercontent.com`).

## Example: Thai

```ts
import { PaddleOcrService } from "ppu-paddle-ocr";

const service = new PaddleOcrService({
  model: {
    detection: `${MODEL_BASE}/detection/PP-OCRv5_mobile_det_infer.onnx`,
    recognition: `${MODEL_BASE}/recognition/multi/thai/v5/th_PP-OCRv5_mobile_rec_infer.onnx`,
    charactersDictionary: `${DICT_BASE}/recognition/multi/thai/v5/ppocrv5_th_dict.txt`,
  },
});

await service.initialize();
```

The structure is the same for every language — swap `thai/th` with the script and language code (`cyrillic/ru`, `arabic/ar`, `devanagari/hi`, `korean/ko`, `japan/ja`, etc.).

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

| Script         | Examples                                                  |
| :------------- | :-------------------------------------------------------- |
| Latin          | English, French, German, Italian, Spanish, Portuguese, +40 |
| Cyrillic       | Russian, Ukrainian, Bulgarian, Kazakh, Serbian, +30        |
| Arabic         | Arabic, Persian, Urdu, Kurdish                             |
| Indic          | Hindi (Devanagari), Tamil, Telugu                          |
| East Asian     | Korean, Japanese                                           |
| Southeast Asian| Thai                                                       |

Browse the full list under `recognition/multi/` in the [models repo](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr-models).
