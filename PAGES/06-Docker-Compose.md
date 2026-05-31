# 6 — Docker Compose

`docker-compose.yml` example:
```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env
    depends_on:
      - db

  db:
    image: mysql:8
    volumes:
      - db-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}

volumes:
  db-data:
```

Useful commands:
```bash
docker-compose up --build
docker-compose up -d
docker-compose down
docker-compose logs
```

---

[← Back: Environment Variables](05-Environment-Variables.md) | [Next → Volumes & Persistence](07-Volumes.md)
