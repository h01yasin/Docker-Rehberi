# 🐳 DOCKER REHBERİ — A'dan Z'ye Kapsamlı Türkçe Kılavuz

Sıfırdan Docker öğrenmek için hazırlanmış kapsamlı pratik rehber.

---

## 📚 İçindekiler

### 🎯 Temel Bölümler (Zorunlu)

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

### 🚀 İleri Seviye Bölümler

| # | Dosya | Konu | İçerik |
|---|-------|------|--------|
| 9 | [09-Troubleshooting.md](09-Troubleshooting.md) | Hata Giderme | Yaygın hatalar, Debug teknikleri, Performance sorunları |
| 10 | [10-Monitoring-Logging.md](10-Monitoring-Logging.md) | Monitoring ve Logging | Prometheus, Grafana, ELK Stack, Log yönetimi |
| 11 | [11-Kubernetes-Giris.md](11-Kubernetes-Giris.md) | Kubernetes'e Giriş | Pod, Deployment, Service, ConfigMap, K8s temelleri |
| 12 | [12-CI-CD-Pipelines.md](12-CI-CD-Pipelines.md) | CI/CD Pipelines | GitHub Actions, GitLab CI, Jenkins, Otomatik deployment |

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
Başlangıç              Orta                   İleri                  Expert
──────────────────────────────────────────────────────────────────────────────
Bölüm 1-3              Bölüm 4-6              Bölüm 7-8              Bölüm 9-12
├─ Docker nedir?       ├─ Volume/Network      ├─ Registry            ├─ Troubleshooting
├─ Komutlar            ├─ Compose             ├─ Best Practices      ├─ Monitoring
└─ Dockerfile          └─ Gerçek Proje        └─ Güvenlik            ├─ Kubernetes
                                                                     └─ CI/CD
```

**Tavsiye edilen sıra:**
1. 📘 **Bölüm 1-2:** Docker'ı tanı, temel komutları öğren
2. 📗 **Bölüm 3-5:** Dockerfile yaz, Volume/Network kullan, Compose ile multi-container
3. 📙 **Bölüm 6:** Gerçek bir proje dockerize et
4. 📕 **Bölüm 7-8:** Production'a hazırlan (Registry, Security, Best Practices)
5. 🚀 **Bölüm 9-12:** İleri seviye (Troubleshooting, Monitoring, K8s, CI/CD)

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

--✅ **12 kapsamlı bölüm**, **3500+ satır** içerik
- ✅ Her bölümün sonunda **pratik alıştırmalar**
- ✅ Gerçek dünya örnekleri ve **production-ready** kodlar
- ✅ Tüm örnekler **Windows**, **Mac** ve **Linux**'ta çalışır
- ✅ `$(pwd)` yerine Windows'ta `${PWD}` veya tam yol kullan
- ✅ Docker Desktop uygulamasını çalıştırmayı unutma!
- ✅ Sıfırdan ileri seviyeye **tam öğrenme yolu**

---

## 🎯 Rehber İçeriği

**Toplam:**
- 📚 12 detaylı bölüm
- 📝 3500+ satır kod ve açıklama
- 🎓 100+ pratik alıştırma
- 💻 10+ gerçek proje örneği
- 🔒 Güvenlik ve best practices
- 🚀 Production deployment stratejileri
- 📊 Monitoring ve logging çözümleri
- ☸️ Kubernetes'e giriş
- 🔄 CI/CD pipeline örnekleri

---

## 🤝 Katkıda Bulunma

Pull request'ler memnuniyetle karşılanır! Hata bildirimleri ve öneriler için issue açabilirsiniz.

---

## 📜 Lisans

Bu rehber eğitim amaçlı hazırlanmıştır ve açık kaynaklıdır.

---

*Rehber sürekli güncel tutulmaktadır. Docker versiyonu: 25+*
*Son güncelleme: Mart 2026

---

*Rehber sürekli güncel tutulmaktadır. Docker versiyonu: 25+*
