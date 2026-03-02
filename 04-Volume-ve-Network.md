# 🐳 DOCKER REHBERİ — BÖLÜM 4: VOLUME VE NETWORK

---

## VOLUME

### Neden Volume?
Container silindiğinde içindeki veriler de silinir.
Volume ile veriyi container dışında tutarsın.

```
Container ──── Volume ──── Disk
  silinir      kalır       kalır
```

---

## Volume Türleri

### 1. Named Volume (Önerilen)
```bash
# Volume oluştur
docker volume create mydata

# Volume listele
docker volume ls

# Volume detayı
docker volume inspect mydata

# Volume sil
docker volume rm mydata

# Kullanılmayan volume'ları sil
docker volume prune
```

Container'a bağla:
```bash
docker run -d \
  -v mydata:/var/lib/postgresql/data \
  --name postgres-db \
  postgres:16
```

### 2. Bind Mount
Bilgisayarındaki gerçek bir klasörü container'a bağlar.
Geliştirme ortamında çok kullanışlı!

```bash
# Windows
docker run -d \
  -v C:\Users\Yasin\projeler\myapp:/app \
  -p 3000:3000 \
  node:20

# Linux/Mac
docker run -d \
  -v /home/yasin/myapp:/app \
  -p 3000:3000 \
  node:20
```

**Kullanım senaryosu:** Kodu düzenle → container otomatik değişiklikleri görür!

### 3. tmpfs Mount (Geçici, RAM'de)
```bash
docker run -d \
  --tmpfs /tmp \
  nginx
```

---

## Pratik Volume Örnekleri

### PostgreSQL verisi kalıcı tutma
```bash
docker volume create pgdata

docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=sifre123 \
  -e POSTGRES_DB=benim_db \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16

# Container sil, veri hala duruyor
docker rm -f postgres

# Yeni container eski veriyle başlar
docker run -d \
  --name postgres2 \
  -e POSTGRES_PASSWORD=sifre123 \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16
```

### Geliştirme ortamı (hot reload)
```bash
docker run -d \
  --name dev-app \
  -v $(pwd):/app \     # Linux/Mac
  -w /app \
  -p 3000:3000 \
  node:20 \
  npm run dev
```

---

## NETWORK

### Network Türleri

| Tür | Açıklama |
|-----|----------|
| bridge | Varsayılan. Container'lar birbirleriyle konuşabilir |
| host | Container host'un network'ünü kullanır |
| none | Tamamen izole |
| overlay | Swarm için, birden fazla host |

---

## Network Komutları

```bash
# Network listele
docker network ls

# Network oluştur
docker network create mynet

# Network detayı
docker network inspect mynet

# Container'ı network'e bağla
docker network connect mynet benim-container

# Network sil
docker network rm mynet
```

---

## Container'lar Arası İletişim

### Aynı network'teki container'lar isimle konuşabilir!

```bash
# Network oluştur
docker network create uygulama-net

# Veritabanı container'ı
docker run -d \
  --name veritabani \
  --network uygulama-net \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=sifre \
  mongo:7

# Uygulama container'ı
docker run -d \
  --name backend \
  --network uygulama-net \
  -e MONGO_URL=mongodb://admin:sifre@veritabani:27017 \
  -p 3000:3000 \
  myapp

# Backend, "veritabani" ismiyle MongoDB'ye bağlanabilir!
# Container IP bilmene gerek yok
```

---

## Port Yönlendirme

```bash
# -p host_port:container_port
docker run -p 8080:80 nginx      # host:8080 → container:80
docker run -p 3000:3000 myapp    # host:3000 → container:3000

# Tüm interface'lere aç
docker run -p 0.0.0.0:8080:80 nginx

# Sadece localhost'a aç
docker run -p 127.0.0.1:8080:80 nginx

# Rastgele port ata
docker run -p 80 nginx
docker port <container_id>  # hangi port atandı
```

---

## Ortam Değişkenleri

```bash
# Tek değişken
docker run -e ORTAM=production myapp

# Birden fazla
docker run \
  -e DB_HOST=localhost \
  -e DB_PORT=5432 \
  -e DB_NAME=benim_db \
  myapp

# .env dosyasından
docker run --env-file .env myapp
```

`.env` dosyası:
```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=benim_db
DB_PASSWORD=sifre123
```

---

## Alıştırmalar

### Alıştırma 1: MySQL + Volume
```bash
docker volume create mysql-data

docker run -d \
  --name mysql \
  -e MYSQL_ROOT_PASSWORD=rootsifre \
  -e MYSQL_DATABASE=testdb \
  -v mysql-data:/var/lib/mysql \
  -p 3306:3306 \
  mysql:8

# MySQL'e bağlan
docker exec -it mysql mysql -u root -p
# Şifreyi gir: rootsifre
show databases;
exit;

# Container sil ve tekrar oluştur, veri hala orada!
docker rm -f mysql
docker run -d --name mysql2 -e MYSQL_ROOT_PASSWORD=rootsifre -v mysql-data:/var/lib/mysql -p 3306:3306 mysql:8
docker exec -it mysql2 mysql -u root -p
show databases;  # testdb hala var!
```

### Alıştırma 2: İki container arası iletişim
```bash
docker network create test-net

docker run -d --name pinger --network test-net alpine sleep 3600
docker run -d --name pingee --network test-net alpine sleep 3600

docker exec pinger ping -c 3 pingee  # isimle ping at!
```

---

## 🎓 Alıştırmalar

1. Named volume oluştur ve PostgreSQL container'ına bağla, verilerin kalıcı olduğunu test et
2. Bind mount kullanarak bir HTML dosyasını nginx'e bağla ve değişikliklerin canlı yansıdığını gör
3. Custom bridge network oluştur ve iki container'ı bu network'e bağla, birbirlerine ping at
4. `docker network inspect` ile network detaylarını incele
5. Bir container'ı birden fazla network'e bağla
6. Volume backup al: `docker run --rm --volumes-from db -v $(pwd):/backup alpine tar cvf /backup/db-backup.tar /var/lib/postgresql/data`
7. Tmpfs mount kullanarak geçici veri sakla

---

➡️ Sonraki Bölüm: **05-Docker-Compose.md**
