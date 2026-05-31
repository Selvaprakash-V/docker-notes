# 11 — Best Practices & Security

- Keep images small: use multi-stage builds and minimal base images.
- Do not embed secrets; use secret managers or orchestrator secrets.
- Run containers as non-root user where possible.
- Scan images with tools like `trivy` before production.
- Add `HEALTHCHECK` and handle graceful shutdowns (SIGTERM).

---

[← Back: Lifecycle & Cheat Sheet](10-Lifecycle-CheatSheet.md) | [Home](00-INTRO.md)
