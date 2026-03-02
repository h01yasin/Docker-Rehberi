# 🐳 DOCKER REHBERİ — BÖLÜM 9: TROUBLESHOOTING (HATA GİDERME)

Docker ile çalışırken karşılaşılan yaygın hataların çözümleri.

---

## 1. Container Başlamıyor

### Hata: "docker: Error response from daemon: Conflict"

**Neden:** Aynı isimde container zaten var.

**Çözüm:**
```bash
# Mevcut container'ı sil
docker rm -f container-adi

# Veya farklı isim kullan
docker run --name yeni-isim nginx
```

---

### Hata: "Bind for 0.0.0.0:8080 failed: port is already allocated"

**Neden:** Port başka bir uygulama tarafından kullanılıyor.

**Çözüm:**
```bash
# Windows'ta hangi process kullanıyor bul
netstat -ano | findstr :8080

# Linux/Mac
lsof -i :8080

# Farklı port kullan
docker run -p 8081:80 nginx
```

---

### Hata: Container hemen durduruluyor (Exited)

**Neden:** Uygulamanın çalıştırılacak bir süreç yok veya hata veriyor.

**Çözüm:**
```bash
# Logları kontrol et
docker logs container-adi

# Son 50 satır
docker logs --tail 50 container-adi

# Canlı takip
docker logs -f container-adi

# Container'ı başlat ve logları izle
docker start container-adi && docker logs -f container-adi
```

**Yaygın sebepler:**
- CMD/ENTRYPOINT yanlış yapılandırılmış
- Gerekli environment variable eksik
- Uygulamada syntax hatası

---

## 2. Image Sorunları

### Hata: "no such image"

**Çözüm:**
```bash
# Image'ı pull et
docker pull nginx:latest

# Local image'ları listele
docker images

# Build et (Dockerfile varsa)
docker build -t benim-image .
```

---

### Hata: "failed to solve with frontend dockerfile.v0"

**Neden:** Dockerfile'da syntax hatası.

**Çözüm:**
```bash
# Detaylı build output için
docker build --progress=plain -t benim-image .

# No-cache ile build
docker build --no-cache -t benim-image .
```

**Yaygın Dockerfile hataları:**
```dockerfile
# YANLIŞ
COPY package.json
RUN npm install

# DOĞRU
COPY package.json ./
RUN npm install

# YANLIŞ (Windows path)
COPY C:\Users\app\file.txt .

# DOĞRU
COPY file.txt .
```

---

### Image çok büyük

**Çözüm:**
```bash
# Image boyutunu kontrol et
docker images benim-image

# Multi-stage build kullan
# Alpine base image kullan
# .dockerignore ekle
```

---

## 3. Network Sorunları

### Container'lar birbirine erişemiyor

**Çözüm:**
```bash
# Aynı network'te olduklarını kontrol et
docker network inspect bridge

# Özel network oluştur
docker network create my-network

# Container'ları aynı network'e bağla
docker run --network my-network --name db postgres
docker run --network my-network --name app node-app
```

---

### Container'a dışarıdan erişilemiyor

**Kontrol:**
```bash
# Container çalışıyor mu?
docker ps

# Port mapping doğru mu?
docker port container-adi

# Firewall engelli mi?
# Windows: Windows Firewall ayarlarını kontrol et
# Linux: ufw veya iptables kontrol et

# Localhost yerine 0.0.0.0 kullan
# Uygulamada: app.listen(3000, '0.0.0.0')
```

---

## 4. Volume Sorunları

### Hata: "Permission denied"

**Neden:** Volume içinde dosya izinleri yanlış.

**Çözüm:**
```bash
# Linux/Mac - dosya sahibini değiştir
docker exec -u root container-adi chown -R 1000:1000 /app/data

# Dockerfile'da USER belirt
USER node
```

---

### Volume verileri kayboldu

**Çözüm:**
```bash
# Volume'ları listele
docker volume ls

# Volume detaylarını gör
docker volume inspect volume-adi

# Container'ın volume mapping'ini kontrol et
docker inspect container-adi | findstr -i volume
```

**Önlem:** Docker Compose'da named volume kullan:
```yaml
volumes:
  postgres-data:  # Named volume - silinmez

services:
  db:
    volumes:
      - postgres-data:/var/lib/postgresql/data
```

---

## 5. Docker Compose Sorunları

### Hata: "service 'xxx' is not running"

**Çözüm:**
```bash
# Servislerin durumunu kontrol et
docker compose ps

# Logları kontrol et
docker compose logs servis-adi

# Yeniden başlat
docker compose restart servis-adi

# Tamamen yeniden oluştur
docker compose down
docker compose up -d --build
```

---

### Environment variable tanınmıyor

**Kontrol:**
```yaml
# docker-compose.yml
services:
  app:
    environment:
      - NODE_ENV=production
      - DB_HOST=db
    # veya
    env_file:
      - .env
```

**.env dosyası:**
```bash
NODE_ENV=production
DB_HOST=db
DB_PORT=5432
```

---

### Service'ler yanlış sırayla başlıyor

**Çözüm:**
```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy
  
  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
```

---

## 6. Performans Sorunları

### Container çok yavaş çalışıyor

**Kontroller:**
```bash
# CPU/Memory kullanımını izle
docker stats

# Belirli bir container
docker stats container-adi

# Container'a kaynak limiti koy
docker run -m 512m --cpus="1.0" nginx
```

**Docker Compose'da:**
```yaml
services:
  app:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```

---

### Disk doldu

**Çözüm:**
```bash
# Disk kullanımını kontrol et
docker system df

# Detaylı
docker system df -v

# Kullanılmayan her şeyi temizle
docker system prune -a --volumes

# Sadece eski image'ları temizle
docker image prune -a --filter "until=720h"

# Dangling volume'ları temizle
docker volume prune
```

**Otomatik temizlik (cron job):**
```bash
# Her hafta çalışsın
0 3 * * 0 docker system prune -af --volumes
```

---

## 7. Windows'a Özel Sorunlar

### "Docker daemon is not running"

**Çözüm:**
1. Docker Desktop'ı başlat
2. WSL 2 backend'in açık olduğundan emin ol
3. Gerekirse Docker Desktop'ı yeniden yükle

---

### Line ending sorunları (CRLF vs LF)

**Hata:** `exec format error` veya `no such file or directory`

**Neden:** Windows dosyaları `\r\n` (CRLF), Linux `\n` (LF) kullanır.

**Çözüm:**
```bash
# Git'te otomatik düzeltme
git config --global core.autocrlf false

# .gitattributes ekle
* text=auto eol=lf
*.sh text eol=lf
```

---

### Path sorunları

```yaml
# YANLIŞ (Windows)
volumes:
  - C:\Users\yasin\app:/app

# DOĞRU
volumes:
  - /c/Users/yasin/app:/app
  # veya
  - ./app:/app  # Relative path her zaman çalışır
```

---

## 8. Debug Teknikleri

### Container içine gir ve araştır

```bash
# Bash ile
docker exec -it container-adi bash

# Alpine image'da sh kullan
docker exec -it container-adi sh

# Root olarak gir
docker exec -u root -it container-adi bash

# Container durmuşsa yeni bir başlat
docker run -it --rm image-adi sh
```

---

### İçeride yapılacak kontroller

```bash
# Environment variable'ları gör
env

# Network bağlantısını test et
ping db
curl http://db:5432

# Dosya varlığını kontrol et
ls -la /app
cat /app/config.json

# Process'leri gör
ps aux

# Port dinleniyor mu?
netstat -tulpn

# Disk kullanımı
df -h
```

---

### Build problemlerini debug et

```bash
# Her step'i göster
docker build --progress=plain --no-cache -t app .

# Belirli bir stage'de dur
docker build --target builder -t app-debug .
docker run -it app-debug sh

# BuildKit cache'i temizle
docker builder prune
```

---

## 9. Sık Yapılan Yanlışlar

### ❌ Container'ı stop yerine kill kullanmak
```bash
# KÖTÜ - verilerde kayıp olabilir
docker kill container-adi

# İYİ - graceful shutdown
docker stop container-adi
```

---

### ❌ Root user olarak çalıştırmak
```dockerfile
# KÖTÜ
FROM node:20

# İYİ
FROM node:20
USER node
```

---

### ❌ Latest tag kullanmak
```dockerfile
# KÖTÜ - versiyon belirsiz
FROM node:latest

# İYİ - belirli versiyon
FROM node:20.11-alpine
```

---

### ❌ Secrets'ı image'a gömmek
```dockerfile
# KÖTÜ - secret image'da kalır
ENV DB_PASSWORD=sifre123

# İYİ - runtime'da ver
# docker run -e DB_PASSWORD=sifre123 app
```

---

## 10. Yararlı Komutlar

### Tüm container'ları durdur
```bash
docker stop $(docker ps -q)
```

### Tüm container'ları sil
```bash
docker rm -f $(docker ps -aq)
```

### Exited durumundaki container'ları sil
```bash
docker container prune
```

### Image build history
```bash
docker history image-adi
```

### Container kaynak kullanımı detayı
```bash
docker inspect container-adi | grep -i memory
```

### Tüm network'leri listele
```bash
docker network ls
docker network inspect bridge
```

---

## 11. Yardım Kaynakları

### Logları analiz et
- `docker logs` - ilk bakılacak yer
- `docker inspect` - detaylı bilgi
- `docker events` - real-time olaylar

### Dokümantasyon
- https://docs.docker.com
- https://stackoverflow.com/questions/tagged/docker

### Debug araçları
- **Portainer** - GUI ile yönetim
- **Dive** - Image katmanlarını analiz et
- **Hadolint** - Dockerfile linter

---

## 🎯 Özet

**En önemli troubleshooting adımları:**

1. **Logs kontrol** → `docker logs -f container-adi`
2. **Container durumu** → `docker ps -a`
3. **Image var mı?** → `docker images`
4. **Network doğru mu?** → `docker network inspect`
5. **Volume mapping** → `docker inspect container-adi`
6. **İçine gir** → `docker exec -it container-adi sh`

**Unutma:** Problemin %90'ı logs'da görünür!

---

## 🎓 Alıştırma

1. Kasıtlı olarak yanlış port mapping yap ve hatayı gider
2. Container içinde olmayan bir dosyayı COPY etmeye çalış
3. Volume permission hatası oluştur ve düzelt
4. Docker system df ile disk kullanımını optimize et
5. Multi-stage build'de bir stage'de hata oluştur ve debug et

---

**Sonraki Bölüm:** [10-Monitoring-Logging.md](10-Monitoring-Logging.md) → Container'ları izleme ve loglama
