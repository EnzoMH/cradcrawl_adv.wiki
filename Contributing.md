# Contributing Guide

Advanced Crawling System 프로젝트에 기여해 주셔서 감사합니다! 이 가이드는 효과적인 기여 방법을 안내합니다.

## 🤝 기여 방법

### 1. 🐛 버그 리포트
- [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues)에서 버그 신고
- 상세한 재현 단계와 환경 정보 포함

### 2. 💡 기능 제안
- Feature Request 이슈 생성
- 구체적인 사용 사례와 구현 아이디어 제공

### 3. 📝 문서 개선
- Wiki 페이지 수정 제안
- README, 코드 주석 개선

### 4. 💻 코드 기여
- 버그 수정
- 새로운 기능 구현
- 성능 개선

## 🚀 시작하기

### 1. 저장소 포크
```bash
# GitHub에서 Fork 버튼 클릭
# 자신의 계정으로 저장소 복사
```

### 2. 로컬 클론
```bash
git clone https://github.com/YOUR_USERNAME/advanced_crawling.git
cd advanced_crawling
```

### 3. 개발 환경 설정
```bash
# 가상환경 생성
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 의존성 설치
pip install -r requirements.txt

# 개발 의존성 설치 (선택사항)
pip install -r requirements-dev.txt
```

### 4. 브랜치 생성
```bash
git checkout -b feature/your-feature-name
# 또는
git checkout -b bugfix/issue-number
```

## 📋 개발 가이드라인

### 코드 스타일
- **PEP 8** 준수
- 함수와 클래스에 docstring 작성
- 의미있는 변수명 사용

### 예시:
```python
def calculate_data_quality_score(organization_data):
    """
    조직 데이터의 품질 점수를 계산합니다.
    
    Args:
        organization_data (dict): 조직 정보 딕셔너리
        
    Returns:
        float: 0-100 사이의 품질 점수
    """
    score = 0
    if organization_data.get('name'):
        score += 20
    if organization_data.get('address'):
        score += 20
    return score
```

### 커밋 메시지
```
타입: 간단한 설명 (50자 이내)

상세한 설명 (선택사항)
- 변경 이유
- 해결된 문제
- 영향 범위

Closes #issue_number
```

**커밋 타입:**
- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 변경
- `style`: 코드 스타일 변경
- `refactor`: 코드 리팩토링
- `test`: 테스트 추가/수정
- `chore`: 빌드 설정 등

### 테스트
```bash
# 테스트 실행
python -m pytest tests/

# 특정 테스트 실행
python -m pytest tests/test_crawling_service.py

# 커버리지 확인
python -m pytest --cov=services tests/
```

## 🔄 Pull Request 프로세스

### 1. 변경사항 커밋
```bash
git add .
git commit -m "feat: 새로운 크롤링 기능 추가"
```

### 2. 원격 저장소에 푸시
```bash
git push origin feature/your-feature-name
```

### 3. Pull Request 생성
1. GitHub에서 "New Pull Request" 클릭
2. 제목과 설명 작성
3. 관련 이슈 번호 포함 (`Closes #123`)

### 4. PR 템플릿
```markdown
## 변경사항 설명
- 구현한 기능이나 수정한 버그에 대한 설명

## 테스트
- [ ] 기존 테스트 통과
- [ ] 새로운 테스트 추가
- [ ] 수동 테스트 완료

## 체크리스트
- [ ] 코드 스타일 가이드 준수
- [ ] 문서 업데이트 (필요시)
- [ ] 브레이킹 체인지 없음

## 스크린샷 (UI 변경시)
![변경 전후 스크린샷]

## 관련 이슈
Closes #123
```

## 🧪 테스트 가이드

### 테스트 작성
```python
# tests/test_organization_service.py
import pytest
from services.organization_service import OrganizationService

class TestOrganizationService:
    def test_get_all_organizations(self):
        service = OrganizationService()
        organizations = service.get_all_organizations()
        assert isinstance(organizations, list)
        
    def test_create_organization(self):
        service = OrganizationService()
        org_data = {
            'name': '테스트 교회',
            'address': '서울시 강남구'
        }
        result = service.create_organization(org_data)
        assert result['success'] is True
```

### 모킹 사용
```python
from unittest.mock import patch, MagicMock

@patch('services.crawling_service.requests.get')
def test_crawling_with_mock(mock_get):
    mock_response = MagicMock()
    mock_response.json.return_value = {'data': 'test'}
    mock_get.return_value = mock_response
    
    # 테스트 코드
```

## 📚 문서 기여

### Wiki 페이지 수정
1. Wiki 저장소 클론
```bash
git clone https://github.com/EnzoMH/advanced_crawling.wiki.git
```

2. 페이지 수정 후 커밋
```bash
git add .
git commit -m "docs: FAQ 페이지 업데이트"
git push origin master
```

### 코드 주석
```python
class CrawlingService:
    """
    크롤링 작업을 관리하는 싱글톤 서비스 클래스.
    
    이 클래스는 웹 크롤링 작업의 시작, 중지, 진행률 추적을 담당합니다.
    싱글톤 패턴을 사용하여 메모리 효율성을 보장합니다.
    
    Attributes:
        _instance: 싱글톤 인스턴스
        _lock: 스레드 안전성을 위한 락
        is_running: 크롤링 실행 상태
    """
```

## 🎯 기여 영역

### 우선순위 높음
- 🐛 버그 수정
- 📈 성능 개선
- 🔐 보안 강화
- 📱 모바일 최적화

### 우선순위 중간
- ✨ 새로운 기능
- 🎨 UI/UX 개선
- 📚 문서 개선
- 🧪 테스트 추가

### 우선순위 낮음
- 🔧 코드 리팩토링
- 📝 주석 개선
- 🌐 국제화 지원

## 🏆 기여자 인정

### 기여자 목록
모든 기여자는 README.md의 Contributors 섹션에 추가됩니다.

### 기여 통계
- GitHub Insights에서 기여 통계 확인
- 월간/분기별 기여자 하이라이트

## 📞 도움 요청

### 질문이 있으신가요?
- [GitHub Discussions](https://github.com/EnzoMH/advanced_crawling/discussions)
- [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues)

### 멘토링
- 새로운 기여자를 위한 멘토링 프로그램
- 첫 기여자를 위한 "good first issue" 라벨

## 🎉 첫 기여 가이드

### Good First Issues
- 라벨 `good first issue`가 붙은 이슈들
- 비교적 간단하고 명확한 작업들
- 새로운 기여자에게 적합

### 예시 작업들
- 오타 수정
- 문서 개선
- 간단한 버그 수정
- 테스트 케이스 추가

## 📋 체크리스트

### 코드 기여 전 확인사항
- [ ] 관련 이슈 확인
- [ ] 기존 코드 스타일 준수
- [ ] 테스트 작성 및 실행
- [ ] 문서 업데이트
- [ ] 커밋 메시지 작성

### PR 제출 전 확인사항
- [ ] 최신 main 브랜치와 동기화
- [ ] 충돌 해결
- [ ] CI/CD 통과
- [ ] 리뷰 요청

## 🌟 행동 강령

### 우리의 약속
- 모든 참여자를 존중합니다
- 건설적인 피드백을 제공합니다
- 다양성과 포용성을 추구합니다

### 금지 행위
- 괴롭힘이나 차별
- 부적절한 언어 사용
- 개인 정보 공개

---

**Advanced Crawling System** 프로젝트에 기여해 주셔서 감사합니다! 
함께 더 나은 소프트웨어를 만들어가요! 🚀 