# 🐳 DOCKER REHBERİ — BÖLÜM 1: GİRİŞ VE TEMEL KAVRAMLAR

---

## Docker Nedir?

Docker, uygulamaları "container" adı verilen izole ortamlarda çalıştırmana
olanak tanıyan bir platformdur. Uygulamanı ve bağımlılıklarını bir araya
toplayıp her yerde aynı şekilde çalışmasını sağlar.

**Özet:** "Bende çalışıyor ama sende çalışmıyor" probleminin çözümü.

---

## Container vs Sanal Makine (VM)

| Özellik         | Container         | Sanal Makine (VM)   |
|-----------------|-------------------|---------------------|
| Boyut           | MB                | GB                  |
| Başlama Süresi  | Saniyeler         | Dakikalar           |
| İzolasyon       | Süreç seviyesi    | Donanım seviyesi    |
| Kaynak Kullanımı| Düşük             | Yüksek              |
| Taşınabilirlik  | Çok yüksek        | Orta                |

---

## Temel Kavramlar

### 🖼️ Image (İmaj)
Container'ın şablonu. İşletim sistemi + uygulama + bağımlılıklar içerir.
Read-only'dir, değiştirilemez.

```
Örnek: ubuntu:22.04, node:20, nginx:latest, postgres:16
```

### 📦 Container
Image'dan oluşturulan çalışan örnek. Aynı image'dan istediğin kadar
container çalıştırabilirsin.

```
Image → Container ilişkisi = Sınıf → Nesne (OOP mantığı)
```

### 📄 Dockerfile
Image oluşturmak için yazılan tarif dosyası. Her satır bir katman (layer) oluşturur.

### 🗄️ Registry
Image'ların depolandığı yer.
- **Docker Hub** → Herkese açık resmi registry (hub.docker.com)
- **GitHub Container Registry** → GitHub üzerinde
- **Private Registry** → Kendi sunucunda

### 🔗 Docker Compose
Birden fazla container'ı birlikte yönetmek için YAML tabanlı araç.

### 💾 Volume
Container silinse bile verinin kalması için disk alanı.

### 🌐 Network
Container'ların birbirleriyle ve dış dünyayla iletişimi.

---

## Docker Mimarisi

```
┌─────────────────────────────────────────┐
│              Docker Client              │
│         (docker komutlarını yaz)        │
└──────────────────┬──────────────────────┘
                   │ REST API
┌──────────────────▼──────────────────────┐
│              Docker Daemon              │
│  (arka planda çalışır, her şeyi yönetir)│
└──────┬──────────────────────────────────┘
       │
       ├── Images
       ├── Containers
       ├── Volumes
       └── Networks
```

---

## Kurulum

### Windows
1. https://docs.docker.com/desktop/install/windows-install/ adresine git
2. "Docker Desktop for Windows" indir
3. Yükle ve bilgisayarı yeniden başlat
4. Terminal aç ve test et:

```powershell
docker --version
docker run hello-world
```

### Linux (Ubuntu/Debian)
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Oturumu kapat ve aç
docker run hello-world
```

---

## İlk Test

```bash
docker run hello-world
```

Bu komut:
1. "hello-world" image'ını Docker Hub'dan indirir
2. Container oluşturur ve çalıştırır
3. Mesajı ekrana yazar
4. Container durur

**Çıktıda "Hello from Docker!" görüyorsan kurulum başarılı!** 🎉

---

## 🎓 Alıştırmalar

1. **Docker versiyonunu kontrol et** ve ekran görüntüsü al
2. **hello-world** container'ını çalıştır ve çıktıyı incele
3. **nginx** image'ını indir (`docker pull nginx`)
4. Container ve VM arasındaki farkları kendi cümlelerinle yaz
5. Docker Hub'da **postgres** image'ını ara ve versiyonlarını listele
6. Docker'ın 3 ana bileşenini (Image, Container, Registry) açıkla

---

➡️ Sonraki Bölüm: **02-Temel-Komutlar.md**
