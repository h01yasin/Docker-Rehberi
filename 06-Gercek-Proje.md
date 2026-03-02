# 🐳 DOCKER REHBERİ — BÖLÜM 6: GERÇEK PROJE

Sıfırdan bir **Node.js REST API + PostgreSQL + Nginx** uygulamasını Docker ile dockerize ediyoruz.

---

## Proje Yapısı

```
fullstack-docker/
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env
├── .gitignore
├── nginx/
│   └── default.conf
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── src/
│       ├── index.js
│       ├── db.js
│       └── routes/
│           └── todos.js
```

---

## Adım 1: Backend Oluştur

### `backend/src/db.js`
```javascript
const { Pool } = require('pg');

const pool = new Pool({
  host: process.env.DB_HOST || 'localhost',
  port: process.env.DB_PORT || 5432,
  database: process.env.DB_NAME || 'tododb',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || 'sifre',
});

// Tablo yoksa oluştur
pool.query(`
  CREATE TABLE IF NOT EXISTS todos (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    done BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  )
`).then(() => console.log('DB hazır'));

module.exports = pool;
```

### `backend/src/routes/todos.js`
```javascript
const express = require('express');
const router = express.Router();
const db = require('../db');

// Tüm todo'lar
router.get('/', async (req, res) => {
  const { rows } = await db.query('SELECT * FROM todos ORDER BY id');
  res.json(rows);
});

// Todo ekle
router.post('/', async (req, res) => {
  const { title } = req.body;
  const { rows } = await db.query(
    'INSERT INTO todos (title) VALUES ($1) RETURNING *',
    [title]
  );
  res.status(201).json(rows[0]);
});

// Todo güncelle
router.put('/:id', async (req, res) => {
  const { done } = req.body;
  const { rows } = await db.query(
    'UPDATE todos SET done=$1 WHERE id=$2 RETURNING *',
    [done, req.params.id]
  );
  res.json(rows[0]);
});

// Todo sil
router.delete('/:id', async (req, res) => {
  await db.query('DELETE FROM todos WHERE id=$1', [req.params.id]);
  res.status(204).end();
});

module.exports = router;
```

### `backend/src/index.js`
```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.get('/health', (req, res) => res.json({ status: 'ok' }));
app.use('/api/todos', require('./routes/todos'));

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Sunucu ${PORT} portunda`));
```

### `backend/package.json`
```json
{
  "name": "todo-backend",
  "version": "1.0.0",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "pg": "^8.11.3"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

---

## Adım 2: Dockerfile

### `backend/Dockerfile`
```dockerfile
# Geliştirme + Production
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM base AS development
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]

FROM base AS production
COPY . .
CMD ["node", "src/index.js"]
```

---

## Adım 3: Nginx Konfigürasyonu

### `nginx/default.conf`
```nginx
upstream backend {
    server backend:5000;
}

server {
    listen 80;
    server_name localhost;

    # API istekleri backend'e
    location /api {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache_bypass $http_upgrade;
    }

    # Health check
    location /health {
        proxy_pass http://backend;
    }

    # 404 fallback
    location / {
        return 404 "Burada bir şey yok";
    }
}
```

---

## Adım 4: Docker Compose

### `docker-compose.yml` (geliştirme)
```yaml
version: "3.9"

services:
  backend:
    build:
      context: ./backend
      target: development
    volumes:
      - ./backend:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - DB_HOST=db
      - DB_PORT=5432
      - DB_NAME=${DB_NAME}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 5

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - backend
    restart: unless-stopped

volumes:
  pgdata:
```

### `.env`
```
DB_NAME=tododb
DB_USER=admin
DB_PASSWORD=guclusifre123
```

---

## Adım 5: .gitignore

```.gitignore
node_modules/
.env
*.log
```

---

## Adım 6: Projeyi Çalıştır

```bash
# Klasöre gir
cd fullstack-docker

# Compose ile başlat
docker compose up --build

# Arka planda
docker compose up -d --build
```

---

## Adım 7: Test Et

```bash
# Health check
curl http://localhost/health
# {"status":"ok"}

# Todo ekle
curl -X POST http://localhost/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Docker öğren"}'
# {"id":1,"title":"Docker öğren","done":false,...}

# Todo listele
curl http://localhost/api/todos
# [{"id":1,...}]

# Todo tamamla
curl -X PUT http://localhost/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"done":true}'

# Todo sil
curl -X DELETE http://localhost/api/todos/1
```

---

## Adım 8: Production Build

### `docker-compose.prod.yml`
```yaml
version: "3.9"

services:
  backend:
    build:
      context: ./backend
      target: production
    environment:
      - NODE_ENV=production
    restart: always

  db:
    restart: always

  nginx:
    restart: always
```

Production'da çalıştır:
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

---

## Hata Ayıklama

```bash
# Logları izle
docker compose logs -f backend

# DB'ye bağlan
docker compose exec db psql -U admin -d tododb

# Tablolara bak
\dt
SELECT * FROM todos;
\q

# Backend container'a gir
docker compose exec backend sh

# Container durumları
docker compose ps

# Hepsini temizle ve yeniden başlat
docker compose down -v
docker compose up --build
```

---

## 🎓 Alıştırmalar

1. Projeyi sıfırdan kur ve çalıştır
2. Backend'e yeni bir endpoint ekle: `GET /api/users`
3. Frontend'de yeni bir sayfa oluştur
4. PostgreSQL'e pgAdmin ekle (docker-compose.yml'e yeni servis)
5. Redis cache katmanı ekle
6. Nginx'e SSL sertifikası ekle (self-signed)
7. Production docker-compose dosyasında environment'ları ayır
8. Database migration scripti yaz ve container başlarken otomatik çalıştır
9. Backup container'ı ekle (cronjob ile otomatik backup)

---

➡️ Sonraki Bölüm: **07-Registry-ve-Hub.md**
