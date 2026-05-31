# 7 — Volumes & Persistence

By default, container filesystems are ephemeral. Use volumes to persist data.

Types:
- Bind mount: map a host path into the container (useful for dev).
- Named volume: managed by Docker (recommended for production).
- Anonymous volume: temporary, Docker-managed.

Examples:
```bash
docker volume create db-data
docker run -v db-data:/var/lib/mysql mysql
```

Cleanup:
```bash
docker volume prune
```

---

[← Back: Docker Compose](06-Docker-Compose.md) | [Next → Networking](08-Networking.md)
