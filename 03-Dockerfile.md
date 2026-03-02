# 🐳 DOCKER REHBERİ — BÖLÜM 3: DOCKERFILE

---

## Dockerfile Nedir?

Kendi image'ını oluşturmak için yazılan tarif dosyası.
Her satır bir "katman" (layer) oluşturur ve cache'lenir.

---

## Temel Dockerfile Komutları

```dockerfile
# Temel image (hangi image'dan başlıyorsun)
FROM ubuntu:22.04

# Image'ı yapan kişi bilgisi
LABEL maintainer="sen@email.com"

# Çalışma dizini belirle
WORKDIR /app

# Ortam değişkeni tanımla
ENV NODE_ENV=production
ENV PORT=3000

# Dosyaları image'a kopyala
COPY . .
COPY package.json /app/

# Sadece belirli dosyayı kopyala
ADD https://example.com/file.tar.gz /app/  # uzak URL destekler

# Komut çalıştır (build sırasında)
RUN apt-get update && apt-get install -y curl
RUN npm install

# Port aç (belgeleme amaçlı, zorunlu değil)
EXPOSE 3000

# Container başladığında çalışacak komut
CMD ["node", "index.js"]

# ENTRYPOINT - CMD'den farkı: override edilemez
ENTRYPOINT ["node"]
CMD ["index.js"]  # ENTRYPOINT ile birlikte argüman olarak çalışır
```

---

## CMD vs ENTRYPOINT Farkı

```dockerfile
# Sadece CMD
CMD ["node", "index.js"]
# docker run myapp              → node index.js çalışır
# docker run myapp python app.py → python app.py çalışır (override)

# Sadece ENTRYPOINT
ENTRYPOINT ["node"]
# docker run myapp index.js     → node index.js çalışır
# docker run myapp              → sadece "node" çalışır, hata verir

# İkisi birlikte (en iyi yaklaşım)
ENTRYPOINT ["node"]
CMD ["index.js"]
# docker run myapp              → node index.js çalışır
# docker run myapp server.js    → node server.js çalışır
```

---

## COPY vs ADD Farkı

```dockerfile
# COPY - sadece lokal dosya kopyalar (tercih edilen)
COPY package.json .
COPY src/ /app/src/

# ADD - URL ve tar.gz destekler ama genelde COPY daha iyi
ADD https://example.com/app.tar.gz /app/
```

---

## Pratik Örnekler

### Örnek 1: Node.js Uygulaması

Proje yapısı:
```
myapp/
├── Dockerfile
├── package.json
└── index.js
```

`index.js`:
```javascript
const http = require('http');
const server = http.createServer((req, res) => {
    res.writeHead(200);
    res.end('Merhaba Docker!');
});
server.listen(3000, () => console.log('Sunucu 3000 portunda'));
```

`package.json`:
```json
{
  "name": "myapp",
  "version": "1.0.0",
  "scripts": { "start": "node index.js" }
}
```

`Dockerfile`:
```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package.json .
RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "index.js"]
```

Build ve çalıştır:
```bash
docker build -t myapp .
docker run -d -p 3000:3000 --name myapp-container myapp
# Tarayıcıda http://localhost:3000 aç
```

---

### Örnek 2: Python Flask Uygulaması

`app.py`:
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def merhaba():
    return 'Merhaba Docker! Python Flask çalışıyor.'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

`requirements.txt`:
```
flask==3.0.0
```

`Dockerfile`:
```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

Build ve çalıştır:
```bash
docker build -t flask-app .
docker run -d -p 5000:5000 flask-app
```

---

### Örnek 3: Multi-Stage Build (Production için)

```dockerfile
# --- STAGE 1: Build ---
FROM node:20 AS builder

WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
RUN npm run build

# --- STAGE 2: Production ---
FROM node:20-alpine AS production

WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package.json .
RUN npm install --only=production

EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**Avantajı:** Final image çok küçük olur, build araçları dahil edilmez.

---

## .dockerignore Dosyası

`.gitignore` gibi ama Docker için. Gereksiz dosyaların image'a girmesini engeller.

`.dockerignore`:
```
node_modules
.git
.gitignore
*.log
.env
dist
coverage
README.md
Dockerfile
.dockerignore
```

---

## Build Komutları

```bash
# Image oluştur
docker build -t myapp .

# Tag ile oluştur
docker build -t myapp:1.0 .
docker build -t myapp:latest .

# Farklı Dockerfile kullan
docker build -f Dockerfile.prod -t myapp:prod .

# Build cache'i kullanma
docker build --no-cache -t myapp .

# Build argümanı geç
docker build --build-arg VERSION=1.0 -t myapp .

# Dockerfile'da build arg kullanımı:
# ARG VERSION
# RUN echo $VERSION
```

---

## Image Katmanlarını Görme

```bash
docker history myapp
```

---

## Best Practices (İyi Alışkanlıklar)

```dockerfile
# ✅ DOĞRU: Önce bağımlılıkları kopyala (cache optimizasyonu)
COPY package.json .
RUN npm install
COPY . .

# ❌ YANLIŞ: Her şeyi birden kopyalarsan npm install her seferinde çalışır
COPY . .
RUN npm install

# ✅ DOĞRU: RUN komutlarını birleştir (az katman = küçük image)
RUN apt-get update && \
    apt-get install -y curl wget && \
    rm -rf /var/lib/apt/lists/*

# ❌ YANLIŞ: Her komut ayrı katman
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y wget

# ✅ DOĞRU: Spesifik base image kullan
FROM node:20-alpine

# ❌ YANLIŞ: latest tag kullanma (sürüm değişebilir)
FROM node:latest

# ✅ DOĞRU: non-root kullanıcı kullan
RUN adduser --disabled-password appuser
USER appuser
```

---

## 🎓 Alıştırmalar

1. Python Flask uygulaması için Dockerfile yaz
2. Multi-stage build ile Node.js uygulaması oluştur (build + production stage)
3. `.dockerignore` dosyası ekle ve `node_modules/`, `.git/` klasörlerini hariç tut
4. Healthcheck ekle: `curl -f http://localhost:3000/health || exit 1`
5. Non-root user (`USER node`) kullanarak güvenli image oluştur
6. ENV ile environment variable tanımla ve container başlatırken override et
7. İki farklı Dockerfile yaz: development ve production için
8. ENTRYPOINT ve CMD farkını pratik yaparak test et

---

➡️ Sonraki Bölüm: **04-Volume-ve-Network.md**
