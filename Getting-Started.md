# Getting Started

이 가이드는 Advanced Crawling System을 처음 설치하고 실행하는 방법을 안내합니다.

## 📋 시스템 요구사항

### 최소 요구사항
- **운영체제**: Windows 10+, macOS 10.15+, Ubuntu 18.04+
- **Python**: 3.8 이상
- **메모리**: 4GB RAM
- **저장공간**: 2GB 이상

### 권장 요구사항
- **Python**: 3.10+
- **메모리**: 8GB RAM
- **저장공간**: 10GB 이상
- **네트워크**: 안정적인 인터넷 연결

## 🛠️ 설치 과정

### 1단계: 저장소 클론

```bash
git clone https://github.com/EnzoMH/advanced_crawling.git
cd advanced_crawling
```

### 2단계: 가상환경 설정

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3단계: 의존성 설치

```bash
pip install -r requirements.txt
```

### 4단계: 환경 변수 설정

프로젝트 루트에 `.env` 파일을 생성하고 다음 내용을 추가:

```env
# 데이터베이스 설정
DATABASE_URL=sqlite:///database/churches_crm.db

# AI API 설정 (선택사항)
GEMINI_API_KEY=your_gemini_api_key_here

# 애플리케이션 설정
FASTAPI_ENV=development
SECRET_KEY=your_secret_key_here

# 로깅 설정
LOG_LEVEL=INFO
LOG_FILE=logs/app.log
```

### 5단계: 데이터베이스 초기화

```bash
python database/migration.py
```

## 🚀 애플리케이션 실행

### 클라우드 서비스 접속 (권장)

**프로덕션 환경**이 GCP에 배포되어 있어 바로 사용할 수 있습니다:

```
🌐 메인 서비스: http://34.47.113.22:8000
📊 대시보드: http://34.47.113.22:8000/dashboard
🏢 기관 관리: http://34.47.113.22:8000/organizations
📚 API 문서: http://34.47.113.22:8000/docs
💚 헬스체크: http://34.47.113.22:8000/health
```

### 로컬 개발 모드 실행

```bash
uvicorn crm_app:app --reload --host 0.0.0.0 --port 8000
```

웹 브라우저에서 `http://localhost:8000`으로 접속하세요.

### 프로덕션 모드 실행

```bash
uvicorn crm_app:app --host 0.0.0.0 --port 8000
```

## 📱 첫 사용법

### 1. 대시보드 접속
- 브라우저에서 `http://localhost:8000` 접속
- 메인 대시보드에서 시스템 상태 확인

### 2. 조직 관리
- **조직 메뉴** 클릭
- 기존 218,039개 기관 데이터 확인
- 새 기관 추가 또는 기존 정보 수정

### 3. 크롤링 실행
- **크롤링** 메뉴 선택
- 대상 지역 및 키워드 설정
- 크롤링 시작 및 실시간 진행률 모니터링

### 4. 데이터 분석
- **통계** 메뉴에서 데이터 분석 결과 확인
- 지역별, 카테고리별 통계 확인
- 차트 및 그래프로 시각화된 데이터 분석

## 🔧 주요 기능 살펴보기

### 🏢 조직 관리
```
조직 메뉴 → 조직 목록 → 상세 정보 확인/수정
```

### 📡 크롤링 실행
```
크롤링 메뉴 → 설정 → 실행 → 결과 확인
```

### 📊 통계 분석
```
통계 메뉴 → 대시보드 → 상세 분석 → 리포트 생성
```

### 💼 데이터 내보내기
```
조직 목록 → 내보내기 → 형식 선택 (Excel/CSV/JSON)
```

## ⚠️ 문제 해결

### 일반적인 문제들

#### 1. 포트 충돌 오류
```
Error: Port 8000 is already in use
```
**해결방법:**
```bash
# 다른 포트 사용
uvicorn crm_app:app --port 8001
```

#### 2. 데이터베이스 연결 오류
```
Error: Database connection failed
```
**해결방법:**
```bash
# 데이터베이스 재초기화
python database/migration.py --reset
```

#### 3. 의존성 설치 오류
```
Error: Failed to install requirements
```
**해결방법:**
```bash
# pip 업그레이드 후 재설치
pip install --upgrade pip
pip install -r requirements.txt --force-reinstall
```

#### 4. 메모리 부족 오류
**해결방법:**
- 크롤링 배치 크기 감소
- 시스템 메모리 확인 및 증설

### 로그 확인

시스템 로그는 다음 위치에서 확인할 수 있습니다:
```
logs/app.log        # 애플리케이션 로그
logs/crawler.log    # 크롤링 로그
logs/error.log      # 오류 로그
```

## 🔐 보안 설정

### 1. SECRET_KEY 변경
`.env` 파일의 SECRET_KEY를 강력한 값으로 변경:

```python
import secrets
print(secrets.token_hex(32))
```

### 2. 데이터베이스 보안
- 프로덕션 환경에서는 SQLite 대신 PostgreSQL 사용 권장
- 정기적인 백업 수행

### 3. API 키 보안
- Gemini API 키를 안전하게 보관
- 환경 변수로만 관리, 코드에 하드코딩 금지

## 📈 성능 최적화

### 1. 데이터베이스 최적화
```sql
-- 인덱스 생성
CREATE INDEX idx_organization_name ON organizations(name);
CREATE INDEX idx_organization_location ON organizations(location);
```

### 2. 크롤링 최적화
- 동시 요청 수 조절 (기본값: 5)
- 요청 간격 설정 (기본값: 1초)

### 3. 메모리 최적화
- 대용량 데이터 처리 시 배치 크기 조절
- 정기적인 가비지 컬렉션

## 📚 다음 단계

설치가 완료되었다면 다음 문서들을 참조하세요:

- [Architecture](Architecture): 시스템 구조 이해
- [API Documentation](API-Documentation): API 사용법
- [Frontend Guide](Frontend-Guide): UI 커스터마이징
- [Database Schema](Database-Schema): 데이터 구조

## 🆘 도움이 필요하신가요?

- [FAQ](FAQ): 자주 묻는 질문
- [Support](Support): 기술 지원
- [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues): 버그 리포트

---

설치 과정에서 문제가 발생하면 언제든지 [이슈를 등록](https://github.com/EnzoMH/advanced_crawling/issues/new)해 주세요! 