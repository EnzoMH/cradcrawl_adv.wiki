# 자주 묻는 질문 (FAQ)

Advanced Crawling System 사용 중 자주 발생하는 질문과 답변입니다.

## 🚀 설치 및 시작

### Q1. Python 버전 호환성은 어떻게 되나요?
**A:** Python 3.8 이상이 필요합니다. 권장 버전은 Python 3.10+입니다.

```bash
python --version  # 버전 확인
```

### Q2. 설치 중 의존성 오류가 발생합니다.
**A:** 다음 단계를 순서대로 시도해보세요:

```bash
# pip 업그레이드
pip install --upgrade pip

# 캐시 정리 후 재설치
pip cache purge
pip install -r requirements.txt --force-reinstall

# 가상환경 재생성
deactivate
rm -rf venv
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Q3. 포트 8000이 이미 사용 중이라는 오류가 나옵니다.
**A:** 다른 포트를 사용하거나 기존 프로세스를 종료하세요:

```bash
# 다른 포트 사용
uvicorn crm_app:app --port 8001

# Windows에서 포트 사용 프로세스 확인
netstat -ano | findstr :8000

# macOS/Linux에서 포트 사용 프로세스 확인
lsof -i :8000
```

## 📡 크롤링 관련

### Q4. 크롤링이 너무 느린데 어떻게 개선할 수 있나요?
**A:** 다음 설정을 조정해보세요:

```python
# services/crawling_service.py에서 설정 변경
CRAWLING_CONFIG = {
    'concurrent_requests': 10,  # 동시 요청 수 (기본값: 5)
    'delay_between_requests': 0.5,  # 요청 간격 (기본값: 1초)
    'batch_size': 50  # 배치 크기 (기본값: 20)
}
```

⚠️ **주의**: 너무 높은 값은 서버에 부하를 줄 수 있습니다.

### Q5. 크롤링 중 "Rate Limit" 오류가 발생합니다.
**A:** 요청 간격을 늘리고 동시 요청 수를 줄이세요:

```python
CRAWLING_CONFIG = {
    'concurrent_requests': 3,  # 동시 요청 수 감소
    'delay_between_requests': 2,  # 요청 간격 증가
}
```

### Q6. 특정 지역만 크롤링하고 싶습니다.
**A:** 크롤링 시 지역 필터를 사용하세요:

```javascript
// enrichment.js에서
const crawlingOptions = {
    regions: ['서울특별시', '경기도'],
    categories: ['교회', '성당']
};
```

## 🗃️ 데이터베이스 관련

### Q7. 데이터베이스 파일이 너무 큽니다. 어떻게 관리하나요?
**A:** 다음 방법들을 시도해보세요:

```sql
-- 불필요한 데이터 정리
DELETE FROM organizations WHERE data_quality_score < 30;

-- 데이터베이스 최적화
VACUUM;

-- 인덱스 재구성
REINDEX;
```

### Q8. 데이터를 다른 형식으로 내보내고 싶습니다.
**A:** API를 통해 다양한 형식으로 내보낼 수 있습니다:

```bash
# Excel 형식
curl "http://localhost:8000/api/organizations/export?format=excel"

# CSV 형식
curl "http://localhost:8000/api/organizations/export?format=csv"

# JSON 형식
curl "http://localhost:8000/api/organizations/export?format=json"
```

### Q9. 중복 데이터를 어떻게 제거하나요?
**A:** 내장된 중복 검사 기능을 사용하세요:

```http
GET /api/organizations/duplicates
POST /api/organizations/merge
```

## 🎯 성능 관련

### Q10. 시스템이 느려지는 이유는 무엇인가요?
**A:** 다음 사항들을 확인해보세요:

1. **메모리 사용량 확인**
```bash
# Windows
tasklist | findstr python

# macOS/Linux
ps aux | grep python
```

2. **데이터베이스 최적화**
```sql
ANALYZE;
VACUUM;
```

3. **로그 파일 크기 확인**
```bash
# 로그 파일 크기 확인
ls -lh logs/

# 로그 파일 정리
> logs/app.log
```

### Q11. 대용량 데이터 처리 시 메모리 부족 오류가 발생합니다.
**A:** 배치 처리 크기를 줄이세요:

```python
# 배치 크기 조정
BATCH_SIZE = 100  # 기본값: 1000에서 감소
```

## 🔧 API 관련

### Q12. API 응답이 느립니다.
**A:** 페이지네이션을 사용하세요:

```http
GET /api/organizations?page=1&limit=20
```

### Q13. API에서 특정 필드만 가져오고 싶습니다.
**A:** 현재 버전에서는 지원하지 않지만, 향후 업데이트에 추가될 예정입니다.

### Q14. CORS 오류가 발생합니다.
**A:** 다음 설정을 확인하세요:

```python
# crm_app.py에서 CORS 설정
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 🎨 UI/UX 관련

### Q15. 통계 차트가 표시되지 않습니다.
**A:** 브라우저 콘솔에서 JavaScript 오류를 확인하세요:

```javascript
// F12 키를 눌러 개발자 도구 열기
// Console 탭에서 오류 메시지 확인
```

### Q16. 모바일에서 레이아웃이 깨집니다.
**A:** 브라우저 캐시를 정리하고 페이지를 새로고침하세요:

```
Ctrl + F5 (Windows)
Cmd + Shift + R (macOS)
```

## 🔐 보안 관련

### Q17. 프로덕션 환경에서 주의할 점은 무엇인가요?
**A:** 다음 보안 설정을 확인하세요:

```env
# .env 파일 설정
SECRET_KEY=your_strong_secret_key_here
FASTAPI_ENV=production
DEBUG=False
```

### Q18. API 키는 어떻게 보호하나요?
**A:** 환경 변수를 사용하세요:

```env
# .env 파일에 저장
GEMINI_API_KEY=your_api_key_here

# 코드에서 사용
import os
api_key = os.getenv('GEMINI_API_KEY')
```

## 🚨 오류 해결

### Q19. "Database locked" 오류가 발생합니다.
**A:** 다음 방법을 시도해보세요:

```bash
# 1. 모든 애플리케이션 프로세스 종료
pkill -f python

# 2. 데이터베이스 파일 권한 확인
ls -la database/churches_crm.db

# 3. SQLite 연결 풀 설정 확인
```

### Q20. 크롤링 중 프로그램이 멈춥니다.
**A:** 로그를 확인하고 메모리 사용량을 점검하세요:

```bash
# 로그 확인
tail -f logs/crawler.log

# 메모리 사용량 확인
free -h  # Linux
```

## 📚 추가 도움말

### Q21. 더 자세한 문서는 어디서 볼 수 있나요?
**A:** 다음 문서들을 참조하세요:

- [Getting Started](Getting-Started): 설치 및 시작 가이드
- [Architecture](Architecture): 시스템 구조
- [API Documentation](API-Documentation): API 상세 문서
- [Database Schema](Database-Schema): 데이터베이스 구조

### Q22. 버그를 발견했습니다. 어떻게 신고하나요?
**A:** GitHub Issues에 신고해 주세요:

1. [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues) 방문
2. "New Issue" 클릭
3. 버그 템플릿 선택
4. 상세한 설명과 재현 단계 작성

### Q23. 새로운 기능을 제안하고 싶습니다.
**A:** Feature Request를 등록해 주세요:

1. [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues/new) 방문
2. "Feature Request" 템플릿 선택
3. 제안하는 기능의 상세 설명 작성

## 🆘 추가 지원

위의 FAQ로 해결되지 않는 문제가 있다면:

- [Support](Support) 페이지 방문
- [GitHub Discussions](https://github.com/EnzoMH/advanced_crawling/discussions) 참여
- [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues) 등록

---

*이 FAQ는 사용자 피드백을 바탕으로 지속적으로 업데이트됩니다.* 