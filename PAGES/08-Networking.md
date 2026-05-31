# 8 — Networking

Default networking is `bridge` for containers on the same host.

Other modes:
- `host`: container uses host network stack (no isolation).
- `none`: no networking.

Create a user-defined network for service discovery:
```bash
docker network create mynetwork
docker run --network mynetwork --name a alpine sleep 1000
docker run --network mynetwork --name b alpine sleep 1000
```

Containers on the same user-defined network can resolve each other by name.

---

[← Back: Volumes & Persistence](07-Volumes.md) | [Next → Registries & Docker Hub](09-Registries.md)
