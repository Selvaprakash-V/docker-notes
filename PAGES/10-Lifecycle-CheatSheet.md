# 10 — Lifecycle & Cheat Sheet

Lifecycle commands
- `docker run` → create & start
- `docker stop` → stop
- `docker start` → start stopped container
- `docker rm` → remove container

Troubleshooting
```bash
docker logs <container>
docker exec -it <container> sh
docker inspect <container>
```

Quick cheat sheet (common commands):
Images
```bash
docker pull nginx
docker images
docker rmi nginx
docker build -t myapp:1.0 .
```

Containers
```bash
docker run -d -p 8080:80 --name myapp nginx
docker ps
docker ps -a
docker stop myapp
docker start myapp
docker rm myapp
docker exec -it myapp bash
docker logs myapp
```

Compose
```bash
docker-compose up -d
docker-compose down
docker-compose logs
```

---

[← Back: Registries & Docker Hub](09-Registries.md) | [Next → Best Practices & Security](11-Best-Practices.md)
