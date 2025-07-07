# System Architecture

Advanced Crawling System은 현대적인 4-Layer 아키텍처를 기반으로 설계된 확장 가능하고 유지보수가 용이한 시스템입니다.

## 🏗️ 전체 아키텍처 개요

### 로컬 개발 환경
```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend Layer                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   HTML/CSS  │ │ JavaScript  │ │    Templates (Jinja2)  │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Layer                               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │Organization │ │ Enrichment  │ │      Statistics         │ │
│  │     API     │ │     API     │ │         API             │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Service Layer                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │Organization │ │   Crawling  │ │Contact Enrichment       │ │
│  │   Service   │ │   Service   │ │      Service            │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Database Layer                            │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   SQLite    │ │   Models    │ │       Migration         │ │
│  │  Database   │ │  (ORM)      │ │       Scripts           │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 🌐 GCP 프로덕션 배포 아키텍처 (2025.07.07)

```
┌─────────────────────────────────────────────────────────────┐
│                   Client Layer                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   Web App   │ │    API      │ │      Dashboard          │ │
│  │    Users    │ │   Clients   │ │       Users             │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (Internet)
┌─────────────────────────────────────────────────────────────┐
│                 GCP Network Layer                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   Firewall  │ │ External IP │ │      Load Balancer      │ │
│  │   Rules     │ │34.47.113.22 │ │      (Future)           │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              GCP Compute Engine (e2-medium)                 │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   FastAPI   │ │   Uvicorn   │ │      System             │ │
│  │     App     │ │   Server    │ │     Services            │ │
│  │  (Port 8000)│ │  (ASGI)     │ │   (SSH, UFW)            │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                PostgreSQL Database                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   crad_db   │ │   User:     │ │      11,000개           │ │
│  │ Database    │ │  isgs003    │ │     기관 데이터         │ │
│  │(PostgreSQL) │ │  (Auth)     │ │     (Migrated)          │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Monitoring & Backup                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   System    │ │   App Logs  │ │      Auto Backup        │ │
│  │   Logs      │ │  (Real-time)│ │     (Daily)             │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 🔗 개발자 원격 관리 구조

```
┌─────────────────────────────────────────────────────────────┐
│                 Developer PC (Local)                        │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   VS Code   │ │   SSH Key   │ │      Git Client         │ │
│  │   Remote    │ │  (gcp_vm)   │ │     (GitHub)            │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (SSH Connection)
┌─────────────────────────────────────────────────────────────┐
│                    GCP VM Instance                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │   SSH       │ │   Python    │ │      Project            │ │
│  │  Daemon     │ │   Virtual   │ │     Directory           │ │
│  │  (Port 22)  │ │    Env      │ │   (cradcrawl_adv)       │ │
│  └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### 🔧 배포 환경 세부사항

**인프라 구성**
- **클라우드 제공자**: Google Cloud Platform
- **VM 인스턴스**: e2-medium (2 vCPU, 4GB RAM)
- **운영체제**: Debian GNU/Linux 6.1.0-37-cloud-amd64
- **스토리지**: 30GB SSD Persistent Disk
- **네트워크**: 고정 외부 IP (34.47.113.22)

**보안 구성**
- **방화벽**: UFW (로컬) + GCP 클라우드 방화벽
- **SSH 인증**: RSA 4096bit 키 기반 인증
- **포트 제한**: 22(SSH), 80(HTTP), 443(HTTPS), 8000(FastAPI)
- **사용자 권한**: 최소 권한 원칙 적용

**데이터베이스 구성**
- **DBMS**: PostgreSQL 15
- **데이터베이스명**: crad_db
- **사용자**: isgs003
- **데이터 규모**: 11,000개 기관 정보
- **백업**: 일일 자동 백업 (pg_dump)

## 🎯 Layer별 상세 구조

### 1. Frontend Layer
사용자 인터페이스와 클라이언트 사이드 로직을 담당합니다.

#### 📁 디렉토리 구조
```
templates/
├── html/                    # HTML 템플릿
│   ├── index.html          # 메인 대시보드
│   ├── organizations.html   # 조직 관리
│   ├── enrichment.html     # 데이터 강화
│   ├── statistics.html     # 통계 분석
│   └── dashboard.html      # 종합 대시보드
├── css/
│   └── style.css           # 통합 스타일시트
└── js/                     # JavaScript 모듈
    ├── api.js              # API 통신
    ├── dashboard.js        # 대시보드 로직
    ├── organizations.js    # 조직 관리 로직
    ├── enrichment.js       # 데이터 강화 로직
    ├── statistics.js       # 통계 분석 로직
    └── utils.js            # 공통 유틸리티
```

#### 🔧 주요 기술
- **Jinja2 Templates**: 서버사이드 렌더링
- **Bootstrap 5**: 반응형 UI 프레임워크
- **Chart.js**: 데이터 시각화
- **JavaScript ES6+**: 모던 클라이언트 로직
- **FastAPI**: ASGI 기반 API 서버

### 2. API Layer
RESTful API 엔드포인트를 제공하는 계층입니다.

#### 📁 API 모듈 구조
```
api/
├── organization_api.py      # 조직 관련 API (15개 엔드포인트)
├── enrichment_api.py        # 데이터 강화 API (14개 엔드포인트)
├── statistics_api.py        # 통계 분석 API (11개 엔드포인트)
└── __init__.py
```

#### 🔗 API 엔드포인트 분류

**Organization API (15개)**
```
GET    /api/organizations              # 조직 목록 조회
GET    /api/organizations/<id>         # 특정 조직 조회
POST   /api/organizations              # 새 조직 생성
PUT    /api/organizations/<id>         # 조직 정보 수정
DELETE /api/organizations/<id>         # 조직 삭제
GET    /api/organizations/search       # 조직 검색
GET    /api/organizations/export       # 데이터 내보내기
POST   /api/organizations/import       # 데이터 가져오기
GET    /api/organizations/stats        # 조직 통계
GET    /api/organizations/locations    # 지역별 조직
GET    /api/organizations/categories   # 카테고리별 조직
POST   /api/organizations/bulk-update  # 대량 업데이트
GET    /api/organizations/duplicates   # 중복 검사
POST   /api/organizations/merge        # 조직 병합
GET    /api/organizations/validate     # 데이터 검증
```

**Enrichment API (14개)**
```
POST   /api/enrichment/start           # 데이터 강화 시작
GET    /api/enrichment/status          # 진행 상태 조회
POST   /api/enrichment/stop            # 강화 작업 중지
GET    /api/enrichment/progress        # 실시간 진행률
POST   /api/enrichment/crawl           # 크롤링 실행
GET    /api/enrichment/results         # 크롤링 결과
POST   /api/enrichment/validate        # 결과 검증
GET    /api/enrichment/history         # 작업 이력
POST   /api/enrichment/schedule        # 스케줄 설정
GET    /api/enrichment/config          # 설정 조회
POST   /api/enrichment/config          # 설정 업데이트
GET    /api/enrichment/sources         # 데이터 소스 목록
POST   /api/enrichment/test            # 테스트 실행
GET    /api/enrichment/quality         # 품질 지표
```

**Statistics API (11개)**
```
GET    /api/statistics/overview        # 전체 통계 개요
GET    /api/statistics/regions         # 지역별 통계
GET    /api/statistics/categories      # 카테고리별 통계
GET    /api/statistics/quality         # 데이터 품질 통계
GET    /api/statistics/trends          # 트렌드 분석
GET    /api/statistics/growth          # 성장률 분석
GET    /api/statistics/completion      # 완성도 분석
GET    /api/statistics/sources         # 소스별 통계
GET    /api/statistics/timeline        # 시계열 데이터
POST   /api/statistics/report          # 커스텀 리포트
GET    /api/statistics/export          # 통계 내보내기
```

### 3. Service Layer
비즈니스 로직과 데이터 처리를 담당하는 핵심 계층입니다.

#### 📁 서비스 모듈 구조
```
services/
├── organization_service.py      # 조직 관리 서비스
├── crawling_service.py         # 크롤링 서비스 (싱글톤)
├── contact_enrichment_service.py # 연락처 강화 서비스
└── __init__.py
```

#### 🔄 서비스 클래스 다이어그램

```
┌─────────────────────────┐
│   OrganizationService   │
├─────────────────────────┤
│ + get_all_organizations │
│ + get_organization_by_id│
│ + create_organization   │
│ + update_organization   │
│ + delete_organization   │
│ + search_organizations  │
│ + get_statistics        │
│ + export_data          │
│ + import_data          │
└─────────────────────────┘
              │
              ▼
┌─────────────────────────┐
│    CrawlingService      │
│     (Singleton)         │
├─────────────────────────┤
│ + start_crawling        │
│ + stop_crawling         │
│ + get_progress          │
│ + get_results           │
│ + validate_data         │
│ + schedule_crawling     │
│ + get_crawling_history  │
└─────────────────────────┘
              │
              ▼
┌─────────────────────────┐
│ContactEnrichmentService │
├─────────────────────────┤
│ + enrich_contact_info   │
│ + validate_phone_number │
│ + extract_email         │
│ + get_social_media      │
│ + update_address        │
│ + calculate_quality     │
└─────────────────────────┘
```

#### 🎯 서비스별 주요 기능

**OrganizationService**
- CRUD 연산 처리
- 데이터 검증 및 정제
- 검색 및 필터링
- 통계 계산
- 데이터 내보내기/가져오기

**CrawlingService (싱글톤)**
- 멀티스레드 크롤링 관리
- 실시간 진행률 추적
- 데이터 품질 검증
- 오류 처리 및 재시도
- 스케줄링 관리

**ContactEnrichmentService**
- AI 기반 정보 보완
- 연락처 정보 검증
- 소셜미디어 정보 수집
- 주소 정규화
- 품질 점수 계산

### 4. Database Layer
데이터 저장 및 관리를 담당하는 계층입니다.

#### 📁 데이터베이스 구조
```
database/
├── churches_crm.db         # SQLite 데이터베이스 파일
├── models.py              # SQLAlchemy 모델 정의
├── database.py            # 데이터베이스 연결 관리
├── migration.py           # 마이그레이션 스크립트
└── __init__.py
```

#### 🗃️ 데이터 모델

**Organizations 테이블**
```sql
CREATE TABLE organizations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(200) NOT NULL,
    category VARCHAR(100),
    address TEXT,
    phone VARCHAR(50),
    fax VARCHAR(50),
    email VARCHAR(100),
    website VARCHAR(200),
    description TEXT,
    latitude FLOAT,
    longitude FLOAT,
    region VARCHAR(100),
    district VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    data_quality_score FLOAT DEFAULT 0.0,
    crawling_source VARCHAR(100),
    verification_status VARCHAR(50) DEFAULT 'unverified'
);
```

**인덱스 구조**
```sql
CREATE INDEX idx_organizations_name ON organizations(name);
CREATE INDEX idx_organizations_region ON organizations(region);
CREATE INDEX idx_organizations_category ON organizations(category);
CREATE INDEX idx_organizations_quality ON organizations(data_quality_score);
```

## 🔄 데이터 플로우

### 1. 조직 정보 조회 플로우
```
User Request → Frontend → API Layer → Service Layer → Database → Response
     ↓             ↓           ↓            ↓            ↓         ↑
  Click List → organizations.js → /api/organizations → OrganizationService → SQLite
```

### 2. 크롤링 실행 플로우
```
User Input → Frontend → API Layer → Service Layer → External APIs → Database
     ↓          ↓           ↓            ↓              ↓             ↓
  Start Crawl → enrichment.js → /api/enrichment/start → CrawlingService → Naver Maps API → SQLite
```

### 3. 통계 분석 플로우
```
Dashboard Load → Frontend → API Layer → Service Layer → Database → Chart Rendering
       ↓            ↓           ↓            ↓            ↓            ↓
  Page Access → statistics.js → /api/statistics → OrganizationService → SQLite → Chart.js
```

## 🚀 성능 최적화

### 1. 데이터베이스 최적화
- **인덱싱**: 자주 사용되는 컬럼에 인덱스 적용
- **쿼리 최적화**: N+1 문제 해결, 배치 처리
- **연결 풀링**: 데이터베이스 연결 재사용

### 2. 서비스 레이어 최적화
- **싱글톤 패턴**: CrawlingService 메모리 효율성
- **캐싱**: 자주 조회되는 데이터 캐시
- **비동기 처리**: 백그라운드 작업 처리

### 3. API 최적화
- **페이지네이션**: 대용량 데이터 처리
- **압축**: gzip 압축 적용
- **캐시 헤더**: 정적 리소스 캐싱

## 🔐 보안 아키텍처

### 1. 입력 검증
- **SQL Injection 방지**: SQLAlchemy ORM 사용
- **XSS 방지**: 입력 데이터 이스케이프
- **CSRF 방지**: 토큰 기반 검증

### 2. 데이터 보호
- **암호화**: 민감 정보 암호화 저장
- **접근 제어**: 역할 기반 권한 관리
- **감사 로그**: 모든 작업 로깅

### 3. API 보안
- **Rate Limiting**: API 호출 제한
- **CORS 설정**: 도메인 기반 접근 제어
- **HTTPS**: 전송 계층 암호화

## 📈 확장성 고려사항

### 1. 수평 확장
- **마이크로서비스**: 서비스별 독립 배포
- **로드 밸런싱**: 트래픽 분산
- **데이터베이스 샤딩**: 데이터 분산

### 2. 수직 확장
- **캐싱 계층**: Redis/Memcached 도입
- **CDN**: 정적 리소스 배포
- **데이터베이스 업그레이드**: PostgreSQL 마이그레이션

## 🛠️ 개발 도구 및 환경

### 개발 환경
- **Python 3.8+**: 메인 개발 언어
- **FastAPI**: 웹 프레임워크
- **SQLAlchemy**: ORM
- **Git**: 버전 관리

### 배포 환경
- **Docker**: 컨테이너화
- **Nginx**: 리버스 프록시
- **Uvicorn**: ASGI 서버
- **Supervisor**: 프로세스 관리

---

이 아키텍처는 확장 가능하고 유지보수가 용이하도록 설계되었으며, 현대적인 웹 개발 모범 사례를 따릅니다. 