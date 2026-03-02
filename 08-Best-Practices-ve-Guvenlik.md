# 🐳 DOCKER REHBERİ — BÖLÜM 8: BEST PRACTICES VE GÜVENLİK

---

## Image Optimizasyonu

### 1. Hafif Base Image Seç

```dockerfile
# KÖTÜ: 1.4 GB
FROM node:20

# İYİ: 180 MB
FROM node:20-slim

# EN İYİ: 50 MB
FROM node:20-alpine
```

### 2. .dockerignore Dosyası

```
node_modules/
.git/
.gitignore
*.log
.env
.env.*
coverage/
.nyc_output/
dist/
*.md
tests/
Dockerfile
docker-compose*.yml
```

### 3. Multi-Stage Build (Küçük Production Image)

```dockerfile
# BUILD STAGE
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# PRODUCTION STAGE
FROM node:20-alpine AS production
WORKDIR /app

# Sadece production dependency'leri kopyala
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Build çıktısını kopyala
COPY --from=builder /app/dist ./dist

USER node           # root olmadan çalıştır
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### 4. Layer Cache'i Optimize Et

```dockerfile
# KÖTÜ: kod değiştiğinde npm install tekrar çalışır
COPY . .
RUN npm install

# İYİ: sadece package.json değişince npm install çalışır
COPY package*.json ./
RUN npm install
COPY . .
```

### 5. npm Cache Temizle

```dockerfile
RUN npm ci && npm cache clean --force
```

---

## Güvenlik

### 1. Root Kullanıcıdan Kaçın

```dockerfile
# Node.js
FROM node:20-alpine
WORKDIR /app
COPY . .
RUN npm ci

# node kullanıcısı zaten var
USER node
CMD ["node", "index.js"]
```

```dockerfile
# Python
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt

RUN adduser --disabled-password --gecos "" appuser
USER appuser
CMD ["python", "app.py"]
```

### 2. Gizli Bilgileri (Secrets) Güvenli Tut

```dockerfile
# ASLA böyle yapma!
ENV DB_PASSWORD=sifre123

# ENV ile runtime'da ver
docker run -e DB_PASSWORD=sifre123 myapp

# Ya da .env dosyasından
docker run --env-file .env myapp

# Ya da Docker Secrets (Swarm için)
docker secret create db_password sifre.txt
```

### 3. Read-Only Filesystem

```bash
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /var/run \
  myapp
```

### 4. Resource Limit Koy

```bash
# CPU ve RAM limit
docker run \
  --cpus="0.5" \       # max 0.5 CPU çekirdeği
  --memory="256m" \    # max 256MB RAM
  --memory-swap="256m" \
  myapp
```

Docker Compose'da:
```yaml
services:
  web:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 256M
```

### 5. Yetenekleri Kısıtla

```bash
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  myapp
```

### 6. Image Güvenlik Taraması

```bash
# Docker Scout (ücretsiz, Docker Desktop ile gelir)
docker scout cves myapp:latest

# Trivy (açık kaynak)
docker run --rm aquasec/trivy image myapp:latest
```

---

## Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

```yaml
# Docker Compose
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

---

## Logging Best Practice

```bash
# stdout/stderr kullan (container log sistemi yakalar)
# KÖTÜ: dosyaya yaz
# İYİ: console.log / print

# Log formatını kontrol et
docker run --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  myapp
```

---

## Production Hazırlık Kontrol Listesi

```
✅ Non-root user kullanıldı
✅ .dockerignore var
✅ Multi-stage build (production için)
✅ Alpine/slim base image
✅ Healthcheck tanımlı
✅ Resource limit'ler set edildi
✅ Secrets env variable olarak geçiliyor (.env dosyasından)
✅ .env dosyası .gitignore'da
✅ Container read-only çalışıyor (mümkünse)
✅ Image güvenlik taraması yapıldı
✅ Gereksiz paket yok
✅ npm cache temizlendi
```

---

## Docker Scout / Trivy ile Tarama

```bash
# Docker Scout (Docker Hub'a push öncesi)
docker scout quickview myapp:latest
docker scout recommendations myapp:latest

# Trivy ile yerel tarama
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image myapp:latest

# Sadece HIGH ve CRITICAL açıkları göster
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image --severity HIGH,CRITICAL myapp:latest
```

---

## Özet: Her Dockerfile'da Yapılması Gerekenler

```dockerfile
FROM node:20-alpine                          # 1. Hafif base image

WORKDIR /app                                 # 2. Çalışma dizini

COPY package*.json ./                        # 3. Önce bağımlılıklar
RUN npm ci --only=production \               # 4. Cache temizle
    && npm cache clean --force

COPY . .                                     # 5. Sonra kod

RUN addgroup -S appgroup \                   # 6. Non-root user
    && adduser -S appuser -G appgroup
USER appuser

EXPOSE 3000                                  # 7. Port belgele

HEALTHCHECK --interval=30s --timeout=5s \   # 8. Sağlık kontrolü
  CMD wget -qO- http://localhost:3000/health || exit 1

CMD ["node", "src/index.js"]                 # 9. CMD (array formatı)
```

---

## Faydalı Kaynaklar

| Kaynak | URL |
|--------|-----|
| Docker Docs | https://docs.docker.com |
| Docker Hub | https://hub.docker.com |
| Play with Docker | https://labs.play-with-docker.com |
| Dive (image analizi) | https://github.com/wagoodman/dive |
| Trivy (güvenlik) | https://trivy.dev |
| Docker Scout | https://scout.docker.com |

---

## Tebrikler!

Bu rehberi tamamladıysan artık Docker ile:
- ✅ Image build edebilirsin
- ✅ Container çalıştırabilirsin
- ✅ Volume ve Network kullanabilirsin
- ✅ Docker Compose ile multi-container app kurabilirsin
- ✅ Gerçek proje dockerize edebilirsin
- ✅ Docker Hub'a push edebilirsin
- ✅ Güvenli ve optimize Dockerfile yazabilirsin

**Sıradaki Adımlar:**
- Kubernetes (K8s) öğren
- CI/CD pipeline kur (GitHub Actions)
- Docker Swarm veya Kubernetes cluster'ı dene
- Production deployment yap

---

## 🎓 Alıştırmalar

1. Bir Dockerfile'ı alpine base image'e çevir ve boyut karşılaştır
2. `.dockerignore` dosyası oluştur ve gereksiz dosyaları hariç tut
3. Multi-stage build ile image boyutunu %50+ küçült
4. Dockerfile'da non-root user kullan
5. Trivy ile image güvenlik taraması yap
6. Secret'ları Docker secrets veya environment'tan oku (koda gömme)
7. Healthcheck ekle ve container'ın otomatik restart ettiğini gör
8. Resource limit belirle: memory 512MB, CPU 1 core
9. Read-only filesystem kullan
10. Image'ı SBOM (Software Bill of Materials) ile tara

---

**Tebrikler! Docker'ın temellerini tamamladın!** 🎉

Artık production'da güvenli ve optimize edilmiş container'lar çalıştırabilirsin.

➡️ **Sonraki Bölümler:**
- [09-Troubleshooting.md](09-Troubleshooting.md) → Hata giderme
- [10-Monitoring-Logging.md](10-Monitoring-Logging.md) → İzleme ve loglama
- [11-Kubernetes-Giris.md](11-Kubernetes-Giris.md) → Container orchestration
- [12-CI-CD-Pipelines.md](12-CI-CD-Pipelines.md) → Otomatik deployment
