# 🐳 DOCKER REHBERİ — BÖLÜM 5: DOCKER COMPOSE

---

## Docker Compose Nedir?

Birden fazla container'ı tek bir YAML dosyasıyla yönetmeni sağlar.

```
docker-compose.yml
├── web (Node.js app)
├── db (PostgreSQL)
└── cache (Redis)

→ docker compose up   ile hepsi bir anda başlar!
```

---

## Kurulum

Docker Desktop kuruluysa Compose otomatik gelir:
```bash
docker compose version
```

---

## Temel YAML Yapısı

```yaml
services:
  servis-adi:
    image: kullanilacak-image
    ports:
      - "host:container"
    volumes:
      - volume-adi:/container/yol
    environment:
      - DEGISKEN=deger
    depends_on:
      - diger-servis

volumes:
  volume-adi:

networks:
  network-adi:
```

---

## Compose Komutları

```bash
# Tüm servisleri başlat
docker compose up

# Arka planda başlat
docker compose up -d

# Logları gör
docker compose logs
docker compose logs web         # sadece web servisinin logu
docker compose logs -f          # canlı log

# Servisleri listele
docker compose ps

# Durdur
docker compose stop

# Sil (container'ları)
docker compose down

# Sil + volume'ları da sil
docker compose down -v

# Belirli servisi yeniden başlat
docker compose restart web

# Servis içinde komut çalıştır
docker compose exec web bash
docker compose exec db psql -U postgres

# Image'ları build et
docker compose build
docker compose build --no-cache

# Scale etme
docker compose up --scale web=3
```

---

## Örnek 1: Node.js + PostgreSQL

Proje yapısı:
```
myapp/
├── docker-compose.yml
├── .env
└── app/
    ├── Dockerfile
    └── index.js
```

`docker-compose.yml`:
```yaml
version: "3.9"

services:
  web:
    build: ./app
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=db
      - DB_PORT=5432
      - DB_NAME=${DB_NAME}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./app:/app
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

`.env`:
```
DB_NAME=benim_db
DB_USER=admin
DB_PASSWORD=sifre123
```

---

## Örnek 2: WordPress + MySQL

```yaml
version: "3.9"

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: mysql
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wpsifre
      WORDPRESS_DB_NAME: wpdb
    volumes:
      - wp-content:/var/www/html/wp-content
    depends_on:
      - mysql
    restart: always

  mysql:
    image: mysql:8
    environment:
      MYSQL_DATABASE: wpdb
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wpsifre
      MYSQL_ROOT_PASSWORD: rootsifre
    volumes:
      - mysql-data:/var/lib/mysql
    restart: always

volumes:
  wp-content:
  mysql-data:
```

Çalıştır:
```bash
docker compose up -d
# Tarayıcıdan: http://localhost:8080
```

---

## Örnek 3: Node.js + Redis (Cache)

```yaml
version: "3.9"

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - REDIS_URL=redis://cache:6379
    depends_on:
      - cache

  cache:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes

volumes:
  redis-data:
```

---

## Örnek 4: Full Stack (React + Node + PostgreSQL + Nginx)

```yaml
version: "3.9"

services:
  frontend:
    build:
      context: ./frontend
      target: development
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - REACT_APP_API_URL=http://localhost/api

  backend:
    build: ./backend
    environment:
      - DATABASE_URL=postgresql://admin:sifre@db:5432/appdb
      - JWT_SECRET=gizlianahtar
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=sifre
      - POSTGRES_DB=appdb
    volumes:
      - pgdata:/var/lib/postgresql/data

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - frontend
      - backend

volumes:
  pgdata:
```

`nginx.conf`:
```nginx
server {
    listen 80;

    location / {
        proxy_pass http://frontend:3000;
    }

    location /api {
        proxy_pass http://backend:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Override ve Çoklu Compose Dosyası

```bash
# Geliştirme
docker compose -f docker-compose.yml -f docker-compose.dev.yml up

# Production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up
```

`docker-compose.dev.yml` (sadece geliştirme farkları):
```yaml
services:
  web:
    volumes:
      - .:/app         # hot reload için
    environment:
      - NODE_ENV=development
```

`docker-compose.prod.yml`:
```yaml
services:
  web:
    restart: always
    environment:
      - NODE_ENV=production
```

---

## depends_on Detayı

```yaml
services:
  web:
    depends_on:
      db:
        condition: service_healthy   # db sağlıklı olunca başla
      redis:
        condition: service_started   # redis başlayınca başla

  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 10s
      retries: 5
```

---

## Alıştırmalar

### Alıştırma 1: WordPress Kur
```bash
mkdir wordpress-docker
cd wordpress-docker
# Yukarıdaki WordPress compose dosyasını yapıştır
docker compose up -d
# http://localhost:8080 → WordPress kurulum ekranı
```

### Alıştırma 2: PostgreSQL + pgAdmin
```yaml
version: "3.9"
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: sifre123
    volumes:
      - pgdata:/var/lib/postgresql/data

  pgadmin:
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "5050:80"
    depends_on:
      - db

volumes:
  pgdata:
```

```bash
docker compose up -d
# http://localhost:5050 → pgAdmin giriş
# Email: admin@admin.com / Şifre: admin
# Server: db (servis adı), Port: 5432, Şifre: sifre123
```

---

## 🎓 Alıştırmalar

1. WordPress + MySQL stack'i Docker Compose ile kur
2. Environment variable'ları `.env` dosyasına taşı
3. `depends_on` ile servis sıralaması ekle
4. `docker compose logs -f` ile tüm servislerin loglarını takip et
5. Production için ayrı `docker-compose.prod.yml` dosyası oluştur
6. Healthcheck ekle ve `depends_on` ile `condition: service_healthy` kullan
7. Compose ile 3-tier mimari oluştur: frontend (nginx) + backend (node) + database (postgres)
8. `docker compose scale backend=3` ile backend'i ölçeklendir

---

➡️ Sonraki Bölüm: **06-Gercek-Proje.md**
