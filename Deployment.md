# Deployment Guide

Advanced Crawling System의 프로덕션 배포 가이드입니다.

## 🚀 배포 환경 준비

### 시스템 요구사항
- **OS**: Ubuntu 18.04+ / CentOS 7+ / Windows Server 2019+
- **Python**: 3.8+
- **메모리**: 최소 4GB, 권장 8GB+
- **저장공간**: 최소 10GB, 권장 50GB+
- **네트워크**: 안정적인 인터넷 연결

### 사전 설치 패키지
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3 python3-pip python3-venv nginx supervisor sqlite3

# CentOS/RHEL
sudo yum update
sudo yum install python3 python3-pip nginx supervisor sqlite
```

## 🐳 Docker 배포 (권장)

### Dockerfile 생성
```dockerfile
FROM python:3.10-slim

WORKDIR /app

# 시스템 의존성 설치
RUN apt-get update && apt-get install -y \
    gcc \
    sqlite3 \
    && rm -rf /var/lib/apt/lists/*

# Python 의존성 설치
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 애플리케이션 코드 복사
COPY . .

# 데이터베이스 초기화
RUN python database/migration.py

# 포트 노출
EXPOSE 5000

# 애플리케이션 실행
CMD ["uvicorn", "crm_app:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### Docker Compose 설정
```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./database:/app/database
      - ./logs:/app/logs
    environment:
      - FASTAPI_ENV=production
      - SECRET_KEY=${SECRET_KEY}
    restart: unless-stopped
    
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - web
    restart: unless-stopped
```

### Docker 배포 실행
```bash
# 환경 변수 설정
echo "SECRET_KEY=$(python -c 'import secrets; print(secrets.token_hex(32))')" > .env

# 컨테이너 빌드 및 실행
docker-compose up -d

# 로그 확인
docker-compose logs -f
```

## 🖥️ 직접 배포

### 1. 애플리케이션 설정
```bash
# 프로젝트 디렉토리 생성
sudo mkdir -p /opt/advanced_crawling
cd /opt/advanced_crawling

# 코드 배포
git clone https://github.com/EnzoMH/advanced_crawling.git .

# 가상환경 생성
python3 -m venv venv
source venv/bin/activate

# 의존성 설치
pip install -r requirements.txt
pip install uvicorn[standard]
```

### 2. 환경 변수 설정
```bash
# .env 파일 생성
cat > .env << EOF
FASTAPI_ENV=production
SECRET_KEY=$(python -c 'import secrets; print(secrets.token_hex(32))')
DATABASE_URL=sqlite:///database/churches_crm.db
LOG_LEVEL=INFO
LOG_FILE=logs/app.log
EOF
```

### 3. 데이터베이스 초기화
```bash
python database/migration.py
```

### 4. Uvicorn 설정
```bash
# uvicorn.conf.py
bind = "127.0.0.1:8000"
workers = 4
worker_class = "uvicorn.workers.UvicornWorker"
worker_connections = 1000
max_requests = 1000
max_requests_jitter = 100
timeout = 30
keepalive = 2
user = "www-data"
group = "www-data"
```

### 5. Systemd 서비스 설정
```bash
# /etc/systemd/system/advanced-crawling.service
[Unit]
Description=Advanced Crawling System
After=network.target

[Service]
Type=exec
User=www-data
Group=www-data
WorkingDirectory=/opt/advanced_crawling
Environment=PATH=/opt/advanced_crawling/venv/bin
ExecStart=/opt/advanced_crawling/venv/bin/uvicorn crm_app:app --host 127.0.0.1 --port 8000 --workers 4
ExecReload=/bin/kill -s HUP $MAINPID
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
# 서비스 활성화
sudo systemctl daemon-reload
sudo systemctl enable advanced-crawling
sudo systemctl start advanced-crawling
sudo systemctl status advanced-crawling
```

## 🌐 Nginx 설정

### HTTP 설정
```nginx
# /etc/nginx/sites-available/advanced-crawling
server {
    listen 80;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location /static {
        alias /opt/advanced_crawling/templates;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # 로그 설정
    access_log /var/log/nginx/advanced-crawling.access.log;
    error_log /var/log/nginx/advanced-crawling.error.log;
}
```

### HTTPS 설정 (Let's Encrypt)
```bash
# Certbot 설치
sudo apt install certbot python3-certbot-nginx

# SSL 인증서 발급
sudo certbot --nginx -d your-domain.com

# 자동 갱신 설정
sudo crontab -e
# 다음 라인 추가: 0 12 * * * /usr/bin/certbot renew --quiet
```

### HTTPS Nginx 설정
```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    
    # SSL 보안 설정
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    
    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

# HTTP to HTTPS 리다이렉트
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}
```

## 📊 모니터링 설정

### 1. 로그 로테이션
```bash
# /etc/logrotate.d/advanced-crawling
/opt/advanced_crawling/logs/*.log {
    daily
    missingok
    rotate 52
    compress
    delaycompress
    notifempty
    create 644 www-data www-data
    postrotate
        systemctl reload advanced-crawling
    endscript
}
```

### 2. 시스템 모니터링
```bash
# 시스템 리소스 모니터링 스크립트
#!/bin/bash
# /opt/advanced_crawling/scripts/monitor.sh

# CPU 사용률
CPU_USAGE=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)

# 메모리 사용률
MEM_USAGE=$(free | grep Mem | awk '{printf("%.2f", $3/$2 * 100.0)}')

# 디스크 사용률
DISK_USAGE=$(df -h /opt/advanced_crawling | awk 'NR==2 {print $5}' | cut -d'%' -f1)

# 애플리케이션 상태
APP_STATUS=$(systemctl is-active advanced-crawling)

echo "$(date): CPU: ${CPU_USAGE}%, MEM: ${MEM_USAGE}%, DISK: ${DISK_USAGE}%, APP: ${APP_STATUS}" >> /var/log/system-monitor.log

# 알림 조건
if (( $(echo "$CPU_USAGE > 80" | bc -l) )) || (( $(echo "$MEM_USAGE > 80" | bc -l) )); then
    echo "High resource usage detected!" | mail -s "Server Alert" admin@your-domain.com
fi
```

### 3. 애플리케이션 헬스체크
```python
# health_check.py
import requests
import sys
import time

def health_check():
    try:
        response = requests.get('http://localhost:5000/api/health', timeout=10)
        if response.status_code == 200:
            print("✅ Application is healthy")
            return True
        else:
            print(f"❌ Application returned status {response.status_code}")
            return False
    except Exception as e:
        print(f"❌ Health check failed: {e}")
        return False

if __name__ == "__main__":
    if not health_check():
        sys.exit(1)
```

## 🔄 CI/CD 파이프라인

### GitHub Actions 설정
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest
    
    - name: Run tests
      run: pytest tests/
    
    - name: Deploy to server
      uses: appleboy/ssh-action@v0.1.5
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd /opt/advanced_crawling
          git pull origin main
          source venv/bin/activate
          pip install -r requirements.txt
          python database/migration.py
          sudo systemctl restart advanced-crawling
          sudo systemctl reload nginx
```

## 🔐 보안 설정

### 1. 방화벽 설정
```bash
# UFW 방화벽 설정
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw status
```

### 2. 보안 헤더 설정
```nginx
# Nginx 보안 헤더
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;
```

### 3. 정기 보안 업데이트
```bash
# 자동 보안 업데이트 설정
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

## 📈 성능 최적화

### 1. 데이터베이스 최적화
```bash
# SQLite 최적화
sqlite3 database/churches_crm.db "PRAGMA optimize;"
sqlite3 database/churches_crm.db "VACUUM;"
```

### 2. 정적 파일 압축
```nginx
# Nginx gzip 압축
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;
```

### 3. 캐싱 설정
```python
# Flask 캐싱
from flask_caching import Cache

cache = Cache(app, config={'CACHE_TYPE': 'simple'})

@cache.cached(timeout=300)
def get_statistics():
    # 통계 데이터 캐싱
    pass
```

## 🔄 백업 및 복구

### 자동 백업 스크립트
```bash
#!/bin/bash
# /opt/advanced_crawling/scripts/backup.sh

BACKUP_DIR="/opt/backups/advanced_crawling"
DATE=$(date +%Y%m%d_%H%M%S)

# 백업 디렉토리 생성
mkdir -p $BACKUP_DIR

# 데이터베이스 백업
sqlite3 /opt/advanced_crawling/database/churches_crm.db ".backup $BACKUP_DIR/database_$DATE.db"

# 로그 파일 백업
tar -czf $BACKUP_DIR/logs_$DATE.tar.gz /opt/advanced_crawling/logs/

# 7일 이상 된 백업 파일 삭제
find $BACKUP_DIR -type f -mtime +7 -delete

echo "Backup completed: $DATE"
```

### 복구 절차
```bash
# 서비스 중지
sudo systemctl stop advanced-crawling

# 데이터베이스 복구
sqlite3 /opt/advanced_crawling/database/churches_crm.db ".restore /opt/backups/advanced_crawling/database_20241220_120000.db"

# 서비스 재시작
sudo systemctl start advanced-crawling
```

---

배포 관련 추가 질문이 있으시면 [Support](Support) 페이지를 참조해 주세요! 