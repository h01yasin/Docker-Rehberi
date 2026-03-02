# 🐳 DOCKER REHBERİ — BÖLÜM 12: CI/CD PIPELINES

Docker ile otomatik build, test ve deployment.

---

## CI/CD Nedir?

**CI (Continuous Integration):** Kod değişikliklerini otomatik test et ve entegre et.  
**CD (Continuous Deployment):** Test geçen kodu otomatik deploy et.

```
Developer Push → CI/CD Pipeline → Build → Test → Deploy
     ↓              ↓                ↓       ↓       ↓
   GitHub       GitHub Actions     Docker   Tests  Production
```

---

## 1. GitHub Actions

### Basit Docker Build & Push

**.github/workflows/docker-build.yml:**

```yaml
name: Docker Build and Push

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Login to Docker Hub
      uses: docker/login-action@v3
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_TOKEN }}

    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: |
          myusername/myapp:latest
          myusername/myapp:${{ github.sha }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

**GitHub Secrets ekle:**
1. Repository → Settings → Secrets and variables → Actions
2. `DOCKER_USERNAME` ve `DOCKER_TOKEN` ekle

---

### Multi-Stage Build ile Test

```yaml
name: Build, Test, Deploy

on:
  push:
    branches: [ main, develop ]

env:
  IMAGE_NAME: myusername/myapp
  
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Build test image
      run: docker build --target test -t myapp:test .
    
    - name: Run tests
      run: docker run --rm myapp:test npm test
    
    - name: Run linting
      run: docker run --rm myapp:test npm run lint

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
    
    - name: Login to Docker Hub
      uses: docker/login-action@v3
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_TOKEN }}
    
    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        target: production
        push: true
        tags: |
          ${{ env.IMAGE_NAME }}:latest
          ${{ env.IMAGE_NAME }}:${{ github.sha }}
          ${{ env.IMAGE_NAME }}:v${{ github.run_number }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    
    steps:
    - name: Deploy to server
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SERVER_HOST }}
        username: ${{ secrets.SERVER_USER }}
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        script: |
          cd /var/www/myapp
          docker compose pull
          docker compose up -d
          docker system prune -f
```

---

### Dockerfile (Multi-stage)

```dockerfile
# Test stage
FROM node:20-alpine AS test
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run lint
RUN npm test

# Build stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

---

## 2. GitLab CI/CD

### .gitlab-ci.yml

```yaml
stages:
  - build
  - test
  - deploy

variables:
  IMAGE_NAME: registry.gitlab.com/$CI_PROJECT_PATH
  DOCKER_DRIVER: overlay2
  
before_script:
  - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $IMAGE_NAME:$CI_COMMIT_SHA .
    - docker push $IMAGE_NAME:$CI_COMMIT_SHA
  only:
    - main
    - develop

test:
  stage: test
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker pull $IMAGE_NAME:$CI_COMMIT_SHA
    - docker run --rm $IMAGE_NAME:$CI_COMMIT_SHA npm test
  only:
    - main
    - develop

deploy-staging:
  stage: deploy
  image: alpine:latest
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
  script:
    - ssh -o StrictHostKeyChecking=no $SERVER_USER@$STAGING_SERVER "
        cd /var/www/app &&
        docker compose pull &&
        docker compose up -d &&
        docker system prune -f
      "
  only:
    - develop
  environment:
    name: staging
    url: https://staging.example.com

deploy-production:
  stage: deploy
  image: alpine:latest
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
  script:
    - ssh -o StrictHostKeyChecking=no $SERVER_USER@$PROD_SERVER "
        cd /var/www/app &&
        docker compose pull &&
        docker compose up -d --no-deps --build app &&
        docker system prune -f
      "
  only:
    - main
  when: manual  # Manuel onay gerekli
  environment:
    name: production
    url: https://example.com
```

---

## 3. Jenkins Pipeline

### Jenkinsfile

```groovy
pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'myusername/myapp'
        DOCKER_CREDENTIALS = credentials('docker-hub-credentials')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    docker.image("${IMAGE_NAME}:${env.BUILD_NUMBER}").inside {
                        sh 'npm test'
                        sh 'npm run lint'
                    }
                }
            }
        }
        
        stage('Push') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-hub-credentials') {
                        docker.image("${IMAGE_NAME}:${env.BUILD_NUMBER}").push()
                        docker.image("${IMAGE_NAME}:${env.BUILD_NUMBER}").push('latest')
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                sshagent(['ssh-credentials']) {
                    sh '''
                        ssh user@server "
                            cd /var/www/app &&
                            docker compose pull &&
                            docker compose up -d &&
                            docker system prune -f
                        "
                    '''
                }
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
            // Mail gönder, Slack bildir, vb.
        }
    }
}
```

---

## 4. Docker Compose ile Deploy

### Server'da docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    image: myusername/myapp:latest
    restart: always
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://db:5432/mydb
    env_file:
      - .env.production
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    restart: always
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - app
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  postgres-data:
```

---

### Deploy Script

```bash
#!/bin/bash
# deploy.sh

set -e  # Hata olursa dur

echo "🚀 Starting deployment..."

# Yeni image'ı çek
echo "📥 Pulling latest image..."
docker compose pull app

# Yeni container'ı başlat
echo "🔄 Updating containers..."
docker compose up -d --no-deps --build app

# Bekle
echo "⏳ Waiting for health check..."
sleep 5

# Health check
if curl -f http://localhost:3000/health; then
  echo "✅ Deployment successful!"
  
  # Eski image'ları temizle
  docker image prune -f
else
  echo "❌ Deployment failed!"
  echo "🔄 Rolling back..."
  docker compose up -d --force-recreate app
  exit 1
fi

echo "🧹 Cleaning up..."
docker system prune -f

echo "✨ Done!"
```

---

## 5. Zero-Downtime Deployment

### Blue-Green Deployment

```bash
#!/bin/bash
# blue-green-deploy.sh

BLUE_PORT=3000
GREEN_PORT=3001
NGINX_PORT=80

# Hangi renk aktif?
if docker ps | grep -q app-blue; then
  OLD_COLOR="blue"
  NEW_COLOR="green"
  OLD_PORT=$BLUE_PORT
  NEW_PORT=$GREEN_PORT
else
  OLD_COLOR="green"
  NEW_COLOR="blue"
  OLD_PORT=$GREEN_PORT
  NEW_PORT=$BLUE_PORT
fi

echo "🚀 Deploying to $NEW_COLOR..."

# Yeni version'u başlat
docker run -d \
  --name app-$NEW_COLOR \
  -p $NEW_PORT:3000 \
  -e NODE_ENV=production \
  myusername/myapp:latest

# Health check
echo "⏳ Waiting for $NEW_COLOR to be ready..."
sleep 10

if curl -f http://localhost:$NEW_PORT/health; then
  echo "✅ $NEW_COLOR is healthy"
  
  # Nginx'i yeni port'a yönlendir
  # (Bu kısım nginx config'i günceller)
  
  echo "🔄 Switching traffic to $NEW_COLOR..."
  # Nginx reload
  docker exec nginx nginx -s reload
  
  # Eski container'ı durdur
  echo "🛑 Stopping $OLD_COLOR..."
  docker stop app-$OLD_COLOR
  docker rm app-$OLD_COLOR
  
  echo "✨ Deployment complete!"
else
  echo "❌ $NEW_COLOR failed health check"
  docker stop app-$NEW_COLOR
  docker rm app-$NEW_COLOR
  exit 1
fi
```

---

## 6. Kubernetes ile CI/CD

### ArgoCD (GitOps)

```yaml
# argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://github.com/myuser/myapp-k8s
    targetRevision: HEAD
    path: k8s
  
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  
  syncPolicy:
    automated:
      prune: true      # Gereksiz kaynakları sil
      selfHeal: true   # Manuel değişiklikleri geri al
      allowEmpty: false
    syncOptions:
    - CreateNamespace=true
```

**Kullanım:**
```bash
# ArgoCD kur
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# UI'a eriş
kubectl port-forward svc/argocd-server -n argocd 8080:443

# App deploy
kubectl apply -f argocd-application.yaml

# Her git push otomatik deploy olur!
```

---

## 7. GitHub Container Registry

GitHub Packages ile image hosting.

```yaml
name: Build and Push to GHCR

on:
  push:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Login to GitHub Container Registry
      uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=semver,pattern={{version}}
          type=semver,pattern={{major}}.{{minor}}
          type=sha
    
    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
```

**Çıktı:**
```
ghcr.io/username/repo:main
ghcr.io/username/repo:sha-abc123
ghcr.io/username/repo:v1.2.3
```

---

## 8. Self-Hosted Runner

GitHub Actions'ı kendi sunucunda çalıştır.

```bash
# Server'a runner kur
mkdir actions-runner && cd actions-runner

# Download
curl -o actions-runner-linux-x64-2.311.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.311.0/actions-runner-linux-x64-2.311.0.tar.gz

tar xzf ./actions-runner-linux-x64-2.311.0.tar.gz

# Configure (GitHub repo → Settings → Actions → Runners → New)
./config.sh --url https://github.com/username/repo --token YOUR_TOKEN

# Service olarak çalıştır
sudo ./svc.sh install
sudo ./svc.sh start
```

**Workflow'da kullan:**
```yaml
jobs:
  deploy:
    runs-on: self-hosted  # Runner'ı kullan
    steps:
    - uses: actions/checkout@v4
    - run: docker compose up -d
```

---

## 9. Docker Image Security Scan

### Trivy

```yaml
# .github/workflows/security-scan.yml
name: Security Scan

on:
  push:
    branches: [ main ]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Build image
      run: docker build -t myapp:${{ github.sha }} .
    
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: myapp:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: Upload results to GitHub Security
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'
```

---

## 10. Complete Production Pipeline

### Tüm özellikleri içeren pipeline

```yaml
name: Production Pipeline

on:
  push:
    branches: [ main, develop ]
    tags: [ 'v*' ]
  pull_request:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # 1. Lint & Test
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Run linting
      run: docker build --target lint -t lint .
    
    - name: Run tests
      run: docker build --target test -t test .
    
    - name: Code coverage
      run: |
        docker run --rm test npm run coverage
        # Upload to Codecov
  
  # 2. Security Scan
  security:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Build image
      run: docker build -t scan-target .
    
    - name: Trivy scan
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: scan-target
        severity: 'CRITICAL,HIGH'
        exit-code: '1'  # Kritik hata varsa fail
  
  # 3. Build & Push
  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    if: github.event_name != 'pull_request'
    
    steps:
    - uses: actions/checkout@v4
    
    - uses: docker/setup-buildx-action@v3
    
    - uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - uses: docker/metadata-action@v5
      id: meta
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=semver,pattern={{version}}
          type=sha
    
    - uses: docker/build-push-action@v5
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
  
  # 4. Deploy Staging
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    environment:
      name: staging
      url: https://staging.example.com
    
    steps:
    - uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.STAGING_HOST }}
        username: ${{ secrets.SSH_USER }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /var/www/app
          docker compose pull
          docker compose up -d
  
  # 5. Deploy Production
  deploy-production:
    needs: build
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/tags/v')
    environment:
      name: production
      url: https://example.com
    
    steps:
    - uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.PROD_HOST }}
        username: ${{ secrets.SSH_USER }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /var/www/app
          docker compose pull
          docker compose up -d --no-deps app
          
    - name: Notify Slack
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        text: 'Production deployment completed!'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

---

## 🎯 Best Practices

### ✅ Yapılması Gerekenler

1. **Multi-stage build kullan** (test, build, production)
2. **Her commit'te test çalıştır**
3. **Security scan ekle** (Trivy, Snyk)
4. **Secrets'ı güvenli sakla** (GitHub Secrets, Vault)
5. **Tag stratejisi belirle** (semver, sha, branch)
6. **Staging environment kullan**
7. **Automated rollback**
8. **Health check'ler ekle**

---

### ❌ Yapılmaması Gerekenler

1. ❌ Production'a direkt push (manuel approval ekle)
2. ❌ Secrets'ı kod içine göm
3. ❌ Test olmadan deploy
4. ❌ `latest` tag ile production
5. ❌ Backup almadan database migration

---

## 🎓 Alıştırma

1. GitHub Actions ile basit pipeline oluştur
2. Docker Hub'a otomatik push ekle
3. Multi-stage Dockerfile yaz (test+prod)
4. Trivy ile güvenlik taraması ekle
5. Staging ve production environment'ları ayarla
6. Blue-green deployment scriptini çalıştır

---

**Önceki Bölüm:** [11-Kubernetes-Giris.md](11-Kubernetes-Giris.md)  
**Sonraki:** README'yi güncelle ve GitHub'a push et! 🚀
