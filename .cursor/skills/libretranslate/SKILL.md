---
name: libretranslate
description: Docker Compose setup and API usage for LibreTranslate translation service. Use when bootstrapping translation backends, integrating chat translation, calling /translate or /detect endpoints, or deploying LibreTranslate to AWS/DigitalOcean.
---

# LibreTranslate Translation API

## Quick Start (Local)

```bash
docker compose up -d
```

API: **http://localhost:5001** (port 5001 to avoid macOS AirPlay on 5000)

## API Routes

### POST /translate

Translate text between languages.

**Request** (JSON):
```json
{
  "q": "Hello world",
  "source": "en",      // or "auto" for detection
  "target": "es",
  "format": "text",
  "api_key": null      // optional, if LT_API_KEYS enabled
}
```

**Response**:
```json
{
  "translatedText": "Hola mundo",
  "translated_text": "Hola mundo",   // LibreTranslate may return either key
  "detectedLanguage": { "language": "en" }
}
```

### POST /detect

Detect source language of text.

**Request** (JSON):
```json
{
  "q": "Bonjour le monde",
  "api_key": null
}
```

**Response** (array):
```json
[{ "language": "fr", "confidence": 0.99 }]
```

### GET /languages

List supported languages. Returns `{ code, name }[]`.

### GET /health

Health check. Returns `{ status: "ok" }`.

## Client Integration (Next.js)

In the consuming app (e.g. learn2surf-nextjs):

```env
TRANSLATION_PROVIDER=libretranslate
TRANSLATION_API_URL=http://localhost:5001
TRANSLATION_TIMEOUT_MS=4000
TRANSLATION_API_KEY=             # optional, when LT_API_KEYS enabled
CHAT_TRANSLATION_ENABLED=true
```

Client code: `POST` with `Content-Type: application/json` to `{TRANSLATION_API_URL}/translate` or `/detect`, including `api_key` header or body when required.

## Docker Compose

- Image: `libretranslate/libretranslate:latest`
- Port: `5001` on host (mapped from container 5000)
- Bind: `LT_HOST=0.0.0.0` (required for Docker port mapping)
- Volume: `libretranslate_models` for model persistence

## Deployment Notes

- **AWS / DigitalOcean**: Run `docker compose up -d` on EC2, ECS, Droplet, or App Platform.
- **Production**: Enable `LT_REQ_LIMIT`, `LT_CHAR_LIMIT`, `LT_API_KEYS`; use reverse proxy (nginx/Caddy) for TLS.
- **Legal**: LibreTranslate is AGPL-3.0; legal review recommended before public hosting.
