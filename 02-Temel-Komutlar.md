# 🐳 DOCKER REHBERİ — BÖLÜM 2: TEMEL KOMUTLAR

---

## Image Komutları

```bash
# Image indir
docker pull ubuntu:22.04
docker pull nginx
docker pull node:20

# İndirilen image'ları listele
docker images
docker image ls

# Image sil
docker rmi nginx
docker image rm ubuntu:22.04

# Image hakkında detay
docker inspect nginx

# Tüm kullanılmayan image'ları sil
docker image prune -a
```

---

## Container Komutları

```bash
# Container çalıştır
docker run nginx

# Arka planda (detached) çalıştır
docker run -d nginx

# İsim vererek çalıştır
docker run -d --name benim-nginx nginx

# Port yönlendir (host:container)
docker run -d -p 8080:80 nginx
# Tarayıcıda http://localhost:8080 aç

# Çalışan container'ları listele
docker ps

# Tüm container'ları listele (durmuşlar dahil)
docker ps -a

# Container durdur
docker stop benim-nginx
docker stop <container_id>

# Container sil
docker rm benim-nginx

# Çalışan container'ı zorla sil
docker rm -f benim-nginx

# Container başlat (durdurulmuşsa)
docker start benim-nginx

# Container yeniden başlat
docker restart benim-nginx
```

---

## Container İçine Girme

```bash
# Çalışan container'a bağlan (bash)
docker exec -it benim-nginx bash

# Çalışan container'a bağlan (sh - bash yoksa)
docker exec -it benim-nginx sh

# Tek komut çalıştır
docker exec benim-nginx ls /etc/nginx

# Yeni container aç ve içine gir
docker run -it ubuntu:22.04 bash
```

**`-it` ne demek?**
- `-i` → Interaktif (klavye girişi açık)
- `-t` → Terminal (güzel görünüm için)

---

## Log ve İzleme

```bash
# Container loglarını gör
docker logs benim-nginx

# Canlı log takibi
docker logs -f benim-nginx

# Son 50 satır
docker logs --tail 50 benim-nginx

# Container kaynak kullanımı (CPU/RAM)
docker stats

# Belirli container stats
docker stats benim-nginx

# Container içindeki prosesler
docker top benim-nginx
```

---

## Temizlik Komutları

```bash
# Durmuş container'ları sil
docker container prune

# Kullanılmayan image'ları sil
docker image prune

# Kullanılmayan volume'ları sil
docker volume prune

# Her şeyi temizle (container, image, network, cache)
docker system prune -a

# Ne kadar yer kaplıyor
docker system df
```

---

## Pratik Alıştırmalar

### Alıştırma 1: Nginx web sunucusu çalıştır
```bash
docker run -d -p 8080:80 --name web nginx
# Tarayıcıda http://localhost:8080 aç
docker logs web
docker stop web
docker rm web
```

### Alıştırma 2: Ubuntu container'a gir ve paket kur
```bash
docker run -it ubuntu:22.04 bash
# İçeri girince:
apt-get update
apt-get install -y curl
curl https://example.com
exit
```

### Alıştırma 3: Birden fazla container çalıştır
```bash
docker run -d -p 8081:80 --name web1 nginx
docker run -d -p 8082:80 --name web2 nginx
docker run -d -p 8083:80 --name web3 nginx
docker ps
docker stop web1 web2 web3
docker rm web1 web2 web3
```

---

## En Çok Kullanılan Kısayollar

```bash
# Tüm container'ları durdur
docker stop $(docker ps -q)

# Tüm container'ları sil
docker rm $(docker ps -aq)

# Çalışan container ID'lerini al
docker ps -q

# Container ID'sini kısaltma ile kullanabilirsin
docker stop ab3f  # tam ID yazmak zorunda değilsin
```

---

## 🎓 Alıştırmalar

1. **nginx** container'ı başlat, port 8080'de yayınla
2. Container içine gir (`exec`) ve `ls /usr/share/nginx/html` komutunu çalıştır
3. Çalışan tüm container'ları listele ve CPU/Memory kullanımlarını gör (`stats`)
4. Bir container'ın son 50 log satırını görüntüle
5. Tüm durmuş container'ları tek komutla sil
6. `docker system df` ile disk kullanımını kontrol et ve temizlik yap
7. **alpine** image'ı ile interaktif bir container başlat ve içinde `apk add curl` ile curl kur

---

➡️ Sonraki Bölüm: **03-Dockerfile.md**
