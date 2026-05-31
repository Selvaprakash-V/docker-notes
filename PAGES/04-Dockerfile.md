# 4 — Dockerfile Guide

Example (Node.js minimal):
```Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
USER node
CMD ["node","server.js"]
```

Build:
```bash
docker build -t my-app:1.0 .
```

Notes:
- Use multi-stage builds for compiled artifacts.
- Prefer small bases (`alpine`, `distroless`) for production images.

---

[← Back: Basic Commands](03-Basic-Commands.md) | [Next → Environment Variables](05-Environment-Variables.md)
