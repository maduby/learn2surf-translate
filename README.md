# LibreTranslate API for learn2surf

Docker Compose setup to run the [LibreTranslate](https://libretranslate.com/) API for booking chat translation in the learn2surf Next.js app.

## Local Development

```bash
docker compose up -d
```

The API will be available at **http://localhost:5001**. (Uses 5001 to avoid macOS AirPlay Receiver on port 5000.)

**First run**: LibreTranslate downloads language models on startup. With `LT_LOAD_ONLY` (en,es,fr,de,pt) this takes ~5–15 minutes. Until then, `/health` and `/translate` may return "Connection reset" — wait for the server to finish booting.

### Agent Resources

- **Skill**: `.cursor/skills/libretranslate/` — API usage, client integration, deployment
- **Notes**: `AGENTS.md` — conventions and extension points for AI agents

### Endpoints Used by learn2surf-nextjs

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/translate` | POST | Translate text between languages |
| `/detect` | POST | Detect source language |

### Wiring the Next.js App

In your learn2surf-nextjs project, set in `.env`:

```bash
TRANSLATION_PROVIDER=libretranslate
TRANSLATION_API_URL=http://localhost:5001
TRANSLATION_TIMEOUT_MS=4000
CHAT_TRANSLATION_ENABLED=true
```

## Deployment (AWS / DigitalOcean)

This Compose setup is portable and will run on:

- **AWS**: EC2, ECS, or any host with Docker
- **DigitalOcean**: Droplet with Docker, or App Platform (Docker Compose)

### Steps

1. Deploy this project to a server with Docker and Docker Compose.
2. Run `docker compose up -d`.
3. Point your Next.js app at the deployed URL, e.g.:
   ```
   TRANSLATION_API_URL=https://translate.yourdomain.com
   ```

### Production Recommendations

Edit `docker-compose.yml` and consider:

- **Rate limiting** – Uncomment and set `LT_REQ_LIMIT` and `LT_CHAR_LIMIT`
- **API keys** – Uncomment `LT_API_KEYS: "true"` and configure `LT_API_KEYS_DB_PATH`
- **Language subset** – Uncomment `LT_LOAD_ONLY` to only load needed languages (reduces startup time and memory)

### TLS / Reverse Proxy

LibreTranslate does not terminate TLS. In production, run it behind a reverse proxy (e.g. nginx, Caddy) or a load balancer that handles HTTPS.

## Optional Configuration

To override defaults, create a `.env` file and add `env_file: .env` under the `libretranslate` service in `docker-compose.yml`. Example `.env`:

```bash
# Limit loaded languages (comma-separated)
LT_LOAD_ONLY=en,es,fr,de,pt

# Production settings
LT_REQ_LIMIT=100
LT_CHAR_LIMIT=5000
LT_API_KEYS=true
```

## License

LibreTranslate is distributed under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html). Before production rollout, legal review is recommended for hosting and distribution obligations.
