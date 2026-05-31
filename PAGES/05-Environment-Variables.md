# 5 — Environment Variables

Recommended methods:

1) `.env` file (recommended). Add `.env` to `.gitignore` and share `.env.example` with teammates.

2) `env_file` in `docker-compose.yml`.

3) `-e KEY=VALUE` at runtime for temporary overrides.

Avoid hardcoding secrets in compose files or images. Use secret manager services for production.

---

[← Back: Dockerfile Guide](04-Dockerfile.md) | [Next → Docker Compose](06-Docker-Compose.md)
