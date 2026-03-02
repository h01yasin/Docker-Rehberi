# 🐳 DOCKER REHBERİ — A'dan Z'ye Kapsamlı Türkçe Kılavuz

Sıfırdan Docker öğrenmek için hazırlanmış pratik rehber.

---

## 📚 İçindekiler

| # | Dosya | Konu | İçerik |
|---|-------|------|--------|
| 1 | [01-Giris-ve-Temel-Kavramlar.md](01-Giris-ve-Temel-Kavramlar.md) | Giriş ve Temel Kavramlar | Docker nedir, Container vs VM, Kurulum, İlk container |
| 2 | [02-Temel-Komutlar.md](02-Temel-Komutlar.md) | Temel Komutlar | Image, Container, Exec, Logs, Temizlik komutları |
| 3 | [03-Dockerfile.md](03-Dockerfile.md) | Dockerfile | Sözdizimi, CMD vs ENTRYPOINT, Multi-stage build, Örnekler |
| 4 | [04-Volume-ve-Network.md](04-Volume-ve-Network.md) | Volume ve Network | Kalıcı veri, Bind mount, Container iletişimi, Port |
| 5 | [05-Docker-Compose.md](05-Docker-Compose.md) | Docker Compose | YAML yapısı, Multi-container, WordPress, Full stack |
| 6 | [06-Gercek-Proje.md](06-Gercek-Proje.md) | Gerçek Proje | Node.js + PostgreSQL + Nginx sıfırdan dockerize |
| 7 | [07-Registry-ve-Hub.md](07-Registry-ve-Hub.md) | Registry ve Docker Hub | Push/Pull, GitHub Actions, Private registry |
| 8 | [08-Best-Practices-ve-Guvenlik.md](08-Best-Practices-ve-Guvenlik.md) | Best Practices ve Güvenlik | Optimizasyon, Non-root, Secrets, Healthcheck |

---

## 🚀 Hızlı Başlangıç

### Docker Kur

**Windows/Mac:** https://www.docker.com/products/docker-desktop

**Kurulum doğrula:**
```bash
docker --version
docker compose version
```

---

## 🗺️ Öğrenme Yolu

```
Başlangıç           Orta               İleri
─────────────────────────────────────────────
Bölüm 1             Bölüm 4             Bölüm 7
Giriş               Volume/Network      Registry

Bölüm 2             Bölüm 5             Bölüm 8
Temel Komutlar      Docker Compose      Best Practices

Bölüm 3             Bölüm 6
Dockerfile          Gerçek Proje
```

---

## 💡 Hızlı Referans

### En Çok Kullanılan Komutlar

```bash
# Container başlat
docker run -d -p 8080:80 --name benim-nginx nginx

# Çalışan containerlar
docker ps

# Loglar
docker logs -f benim-nginx

# Container içine gir
docker exec -it benim-nginx sh

# Durdur/Başlat/Sil
docker stop benim-nginx
docker start benim-nginx
docker rm -f benim-nginx

# Image listele/sil
docker images
docker rmi nginx

# Compose ile başlat
docker compose up -d

# Temizlik
docker system prune -f
```

---

## 📝 Notlar

- Tüm örnekler Windows'ta da çalışır
- `$(pwd)` yerine Windows'ta `${PWD}` veya tam yol kullan
- Docker Desktop uygulamasını çalıştırmayı unutma!
- Her bölümün sonunda pratik alıştırmalar var

---

*Rehber sürekli güncel tutulmaktadır. Docker versiyonu: 25+*
