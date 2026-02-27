# Agent Notes: LibreTranslate Translation Codebase

Notes for future implementations and AI agents working on this project.

## Purpose

Self-hosted LibreTranslate API for chat translation in learn2surf-nextjs. Runs via Docker Compose locally and is portable to AWS/DigitalOcean.

## Project Layout

```
learn2surf-translate/
├── docker-compose.yml    # LibreTranslate service on :5001 (host), :5000 (container)
├── .cursor/skills/
│   └── libretranslate/   # Agent skill for translation setup
├── AGENTS.md             # This file
└── README.md             # User-facing docs
```

## Key Conventions

1. **Port**: Host 5001 (avoids macOS AirPlay on 5000). Coordinate with client `TRANSLATION_API_URL`.
2. **Bind**: `LT_HOST=0.0.0.0` so the service is reachable from host and other containers.
3. **Models**: Persisted in `libretranslate_models` volume; avoid re-downloading on restart.
4. **API shape**: LibreTranslate uses `translatedText` or `translated_text`; handle both in clients.

## Client Integration

Consuming apps (e.g. learn2surf-nextjs) use:

- `POST /translate` with `q`, `source`, `target`, `format`, optional `api_key`
- `POST /detect` with `q`, optional `api_key`
- `Content-Type: application/json`
- Timeout: typically 4000ms for translation

## Deployment

- Use reverse proxy (nginx/Caddy) for TLS; LibreTranslate does not terminate HTTPS.
- For production: set `LT_REQ_LIMIT`, `LT_CHAR_LIMIT`, `LT_API_KEYS` via `env_file: .env`.
- AGPL-3.0 applies; consider legal review before public hosting.

## Extending

- Add new `.cursor/skills/` entries for provider-specific behavior (e.g. alternatives to LibreTranslate).
- Keep API route docs in `.cursor/skills/libretranslate/reference/` in sync with LibreTranslate docs.
