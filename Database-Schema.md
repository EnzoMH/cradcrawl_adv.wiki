# Database Schema

Advanced Crawling System의 데이터베이스 구조와 스키마 정보입니다.

## 🗃️ 데이터베이스 개요

- **데이터베이스**: SQLite 3
- **파일 위치**: `database/churches_crm.db`
- **총 레코드 수**: 218,039개 조직
- **ORM**: SQLAlchemy

## 📊 테이블 구조

### Organizations 테이블

교회 및 종교기관의 기본 정보를 저장하는 메인 테이블입니다.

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

#### 컬럼 상세 설명

| 컬럼명 | 타입 | 설명 | 예시 |
|--------|------|------|------|
| `id` | INTEGER | 기본키 (자동증가) | 1, 2, 3... |
| `name` | VARCHAR(200) | 기관명 | "서울중앙교회" |
| `category` | VARCHAR(100) | 기관 분류 | "교회", "성당", "사찰" |
| `address` | TEXT | 주소 | "서울시 강남구 테헤란로 123" |
| `phone` | VARCHAR(50) | 전화번호 | "02-1234-5678" |
| `fax` | VARCHAR(50) | 팩스번호 | "02-1234-5679" |
| `email` | VARCHAR(100) | 이메일 | "info@church.org" |
| `website` | VARCHAR(200) | 웹사이트 | "https://church.org" |
| `description` | TEXT | 상세 설명 | "1950년 설립된 전통있는 교회" |
| `latitude` | FLOAT | 위도 | 37.5665 |
| `longitude` | FLOAT | 경도 | 126.9780 |
| `region` | VARCHAR(100) | 시도 | "서울특별시" |
| `district` | VARCHAR(100) | 시군구 | "강남구" |
| `created_at` | TIMESTAMP | 생성일시 | "2024-01-01 10:00:00" |
| `updated_at` | TIMESTAMP | 수정일시 | "2024-12-20 15:30:00" |
| `data_quality_score` | FLOAT | 데이터 품질 점수 | 85.5 (0-100) |
| `crawling_source` | VARCHAR(100) | 크롤링 소스 | "naver_map", "google" |
| `verification_status` | VARCHAR(50) | 검증 상태 | "verified", "unverified" |

## 🔍 인덱스 구조

성능 최적화를 위한 인덱스 설정:

```sql
-- 기관명 검색용 인덱스
CREATE INDEX idx_organizations_name ON organizations(name);

-- 지역별 조회용 인덱스
CREATE INDEX idx_organizations_region ON organizations(region);

-- 카테고리별 조회용 인덱스
CREATE INDEX idx_organizations_category ON organizations(category);

-- 품질 점수 정렬용 인덱스
CREATE INDEX idx_organizations_quality ON organizations(data_quality_score);

-- 지역+카테고리 복합 인덱스
CREATE INDEX idx_organizations_region_category ON organizations(region, category);

-- 좌표 검색용 인덱스
CREATE INDEX idx_organizations_coordinates ON organizations(latitude, longitude);
```

## 📈 데이터 분포 통계

### 지역별 분포
```sql
SELECT region, COUNT(*) as count 
FROM organizations 
GROUP BY region 
ORDER BY count DESC;
```

| 지역 | 기관 수 | 비율 |
|------|---------|------|
| 경기도 | 45,234 | 20.7% |
| 서울특별시 | 38,567 | 17.7% |
| 부산광역시 | 18,923 | 8.7% |
| 경상남도 | 15,678 | 7.2% |
| ... | ... | ... |

### 카테고리별 분포
```sql
SELECT category, COUNT(*) as count 
FROM organizations 
GROUP BY category 
ORDER BY count DESC;
```

| 카테고리 | 기관 수 | 비율 |
|----------|---------|------|
| 교회 | 156,789 | 71.9% |
| 성당 | 32,456 | 14.9% |
| 사찰 | 18,234 | 8.4% |
| 기타 | 10,560 | 4.8% |

## 🎯 데이터 품질 관리

### 품질 점수 계산 로직
```python
def calculate_quality_score(org_data):
    score = 0
    max_score = 100
    
    # 필수 필드 점수 (60점)
    if org_data.name: score += 20
    if org_data.address: score += 20
    if org_data.phone: score += 20
    
    # 선택 필드 점수 (40점)
    if org_data.email: score += 10
    if org_data.website: score += 10
    if org_data.latitude and org_data.longitude: score += 10
    if org_data.description: score += 10
    
    return score
```

### 품질 점수 분포
```sql
SELECT 
    CASE 
        WHEN data_quality_score >= 90 THEN 'Excellent'
        WHEN data_quality_score >= 70 THEN 'Good'
        WHEN data_quality_score >= 50 THEN 'Fair'
        ELSE 'Poor'
    END as quality_level,
    COUNT(*) as count
FROM organizations 
GROUP BY quality_level;
```

## 🔄 마이그레이션 스크립트

### 초기 테이블 생성
```python
# database/migration.py
from sqlalchemy import create_engine, text

def create_tables():
    engine = create_engine('sqlite:///database/churches_crm.db')
    
    with engine.connect() as conn:
        conn.execute(text("""
            CREATE TABLE IF NOT EXISTS organizations (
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
        """))
```

### 인덱스 생성
```python
def create_indexes():
    engine = create_engine('sqlite:///database/churches_crm.db')
    
    indexes = [
        "CREATE INDEX IF NOT EXISTS idx_organizations_name ON organizations(name);",
        "CREATE INDEX IF NOT EXISTS idx_organizations_region ON organizations(region);",
        "CREATE INDEX IF NOT EXISTS idx_organizations_category ON organizations(category);",
        "CREATE INDEX IF NOT EXISTS idx_organizations_quality ON organizations(data_quality_score);"
    ]
    
    with engine.connect() as conn:
        for index_sql in indexes:
            conn.execute(text(index_sql))
```

## 🔧 SQLAlchemy 모델

```python
# database/models.py
from sqlalchemy import Column, Integer, String, Text, Float, DateTime
from sqlalchemy.ext.declarative import declarative_base
from datetime import datetime

Base = declarative_base()

class Organization(Base):
    __tablename__ = 'organizations'
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(200), nullable=False)
    category = Column(String(100))
    address = Column(Text)
    phone = Column(String(50))
    fax = Column(String(50))
    email = Column(String(100))
    website = Column(String(200))
    description = Column(Text)
    latitude = Column(Float)
    longitude = Column(Float)
    region = Column(String(100))
    district = Column(String(100))
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    data_quality_score = Column(Float, default=0.0)
    crawling_source = Column(String(100))
    verification_status = Column(String(50), default='unverified')
    
    def to_dict(self):
        return {
            'id': self.id,
            'name': self.name,
            'category': self.category,
            'address': self.address,
            'phone': self.phone,
            'email': self.email,
            'website': self.website,
            'region': self.region,
            'district': self.district,
            'data_quality_score': self.data_quality_score
        }
```

## 🚀 성능 최적화

### 쿼리 최적화 팁

1. **인덱스 활용**
```sql
-- 좋은 예: 인덱스 사용
SELECT * FROM organizations WHERE region = '서울특별시';

-- 나쁜 예: 함수 사용으로 인덱스 무효화
SELECT * FROM organizations WHERE LOWER(region) = 'seoul';
```

2. **LIMIT 사용**
```sql
-- 대용량 데이터 조회 시 LIMIT 사용
SELECT * FROM organizations ORDER BY created_at DESC LIMIT 20;
```

3. **복합 인덱스 활용**
```sql
-- region + category 복합 인덱스 활용
SELECT * FROM organizations 
WHERE region = '서울특별시' AND category = '교회';
```

## 📊 백업 및 복원

### 백업 스크립트
```bash
# SQLite 백업
sqlite3 database/churches_crm.db ".backup backup/churches_$(date +%Y%m%d).db"
```

### 복원 스크립트
```bash
# SQLite 복원
sqlite3 database/churches_crm.db ".restore backup/churches_20241220.db"
```

---

데이터베이스 관련 문의사항은 [Support](Support) 페이지를 참조해 주세요. 