# API Documentation

Advanced Crawling System의 모든 API 엔드포인트에 대한 상세 문서입니다.

## 🔗 Base URL
```
http://localhost:8000/api
```

## 🔐 인증
현재 버전에서는 별도의 인증이 필요하지 않습니다. 향후 JWT 토큰 기반 인증이 추가될 예정입니다.

## 📖 자동 API 문서
FastAPI는 자동으로 API 문서를 생성합니다:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## 📊 응답 형식
모든 API는 JSON 형식으로 응답합니다.

### 성공 응답
```json
{
    "success": true,
    "data": {...},
    "message": "Success message"
}
```

### 오류 응답
```json
{
    "success": false,
    "error": "Error message",
    "code": 400
}
```

## 🏢 Organization API

### 1. 조직 목록 조회
```http
GET /api/organizations
```

**쿼리 파라미터:**
- `page` (int): 페이지 번호 (기본값: 1)
- `limit` (int): 페이지당 항목 수 (기본값: 20)
- `search` (string): 검색어
- `region` (string): 지역 필터
- `category` (string): 카테고리 필터

**응답 예시:**
```json
{
    "success": true,
    "data": {
        "organizations": [...],
        "total": 218039,
        "page": 1,
        "pages": 10902
    }
}
```

### 2. 특정 조직 조회
```http
GET /api/organizations/{id}
```

### 3. 새 조직 생성
```http
POST /api/organizations
```

**요청 본문:**
```json
{
    "name": "조직명",
    "category": "교회",
    "address": "주소",
    "phone": "전화번호",
    "email": "이메일"
}
```

### 4. 조직 정보 수정
```http
PUT /api/organizations/{id}
```

### 5. 조직 삭제
```http
DELETE /api/organizations/{id}
```

### 6. 조직 검색
```http
GET /api/organizations/search?q={query}
```

### 7. 데이터 내보내기
```http
GET /api/organizations/export?format={excel|csv|json}
```

### 8. 통계 정보
```http
GET /api/organizations/stats
```

## 📡 Enrichment API

### 1. 데이터 강화 시작
```http
POST /api/enrichment/start
```

**요청 본문:**
```json
{
    "target_ids": [1, 2, 3],
    "sources": ["naver_map", "website"],
    "options": {
        "batch_size": 10,
        "delay": 1
    }
}
```

### 2. 진행 상태 조회
```http
GET /api/enrichment/status
```

**응답 예시:**
```json
{
    "success": true,
    "data": {
        "status": "running",
        "progress": 45.2,
        "processed": 452,
        "total": 1000,
        "current_item": "교회명"
    }
}
```

### 3. 크롤링 실행
```http
POST /api/enrichment/crawl
```

### 4. 크롤링 결과
```http
GET /api/enrichment/results?job_id={id}
```

### 5. 작업 중지
```http
POST /api/enrichment/stop
```

## 📈 Statistics API

### 1. 전체 통계 개요
```http
GET /api/statistics/overview
```

**응답 예시:**
```json
{
    "success": true,
    "data": {
        "total_organizations": 218039,
        "regions": 17,
        "categories": 12,
        "quality_score": 95.2,
        "last_updated": "2024-12-20T10:30:00Z"
    }
}
```

### 2. 지역별 통계
```http
GET /api/statistics/regions
```

### 3. 카테고리별 통계
```http
GET /api/statistics/categories
```

### 4. 데이터 품질 통계
```http
GET /api/statistics/quality
```

### 5. 트렌드 분석
```http
GET /api/statistics/trends?period=30d
```

## 🔧 에러 코드

| 코드 | 설명 |
|------|------|
| 200 | 성공 |
| 400 | 잘못된 요청 |
| 404 | 리소스를 찾을 수 없음 |
| 500 | 서버 내부 오류 |

## 📝 사용 예시

### Python 예시
```python
import httpx

# 비동기 클라이언트 사용
async with httpx.AsyncClient() as client:
    # 조직 목록 조회
    response = await client.get('http://localhost:8000/api/organizations')
    data = response.json()

    # 새 조직 생성
    new_org = {
        "name": "새로운 교회",
        "category": "교회",
        "address": "서울시 강남구"
    }
    response = await client.post('http://localhost:8000/api/organizations', json=new_org)
```

### JavaScript 예시
```javascript
// 조직 목록 조회
fetch('/api/organizations')
    .then(response => response.json())
    .then(data => console.log(data));

// 크롤링 시작
fetch('/api/enrichment/start', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({
        target_ids: [1, 2, 3],
        sources: ['naver_map']
    })
})
.then(response => response.json())
.then(data => console.log(data));
```

## 🚀 고급 기능

### 배치 처리
대량의 데이터를 처리할 때는 배치 API를 사용하세요:

```http
POST /api/organizations/bulk-update
```

### 실시간 업데이트
WebSocket을 통한 실시간 진행률 업데이트:

```javascript
const socket = new WebSocket('ws://localhost:8000/ws/enrichment');
socket.onmessage = function(event) {
    const data = JSON.parse(event.data);
    updateProgress(data.progress);
};
```

---

더 자세한 정보는 [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues)에서 문의해 주세요. 