# 🐳 DOCKER REHBERİ — BÖLÜM 10: MONİTORİNG VE LOGGING

Container'ları izleme, log toplama ve analiz etme.

---

## 1. Temel Monitoring

### Docker Stats

Real-time kaynak kullanımını gösterir:

```bash
# Tüm container'lar
docker stats

# Belirli container
docker stats my-app

# Tek sefer göster (stream yok)
docker stats --no-stream

# Formatla
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

**Çıktı:**
```
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %
abc123         my-app    0.50%     256MiB / 2GiB        12.5%
def456         db        2.30%     512MiB / 2GiB        25.0%
```

---

### Docker Inspect

Container hakkında detaylı bilgi:

```bash
# Tüm bilgiler
docker inspect my-app

# Belirli alan
docker inspect --format='{{.State.Status}}' my-app

# Network bilgileri
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-app

# Environment variables
docker inspect --format='{{.Config.Env}}' my-app
```

---

## 2. Log Yönetimi

### Docker Logs

```bash
# Tüm loglar
docker logs my-app

# Son 100 satır
docker logs --tail 100 my-app

# Canlı takip
docker logs -f my-app

# Zaman damgası ile
docker logs -t my-app

# Belli bir tarihten sonrası
docker logs --since "2024-01-01" my-app

# Son 10 dakika
docker logs --since 10m my-app

# Belirli zaman aralığı
docker logs --since "2024-01-01T10:00:00" --until "2024-01-01T12:00:00" my-app
```

---

### Log Driver'lar

Docker farklı log sürücülerini destekler:

```bash
# Varsayılan: json-file
docker run --log-driver json-file nginx

# Syslog'a gönder
docker run --log-driver syslog --log-opt syslog-address=tcp://192.168.1.100:514 nginx

# Log yok (test için)
docker run --log-driver none nginx

# Journald (systemd)
docker run --log-driver journald nginx
```

**Docker Compose:**
```yaml
services:
  app:
    image: nginx
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

---

### Log Rotation

Log dosyalarının büyümesini engellemek için:

**daemon.json (Tüm container'lar için):**
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

**Belirli container için:**
```bash
docker run \
  --log-opt max-size=10m \
  --log-opt max-file=5 \
  nginx
```

---

## 3. Prometheus + Grafana (İleri Seviye)

Modern monitoring stack.

### docker-compose.yml

```yaml
version: '3.8'

services:
  # Uygulama
  app:
    image: my-app:latest
    ports:
      - "3000:3000"
    networks:
      - monitoring

  # Prometheus - Metrik toplama
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    networks:
      - monitoring

  # Grafana - Görselleştirme
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - monitoring

  # cAdvisor - Container metrikleri
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    networks:
      - monitoring

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus-data:
  grafana-data:
```

---

### prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  # Prometheus kendisi
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # cAdvisor - Container metrikleri
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  # Uygulaman (metrics endpoint varsa)
  - job_name: 'my-app'
    static_configs:
      - targets: ['app:3000']
```

---

### Kullanım

```bash
# Başlat
docker compose up -d

# Prometheus: http://localhost:9090
# Grafana: http://localhost:3001 (admin/admin)
# cAdvisor: http://localhost:8080
```

**Grafana'da:**
1. Data Source ekle → Prometheus → http://prometheus:9090
2. Dashboard import et → 193 (Docker izleme)
3. Container CPU, Memory, Network göreceksin

---

## 4. ELK Stack (Elasticsearch + Logstash + Kibana)

Log toplama ve analiz için güçlü çözüm.

### docker-compose.yml

```yaml
version: '3.8'

services:
  # Elasticsearch - Log saklama
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data
    networks:
      - elk

  # Kibana - Görselleştirme
  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch
    networks:
      - elk

  # Logstash - Log işleme
  logstash:
    image: docker.elastic.co/logstash/logstash:8.11.0
    ports:
      - "5000:5000/tcp"
      - "5000:5000/udp"
      - "9600:9600"
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    depends_on:
      - elasticsearch
    networks:
      - elk

  # Uygulama - Logları Logstash'e gönder
  app:
    image: my-app:latest
    logging:
      driver: syslog
      options:
        syslog-address: "tcp://logstash:5000"
    networks:
      - elk

networks:
  elk:
    driver: bridge

volumes:
  elasticsearch-data:
```

---

### logstash.conf

```conf
input {
  tcp {
    port => 5000
    type => syslog
  }
  udp {
    port => 5000
    type => syslog
  }
}

filter {
  if [type] == "syslog" {
    grok {
      match => { "message" => "%{SYSLOGTIMESTAMP:syslog_timestamp} %{SYSLOGHOST:syslog_hostname} %{DATA:syslog_program}(?:\[%{POSINT:syslog_pid}\])?: %{GREEDYDATA:syslog_message}" }
    }
    date {
      match => [ "syslog_timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "docker-logs-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

---

### Kullanım

```bash
# Başlat
docker compose up -d

# Kibana: http://localhost:5601
# Elasticsearch: http://localhost:9200

# Kibana'da index pattern oluştur: docker-logs-*
# Discover sekmesinden logları gör
```

---

## 5. Basit Log Toplama (Fluentd)

ELK'ye alternatif hafif çözüm.

### docker-compose.yml

```yaml
version: '3.8'

services:
  # Fluentd - Log toplayıcı
  fluentd:
    build: ./fluentd
    ports:
      - "24224:24224"
      - "24224:24224/udp"
    volumes:
      - ./fluentd/conf:/fluentd/etc
      - ./logs:/fluentd/log
    networks:
      - logging

  # Uygulama
  app:
    image: nginx
    logging:
      driver: fluentd
      options:
        fluentd-address: localhost:24224
        tag: docker.nginx
    networks:
      - logging

networks:
  logging:
    driver: bridge
```

---

### fluentd/Dockerfile

```dockerfile
FROM fluent/fluentd:v1.16-1
USER root
RUN gem install fluent-plugin-elasticsearch
USER fluent
```

---

### fluentd/conf/fluent.conf

```conf
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<match docker.**>
  @type file
  path /fluentd/log/docker.*.log
  symlink_path /fluentd/log/docker.log
  
  <buffer>
    timekey 1d
    timekey_use_utc true
    timekey_wait 10m
  </buffer>
</match>
```

---

## 6. Healthcheck Monitoring

Container sağlık kontrolü.

### Dockerfile'da

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1
```

---

### Docker Compose'da

```yaml
services:
  app:
    image: my-app
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:15
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
```

**Durumu kontrol et:**
```bash
docker ps  # Health: healthy/unhealthy/starting

docker inspect --format='{{.State.Health.Status}}' my-app
```

---

## 7. Alerting (Prometheus Alertmanager)

Otomatik uyarılar.

### alertmanager.yml

```yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'email'

receivers:
  - name: 'email'
    email_configs:
      - to: 'admin@example.com'
        from: 'alertmanager@example.com'
        smarthost: smtp.gmail.com:587
        auth_username: 'your-email@gmail.com'
        auth_password: 'your-app-password'
```

---

### prometheus.yml (alert kuralları)

```yaml
rule_files:
  - 'alerts.yml'

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']
```

---

### alerts.yml

```yaml
groups:
  - name: container_alerts
    interval: 10s
    rules:
      # Container durdu
      - alert: ContainerDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Container {{ $labels.instance }} is down"

      # Yüksek CPU
      - alert: HighCPUUsage
        expr: container_cpu_usage_seconds_total > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.container_name }}"

      # Yüksek Memory
      - alert: HighMemoryUsage
        expr: container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.9
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage on {{ $labels.container_name }}"
```

---

## 8. Portainer - GUI Monitoring

Görsel arayüz ile monitoring.

```bash
# Portainer kur
docker volume create portainer_data

docker run -d \
  -p 8000:8000 \
  -p 9443:9443 \
  --name portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest

# Aç: https://localhost:9443
```

**Özellikler:**
- Container listesi ve yönetimi
- Log görüntüleme
- Console access
- Resource kullanımı grafikleri
- Stack yönetimi (Compose)

---

## 9. Pratik Monitoring Scriptler

### CPU/Memory kullanımı alarm

```bash
#!/bin/bash
# monitor.sh

THRESHOLD=80

docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemPerc}}" | \
while read name cpu mem; do
  if [ "$name" != "NAME" ]; then
    cpu_val=${cpu%\%}
    mem_val=${mem%\%}
    
    if (( $(echo "$cpu_val > $THRESHOLD" | bc -l) )); then
      echo "ALARM: $name CPU usage is ${cpu_val}%"
      # Mail gönder veya Slack bildirimi
    fi
    
    if (( $(echo "$mem_val > $THRESHOLD" | bc -l) )); then
      echo "ALARM: $name Memory usage is ${mem_val}%"
    fi
  fi
done
```

---

### Container health check script

```bash
#!/bin/bash
# health-check.sh

for container in $(docker ps --format '{{.Names}}'); do
  health=$(docker inspect --format='{{.State.Health.Status}}' $container 2>/dev/null)
  
  if [ "$health" == "unhealthy" ]; then
    echo "UNHEALTHY: $container"
    # Container'ı restart et
    docker restart $container
  fi
done
```

---

### Log boyutu kontrol

```bash
#!/bin/bash
# check-log-size.sh

MAX_SIZE=100  # MB

docker ps -q | while read container_id; do
  log_file=$(docker inspect --format='{{.LogPath}}' $container_id)
  size=$(du -m "$log_file" | cut -f1)
  
  if [ $size -gt $MAX_SIZE ]; then
    name=$(docker inspect --format='{{.Name}}' $container_id)
    echo "Large log file: $name ($size MB)"
    # Log rotation yap
    truncate -s 0 "$log_file"
  fi
done
```

---

## 10. Best Practices

### ✅ Yapılması Gerekenler

1. **Her zaman healthcheck ekle**
   ```dockerfile
   HEALTHCHECK CMD curl -f http://localhost/ || exit 1
   ```

2. **Log rotation ayarla**
   ```json
   {
     "log-opts": {
       "max-size": "10m",
       "max-file": "3"
     }
   }
   ```

3. **Resource limit belirle**
   ```yaml
   deploy:
     resources:
       limits:
         memory: 512M
   ```

4. **Strukturlu log kullan (JSON)**
   ```javascript
   console.log(JSON.stringify({
     level: 'info',
     timestamp: new Date().toISOString(),
     message: 'User logged in',
     userId: 123
   }));
   ```

---

### ❌ Yapılmaması Gerekenler

1. ❌ Log rotation olmadan production'a çıkma
2. ❌ Sensitive data'yı loglamak
3. ❌ Container içinde log dosyası oluşturmak (stdout kullan)
4. ❌ Monitoring olmadan kritik sistemleri çalıştırmak

---

## 🎯 Özet

**Monitoring Seviyeleri:**

1. **Basit:** `docker stats` + `docker logs`
2. **Orta:** Portainer GUI
3. **İleri:** Prometheus + Grafana
4. **Enterprise:** ELK Stack + Alerting

**Her projede olması gereken:**
- ✅ Healthcheck
- ✅ Log rotation
- ✅ Resource limits
- ✅ Temel monitoring (en azından docker stats)

---

## 🎓 Alıştırma

1. Docker Compose ile Prometheus + Grafana kur
2. cAdvisor'dan container metriklerini topla
3. Grafana'da CPU/Memory dashboard'u oluştur
4. Bir container için healthcheck yaz
5. Log boyutu 10MB'ı geçince otomatik rotate et

---

**Sonraki Bölüm:** [11-Kubernetes-Giris.md](11-Kubernetes-Giris.md) → Container Orchestration
