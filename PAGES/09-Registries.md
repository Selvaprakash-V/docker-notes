# 9 — Registries & Docker Hub

Docker Hub is a public registry; private registries exist (GitHub CR, GCR, ECR).

Publish workflow:
```bash
docker login
docker tag my-app:1.0 username/my-app:1.0
docker push username/my-app:1.0
```

Pull:
```bash
docker pull username/my-app:1.0
```

Image naming: `registry/namespace/repo:tag` (tag defaults to `latest`).

---

[← Back: Networking](08-Networking.md) | [Next → Lifecycle & Cheat Sheet](10-Lifecycle-CheatSheet.md)
