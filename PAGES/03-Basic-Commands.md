# 3 — Basic Commands

Check Docker
```bash
docker -v
```

Images
```bash
docker pull <image>
docker images
docker rmi <image>
```

Containers
```bash
docker run <image>          # create + start
docker ps                   # list running
docker ps -a                # list all
docker stop <id|name>
docker start <id|name>
docker rm <id|name>
```

Run flags examples:
- `-d` detach, `-p HOST:CONTAINER` port binding, `-e KEY=VALUE` env var, `--name` name, `-v` volume, `-it` interactive.

Troubleshooting
```bash
docker logs <container>
docker exec -it <container> bash
```

---

[← Back: Core Concepts](02-Core-Concepts.md) | [Next → Dockerfile Guide](04-Dockerfile.md)
