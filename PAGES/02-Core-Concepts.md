# 2 — Core Concepts

Images
- Immutable filesystem snapshot used to create containers; like a class/blueprint.

Containers
- Running instances of images; isolated processes sharing the host kernel.

Layers
- Each Dockerfile instruction creates a layer. Layers are cached and shared.

Tips:
- Put rarely-changing instructions early in the Dockerfile.
- Keep frequently changed files near the end to benefit from cache.

---

[← Back: Why Docker](01-Why-Docker.md) | [Next → Basic Commands](03-Basic-Commands.md)
