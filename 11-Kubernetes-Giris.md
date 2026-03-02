# 🐳 DOCKER REHBERİ — BÖLÜM 11: KUBERNETES'E GİRİŞ

Docker'dan sonraki adım: Container Orchestration ile Kubernetes (K8s).

---

## Kubernetes Nedir?

**Kubernetes (K8s)**, container'ları otomatik olarak yöneten, ölçeklendiren ve orkestre eden bir platformdur.

Docker Compose vs Kubernetes:
- **Docker Compose:** Tek makine, küçük projeler
- **Kubernetes:** Çok makine (cluster), production, büyük ölçek

---

## Ne Zaman Kubernetes?

### ✅ Kubernetes Kullan

- Yüzlerce/binlerce container
- Otomatik ölçeklendirme gerekli
- High availability (yüksek erişilebilirlik)
- Multi-cloud veya hybrid cloud
- Büyük ekipler, karmaşık mikroservisler

### ❌ Docker Compose Yeterli

- Küçük projeler (5-10 container)
- Tek sunucu
- Development ortamı
- Basit deployment

---

## Temel Kavramlar

### Cluster
Kubernetes'in çalıştığı makine grubu.

```
┌─────────────── CLUSTER ───────────────┐
│                                        │
│  ┌──────────┐  ┌──────────┐          │
│  │  Master  │  │  Worker  │          │
│  │   Node   │  │   Node   │          │
│  └──────────┘  └──────────┘          │
│                                        │
└────────────────────────────────────────┘
```

---

### Pod
En küçük deployment birimi. Bir veya daha fazla container içerir.

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
```

**Çalıştır:**
```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod nginx-pod
```

---

### Deployment
Pod'ların yönetimi, scaling, update.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3  # 3 pod oluştur
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25-alpine
        ports:
        - containerPort: 80
```

**Çalıştır:**
```bash
kubectl apply -f deployment.yaml

# Durumu kontrol et
kubectl get deployments
kubectl get pods

# Scale et
kubectl scale deployment nginx-deployment --replicas=5

# Rolling update
kubectl set image deployment/nginx-deployment nginx=nginx:1.26-alpine
```

---

### Service
Pod'lara network erişimi sağlar.

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

**Service Tipleri:**
- **ClusterIP:** Sadece cluster içinden (varsayılan)
- **NodePort:** Dışarıdan node IP:port ile
- **LoadBalancer:** Cloud load balancer oluşturur

---

## Local Kubernetes Kurulum

### 1. Minikube (Öğrenme için)

```bash
# Windows - Chocolatey ile
choco install minikube

# Mac
brew install minikube

# Linux
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Başlat
minikube start

# Dashboard aç
minikube dashboard

# Cluster durumu
kubectl cluster-info
kubectl get nodes
```

---

### 2. Docker Desktop Kubernetes

**Windows/Mac Docker Desktop'ta:**
1. Settings → Kubernetes
2. "Enable Kubernetes" ✅
3. Apply & Restart

```bash
# Context değiştir
kubectl config get-contexts
kubectl config use-context docker-desktop
```

---

### 3. kubectl Kurulum

```bash
# Windows
choco install kubernetes-cli

# Mac
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Doğrula
kubectl version --client
```

---

## İlk Kubernetes Uygulaması

### Basit Web Uygulaması

**1. Deployment oluştur:**

```yaml
# app-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
```

**2. Service oluştur:**

```yaml
# app-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30001
```

**3. Deploy et:**

```bash
kubectl apply -f app-deployment.yaml
kubectl apply -f app-service.yaml

# Minikube'de aç
minikube service web-service

# Docker Desktop'ta
# http://localhost:30001
```

---

## ConfigMap ve Secret

### ConfigMap (Configuration)

```yaml
# config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db:5432"
  log_level: "info"
  api_version: "v1"
```

**Deployment'ta kullan:**

```yaml
spec:
  containers:
  - name: app
    image: my-app
    env:
    - name: DATABASE_URL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: database_url
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: log_level
```

---

### Secret (Hassas veriler)

```bash
# Secret oluştur (komut ile)
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=sifre123

# YAML ile
echo -n 'admin' | base64      # YWRtaW4=
echo -n 'sifre123' | base64   # c2lmcmUxMjM=
```

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=
  password: c2lmcmUxMjM=
```

**Deployment'ta kullan:**

```yaml
spec:
  containers:
  - name: app
    image: my-app
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
```

---

## Persistent Storage

### PersistentVolumeClaim

```yaml
# pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

**Deployment'ta kullan:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15-alpine
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
```

---

## Namespace

Kaynakları izole etme.

```bash
# Namespace oluştur
kubectl create namespace development
kubectl create namespace production

# Namespace listele
kubectl get namespaces

# Belirli namespace'e deploy et
kubectl apply -f app.yaml -n development

# Varsayılan namespace değiştir
kubectl config set-context --current --namespace=development
```

---

## Gerçek Proje: Full Stack K8s

### Proje Yapısı

```
k8s-fullstack/
├── namespace.yaml
├── configmap.yaml
├── secret.yaml
├── postgres-pvc.yaml
├── postgres-deployment.yaml
├── postgres-service.yaml
├── backend-deployment.yaml
├── backend-service.yaml
├── frontend-deployment.yaml
└── frontend-service.yaml
```

---

### 1. Namespace

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: myapp
```

---

### 2. ConfigMap

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: myapp
data:
  POSTGRES_DB: "myappdb"
  POSTGRES_HOST: "postgres-service"
  API_URL: "http://backend-service:3000"
```

---

### 3. Secret

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: myapp
type: Opaque
stringData:
  POSTGRES_USER: "appuser"
  POSTGRES_PASSWORD: "supersecret"
```

---

### 4. PostgreSQL

```yaml
# postgres-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: myapp
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi

---
# postgres-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: myapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15-alpine
        envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secrets
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: postgres-pvc

---
# postgres-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  namespace: myapp
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

---

### 5. Backend

```yaml
# backend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: myapp-backend:1.0
        envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secrets
        ports:
        - containerPort: 3000
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
# backend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: myapp
spec:
  selector:
    app: backend
  ports:
  - port: 3000
    targetPort: 3000
```

---

### 6. Frontend

```yaml
# frontend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: myapp-frontend:1.0
        envFrom:
        - configMapRef:
            name: app-config
        ports:
        - containerPort: 80

---
# frontend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: myapp
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
```

---

### Deploy Etme

```bash
# Tüm dosyaları deploy et
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f postgres-pvc.yaml
kubectl apply -f postgres-deployment.yaml
kubectl apply -f postgres-service.yaml
kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-service.yaml
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml

# Veya tek komutla
kubectl apply -f .

# Durumu kontrol et
kubectl get all -n myapp

# Loglara bak
kubectl logs -f deployment/backend -n myapp

# Port forward (local test)
kubectl port-forward service/frontend-service 8080:80 -n myapp
# http://localhost:8080
```

---

## Yararlı Komutlar

```bash
# Genel
kubectl get all                    # Tüm kaynaklar
kubectl get pods                   # Pod'lar
kubectl get deployments            # Deployment'lar
kubectl get services               # Service'ler

# Detay
kubectl describe pod pod-name      # Pod detayı
kubectl logs pod-name              # Pod logları
kubectl logs -f pod-name           # Canlı log
kubectl exec -it pod-name -- sh    # Pod içine gir

# Düzenleme
kubectl edit deployment name       # Deployment'ı düzenle
kubectl delete pod pod-name        # Pod'u sil (yeniden oluşur)
kubectl scale deployment name --replicas=5

# Debug
kubectl get events                 # Cluster olayları
kubectl top nodes                  # Node kaynak kullanımı
kubectl top pods                   # Pod kaynak kullanımı
```

---

## Docker Compose → Kubernetes

### Kompose ile otomatik dönüşüm

```bash
# Kompose kur
curl -L https://github.com/kubernetes/kompose/releases/download/v1.31.2/kompose-linux-amd64 -o kompose
sudo mv kompose /usr/local/bin/
sudo chmod +x /usr/local/bin/kompose

# Docker Compose'u K8s YAML'a çevir
kompose convert -f docker-compose.yml

# Oluşan dosyaları deploy et
kubectl apply -f .
```

---

## Helm - Kubernetes Package Manager

```bash
# Helm kur
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Chart kur
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-wordpress bitnami/wordpress

# Kendi chart'ını oluştur
helm create myapp

# Deploy et
helm install myapp-release ./myapp

# Güncelle
helm upgrade myapp-release ./myapp

# Kaldır
helm uninstall myapp-release
```

---

## Best Practices

### ✅ Yapılması Gerekenler

1. **Her zaman resource limit belirt**
   ```yaml
   resources:
     limits:
       memory: "256Mi"
       cpu: "500m"
     requests:
       memory: "128Mi"
       cpu: "250m"
   ```

2. **Liveness ve Readiness probe kullan**
3. **Namespace ile izolas myon**
4. **Secret için dış araç kullan** (Vault, Sealed Secrets)
5. **Image tag olarak `latest` kullanma**

---

### ❌ Yapılmaması Gerekenler

1. ❌ Pod doğrudan oluşturmak (Deployment kullan)
2. ❌ Secret'ları plain text gömmek
3. ❌ Production'da `kubectl apply` (CI/CD kullan)
4. ❌ Resource limit belirlemeden büyük cluster

---

## 🎯 Özet

**Docker → Kubernetes Karşılaştırması:**

| Docker Compose        | Kubernetes           |
|-----------------------|----------------------|
| `docker-compose.yml`  | YAML manifests       |
| `docker compose up`   | `kubectl apply`      |
| Container             | Pod                  |
| Service               | Service + Ingress    |
| Volume                | PersistentVolume     |
| .env                  | ConfigMap + Secret   |
| Single host           | Cluster (multi-node) |

**Öğrenme Yolu:**
1. ✅ Docker'ı iyi öğren (bu rehber)
2. ✅ Minikube ile yerel K8s dene
3. ✅ Basit uygulamayı deploy et
4. ➡️ Cloud K8s dene (GKE, EKS, AKS)
5. ➡️ Helm öğren
6. ➡️ GitOps (ArgoCD, Flux)

---

## 🎓 Alıştırma

1. Minikube kur ve nginx deploy et
2. 3 replica ile bir deployment oluştur
3. ConfigMap ve Secret kullan
4. Persistent volume ile PostgreSQL çalıştır
5. Docker Compose projesini Kubernetes'e taşı
6. Rolling update yap (image version değiştir)

---

**Sonraki Bölüm:** [12-CI-CD-Pipelines.md](12-CI-CD-Pipelines.md) → Otomatik deployment
