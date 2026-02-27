# LibreTranslate API Routes Reference

Base URL: `http://localhost:5001` (local) or your deployed URL.

## POST /translate

Translate text from source to target language.

### Request

| Field   | Type   | Required | Description                                      |
|---------|--------|----------|--------------------------------------------------|
| q       | string | yes      | Text to translate                                |
| source  | string | yes      | Source language code (e.g. `en`) or `auto`       |
| target  | string | yes      | Target language code (e.g. `es`)                 |
| format  | string | no       | `text` or `html` (default: `text`)               |
| api_key | string | no       | Required when `--api-keys` / `LT_API_KEYS` used  |

### Response

| Field          | Type   | Description                                      |
|----------------|--------|--------------------------------------------------|
| translatedText | string | Translated text (or `translated_text` in some versions) |
| detectedLanguage | object | `{ language: string }` when source was `auto`  |

### Example (cURL)

```bash
curl -X POST http://localhost:5001/translate \
  -H "Content-Type: application/json" \
  -d '{"q":"Hello","source":"en","target":"es","format":"text"}'
```

---

## POST /detect

Detect the language of the given text.

### Request

| Field   | Type   | Required | Description                        |
|---------|--------|----------|------------------------------------|
| q       | string | yes      | Text to detect                     |
| api_key | string | no       | Required when API keys enabled     |

### Response

Array of `{ language: string, confidence?: number }`. Top result is most likely.

### Example (cURL)

```bash
curl -X POST http://localhost:5001/detect \
  -H "Content-Type: application/json" \
  -d '{"q":"Bonjour le monde"}'
```

---

## GET /languages

List supported language codes and names. No body required.

### Response

```json
[
  { "code": "en", "name": "English" },
  { "code": "es", "name": "Spanish" },
  ...
]
```

---

## GET /health

Health check endpoint. Returns `200` with `{ status: "ok" }` when the service is ready.
