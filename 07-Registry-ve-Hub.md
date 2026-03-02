# 🐳 DOCKER REHBERİ — BÖLÜM 7: REGISTRY VE DOCKER HUB

---

## Registry Nedir?

Image'ları depolayan ve dağıtan servis.

```
Sen build et →  Registry'ye push et  →  Herkes pull edebilir
```

Örnekler:
- **Docker Hub** — hub.docker.com (en popüler, ücretsiz)
- **GitHub Container Registry** — ghcr.io
- **AWS ECR** — Amazon'un registry'si
- **Google Artifact Registry**
- **Azure Container Registry**
- **Self-hosted** — kendi sunucunda

---

## Docker Hub

### Hesap Aç
1. https://hub.docker.com adresine git
2. Kayıt ol (kullanıcı adı önemli, image isimlerinde kullanılacak)

### Giriş Yap
```bash
docker login
# Username: kullaniciadir
# Password: ****

# Başarılıysa:
# Login Succeeded
```

### Image Tag'le

Image'ın formatı: `kullaniciadir/image-adi:tag`

```bash
# Mevcut image'ı tag'le
docker tag myapp:latest kullaniciadir/myapp:latest
docker tag myapp:latest kullaniciadir/myapp:v1.0

# veya build ederken direkt tag'le
docker build -t kullaniciadir/myapp:latest .
docker build -t kullaniciadir/myapp:v1.0 .
```

### Hub'a Push Et
```bash
docker push kullaniciadir/myapp:latest
docker push kullaniciadir/myapp:v1.0

# Tüm tag'leri push
docker push kullaniciadir/myapp --all-tags
```

### Hub'dan Pull Et
```bash
docker pull kullaniciadir/myapp:latest

# Başka biri de kullanabilir:
docker run kullaniciadir/myapp:latest
```

---

## Versiyon Yönetimi (Semantic Versioning)

```bash
docker build -t kullaniciadir/myapp:1.0.0 .
docker build -t kullaniciadir/myapp:1.0 .
docker build -t kullaniciadir/myapp:1 .
docker build -t kullaniciadir/myapp:latest .

# Hepsini push et
docker push kullaniciadir/myapp:1.0.0
docker push kullaniciadir/myapp:1.0
docker push kullaniciadir/myapp:1
docker push kullaniciadir/myapp:latest
```

---

## GitHub Container Registry (ghcr.io)

GitHub Actions ile süper uyumlu!

### Token Al
1. GitHub → Settings → Developer settings → Personal access tokens
2. `write:packages` ve `read:packages` izinlerini ver

### Giriş
```bash
echo $GITHUB_TOKEN | docker login ghcr.io -u GITHUB_KULLANICI_ADIN --password-stdin
```

### Push
```bash
docker build -t ghcr.io/kullaniciadir/myapp:latest .
docker push ghcr.io/kullaniciadir/myapp:latest
```

---

## GitHub Actions ile Otomatik Build + Push

`.github/workflows/docker.yml`:
```yaml
name: Docker Build & Push

on:
  push:
    branches:
      - main
    tags:
      - "v*"

jobs:
  build-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Docker Hub'a giriş
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Meta bilgilerini hazırla
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: kullaniciadir/myapp
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=raw,value=latest

      - name: Build et ve Push et
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
```

---

## Private Registry (Self-Hosted)

### Basit Registry Kur
```bash
docker run -d \
  --name registry \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  --restart unless-stopped \
  registry:2
```

### Kullan
```bash
# Tag'le
docker tag myapp localhost:5000/myapp:latest

# Push
docker push localhost:5000/myapp:latest

# Pull
docker pull localhost:5000/myapp:latest
```

### Registry'deki Image'ları Listele
```bash
curl http://localhost:5000/v2/_catalog
# {"repositories":["myapp"]}

curl http://localhost:5000/v2/myapp/tags/list
# {"name":"myapp","tags":["latest"]}
```

---

## Image Temizliği

```bash
# Kullanılmayan image'ları sil
docker image prune

# Tüm kullanılmayan kaynakları sil
docker system prune

# Detay göster
docker system df

# Agresif temizlik (durdurulmuş container + kullanılmayan image + cache)
docker system prune -af
```

---

## Pratik Örnek: Projeyi Hub'a Push Et

```bash
# 1. Docker Hub'a giriş
docker login

# 2. Projeyi build et
cd fullstack-docker
docker build -t yasin/todo-backend:1.0.0 ./backend
docker build -t yasin/todo-backend:latest ./backend

# 3. Push et
docker push yasin/todo-backend:1.0.0
docker push yasin/todo-backend:latest

# 4. Başka makinede çalıştır
docker run -d \
  -p 5000:5000 \
  -e DB_HOST=localhost \
  yasin/todo-backend:latest
```

---

## 🎓 Alıştırmalar

1. Docker Hub hesabı oluştur ve ilk image'ını push et
2. README ve açıklama ekle
3. GitHub Actions ile otomatik build pipeline kur
4. Multi-architecture image oluştur (amd64 + arm64)
5. Private Docker Hub repository oluştur ve push et
6. GitHub Container Registry (ghcr.io) kullan
7. Local private registry kur ve image push/pull yap
8. Image'a tag stratejisi uygula: `latest`, `v1.0.0`, `sha-abc123`
9. Docker Hub'da automated build ayarla

---

➡️ Sonraki Bölüm: **08-Best-Practices-ve-Guvenlik.md**
