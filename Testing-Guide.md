 # Testing Guide

Advanced Crawling System의 테스트 방법론과 가이드입니다.

## 🧪 테스트 전략

### 테스트 피라미드
```
      🔺 E2E Tests (소수)
     🔸🔸🔸 Integration Tests (중간)
   🔹🔹🔹🔹🔹 Unit Tests (다수)
```

### 테스트 유형
- **Unit Tests**: 개별 함수/클래스 테스트
- **Integration Tests**: 컴포넌트 간 연동 테스트
- **E2E Tests**: 전체 워크플로우 테스트
- **Performance Tests**: 성능 및 부하 테스트

## 🛠️ 테스트 환경 설정

### 의존성 설치
```bash
# 테스트 의존성 설치
pip install pytest pytest-cov pytest-mock requests-mock

# 선택적 의존성
pip install selenium webdriver-manager  # E2E 테스트용
```

### 테스트 구조
```
tests/
├── unit/                    # 단위 테스트
│   ├── test_services/
│   │   ├── test_organization_service.py
│   │   ├── test_crawling_service.py
│   │   └── test_contact_enrichment_service.py
│   ├── test_api/
│   │   ├── test_organization_api.py
│   │   ├── test_enrichment_api.py
│   │   └── test_statistics_api.py
│   └── test_utils/
├── integration/             # 통합 테스트
│   ├── test_api_integration.py
│   ├── test_database_integration.py
│   └── test_crawling_integration.py
├── e2e/                    # E2E 테스트
│   ├── test_user_workflows.py
│   └── test_crawling_workflows.py
├── performance/            # 성능 테스트
│   └── test_load_testing.py
├── fixtures/               # 테스트 데이터
│   ├── sample_organizations.json
│   └── mock_responses.json
└── conftest.py            # pytest 설정
```

## 🔬 단위 테스트

### 기본 테스트 작성
```python
# tests/unit/test_services/test_organization_service.py
import pytest
from unittest.mock import Mock, patch
from services.organization_service import OrganizationService

class TestOrganizationService:
    def setup_method(self):
        """각 테스트 메서드 실행 전 호출"""
        self.service = OrganizationService()
    
    def test_get_all_organizations_success(self):
        """조직 목록 조회 성공 테스트"""
        # Given
        expected_count = 5
        
        # When
        with patch.object(self.service, '_get_db_session') as mock_session:
            mock_session.return_value.query.return_value.count.return_value = expected_count
            result = self.service.get_all_organizations()
        
        # Then
        assert isinstance(result, dict)
        assert result['success'] is True
        assert 'organizations' in result
    
    def test_create_organization_with_valid_data(self):
        """유효한 데이터로 조직 생성 테스트"""
        # Given
        org_data = {
            'name': '테스트 교회',
            'address': '서울시 강남구',
            'phone': '02-1234-5678'
        }
        
        # When
        result = self.service.create_organization(org_data)
        
        # Then
        assert result['success'] is True
        assert result['data']['name'] == org_data['name']
    
    def test_create_organization_with_invalid_data(self):
        """잘못된 데이터로 조직 생성 실패 테스트"""
        # Given
        invalid_data = {'name': ''}  # 빈 이름
        
        # When
        result = self.service.create_organization(invalid_data)
        
        # Then
        assert result['success'] is False
        assert 'error' in result
    
    @pytest.mark.parametrize("search_term,expected_count", [
        ("교회", 100),
        ("성당", 50),
        ("사찰", 30),
    ])
    def test_search_organizations(self, search_term, expected_count):
        """조직 검색 매개변수 테스트"""
        with patch.object(self.service, '_search_in_database') as mock_search:
            mock_search.return_value = [Mock() for _ in range(expected_count)]
            
            result = self.service.search_organizations(search_term)
            
            assert len(result['organizations']) == expected_count
```

### Mock을 활용한 외부 의존성 테스트
```python
# tests/unit/test_services/test_crawling_service.py
import pytest
from unittest.mock import Mock, patch, MagicMock
from services.crawling_service import CrawlingService

class TestCrawlingService:
    def setup_method(self):
        # 싱글톤 인스턴스 초기화
        CrawlingService._instance = None
        self.service = CrawlingService()
    
    @patch('requests.get')
    def test_crawl_naver_map_success(self, mock_get):
        """네이버 지도 크롤링 성공 테스트"""
        # Given
        mock_response = Mock()
        mock_response.status_code = 200
        mock_response.json.return_value = {
            'places': [
                {'name': '테스트 교회', 'address': '서울시 강남구'}
            ]
        }
        mock_get.return_value = mock_response
        
        # When
        result = self.service.crawl_naver_map('교회', '서울')
        
        # Then
        assert result['success'] is True
        assert len(result['data']) == 1
        mock_get.assert_called_once()
    
    @patch('requests.get')
    def test_crawl_naver_map_failure(self, mock_get):
        """네이버 지도 크롤링 실패 테스트"""
        # Given
        mock_get.side_effect = Exception("Network error")
        
        # When
        result = self.service.crawl_naver_map('교회', '서울')
        
        # Then
        assert result['success'] is False
        assert 'error' in result
    
    def test_singleton_pattern(self):
        """싱글톤 패턴 동작 확인"""
        # Given & When
        service1 = CrawlingService()
        service2 = CrawlingService()
        
        # Then
        assert service1 is service2
```

## 🔗 통합 테스트

### API 통합 테스트
```python
# tests/integration/test_api_integration.py
import pytest
import json
from crm_app import app

class TestAPIIntegration:
    @pytest.fixture
    def client(self):
        """Flask 테스트 클라이언트"""
        app.config['TESTING'] = True
        with app.test_client() as client:
            yield client
    
    def test_organizations_api_flow(self, client):
        """조직 API 전체 플로우 테스트"""
        # 1. 조직 목록 조회
        response = client.get('/api/organizations')
        assert response.status_code == 200
        
        initial_data = json.loads(response.data)
        initial_count = len(initial_data['organizations'])
        
        # 2. 새 조직 생성
        new_org = {
            'name': '통합테스트 교회',
            'address': '서울시 테스트구',
            'phone': '02-9999-9999'
        }
        
        response = client.post('/api/organizations', 
                             data=json.dumps(new_org),
                             content_type='application/json')
        assert response.status_code == 201
        
        created_org = json.loads(response.data)
        org_id = created_org['data']['id']
        
        # 3. 생성된 조직 조회
        response = client.get(f'/api/organizations/{org_id}')
        assert response.status_code == 200
        
        org_data = json.loads(response.data)
        assert org_data['data']['name'] == new_org['name']
        
        # 4. 조직 수정
        updated_data = {'name': '수정된 교회명'}
        response = client.put(f'/api/organizations/{org_id}',
                            data=json.dumps(updated_data),
                            content_type='application/json')
        assert response.status_code == 200
        
        # 5. 조직 삭제
        response = client.delete(f'/api/organizations/{org_id}')
        assert response.status_code == 200
        
        # 6. 삭제 확인
        response = client.get(f'/api/organizations/{org_id}')
        assert response.status_code == 404
```

### 데이터베이스 통합 테스트
```python
# tests/integration/test_database_integration.py
import pytest
from database.database import get_db_session
from database.models import Organization

class TestDatabaseIntegration:
    @pytest.fixture
    def db_session(self):
        """테스트용 데이터베이스 세션"""
        session = get_db_session()
        yield session
        # 테스트 후 롤백
        session.rollback()
        session.close()
    
    def test_organization_crud_operations(self, db_session):
        """조직 CRUD 연산 테스트"""
        # Create
        org = Organization(
            name='DB 테스트 교회',
            address='서울시 DB구',
            phone='02-8888-8888'
        )
        db_session.add(org)
        db_session.commit()
        
        created_id = org.id
        assert created_id is not None
        
        # Read
        retrieved_org = db_session.query(Organization).filter_by(id=created_id).first()
        assert retrieved_org is not None
        assert retrieved_org.name == 'DB 테스트 교회'
        
        # Update
        retrieved_org.name = '수정된 DB 교회'
        db_session.commit()
        
        updated_org = db_session.query(Organization).filter_by(id=created_id).first()
        assert updated_org.name == '수정된 DB 교회'
        
        # Delete
        db_session.delete(updated_org)
        db_session.commit()
        
        deleted_org = db_session.query(Organization).filter_by(id=created_id).first()
        assert deleted_org is None
```

## 🌐 E2E 테스트

### Selenium을 이용한 브라우저 테스트
```python
# tests/e2e/test_user_workflows.py
import pytest
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from webdriver_manager.chrome import ChromeDriverManager

class TestUserWorkflows:
    @pytest.fixture
    def driver(self):
        """Selenium WebDriver 설정"""
        options = webdriver.ChromeOptions()
        options.add_argument('--headless')  # 헤드리스 모드
        options.add_argument('--no-sandbox')
        options.add_argument('--disable-dev-shm-usage')
        
        driver = webdriver.Chrome(
            ChromeDriverManager().install(),
            options=options
        )
        driver.implicitly_wait(10)
        yield driver
        driver.quit()
    
    def test_organization_management_workflow(self, driver):
        """조직 관리 워크플로우 E2E 테스트"""
        # 1. 메인 페이지 접속
        driver.get('http://localhost:5000')
        assert 'Advanced Crawling System' in driver.title
        
        # 2. 조직 관리 페이지로 이동
        org_menu = WebDriverWait(driver, 10).until(
            EC.element_to_be_clickable((By.LINK_TEXT, '조직 관리'))
        )
        org_menu.click()
        
        # 3. 새 조직 추가 버튼 클릭
        add_button = WebDriverWait(driver, 10).until(
            EC.element_to_be_clickable((By.ID, 'add-organization-btn'))
        )
        add_button.click()
        
        # 4. 조직 정보 입력
        name_field = driver.find_element(By.ID, 'organization-name')
        name_field.send_keys('E2E 테스트 교회')
        
        address_field = driver.find_element(By.ID, 'organization-address')
        address_field.send_keys('서울시 E2E구')
        
        phone_field = driver.find_element(By.ID, 'organization-phone')
        phone_field.send_keys('02-7777-7777')
        
        # 5. 저장 버튼 클릭
        save_button = driver.find_element(By.ID, 'save-organization-btn')
        save_button.click()
        
        # 6. 성공 메시지 확인
        success_message = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.CLASS_NAME, 'alert-success'))
        )
        assert '조직이 성공적으로 추가되었습니다' in success_message.text
        
        # 7. 조직 목록에서 확인
        organization_cards = driver.find_elements(By.CLASS_NAME, 'organization-card')
        organization_names = [card.find_element(By.CLASS_NAME, 'card-title').text 
                            for card in organization_cards]
        assert 'E2E 테스트 교회' in organization_names
```

## ⚡ 성능 테스트

### 부하 테스트
```python
# tests/performance/test_load_testing.py
import pytest
import asyncio
import aiohttp
import time
from concurrent.futures import ThreadPoolExecutor

class TestPerformance:
    BASE_URL = 'http://localhost:5000'
    
    def test_api_response_time(self):
        """API 응답 시간 테스트"""
        import requests
        
        start_time = time.time()
        response = requests.get(f'{self.BASE_URL}/api/organizations')
        end_time = time.time()
        
        response_time = end_time - start_time
        
        assert response.status_code == 200
        assert response_time < 2.0  # 2초 이내 응답
    
    def test_concurrent_requests(self):
        """동시 요청 처리 테스트"""
        def make_request():
            import requests
            response = requests.get(f'{self.BASE_URL}/api/organizations')
            return response.status_code == 200
        
        # 10개의 동시 요청
        with ThreadPoolExecutor(max_workers=10) as executor:
            futures = [executor.submit(make_request) for _ in range(10)]
            results = [future.result() for future in futures]
        
        # 모든 요청이 성공해야 함
        assert all(results)
    
    async def test_async_load_test(self):
        """비동기 부하 테스트"""
        async def fetch(session, url):
            async with session.get(url) as response:
                return response.status == 200
        
        async with aiohttp.ClientSession() as session:
            tasks = [fetch(session, f'{self.BASE_URL}/api/organizations') 
                    for _ in range(50)]
            results = await asyncio.gather(*tasks)
        
        success_rate = sum(results) / len(results)
        assert success_rate >= 0.95  # 95% 이상 성공률
```

## 📊 테스트 커버리지

### 커버리지 측정
```bash
# 커버리지 포함 테스트 실행
pytest --cov=services --cov=api --cov-report=html tests/

# 커버리지 리포트 확인
open htmlcov/index.html
```

### 커버리지 설정
```ini
# .coveragerc
[run]
source = services, api, database
omit = 
    */tests/*
    */venv/*
    */migrations/*
    */__pycache__/*

[report]
exclude_lines =
    pragma: no cover
    def __repr__
    raise AssertionError
    raise NotImplementedError
```

## 🔧 테스트 유틸리티

### 테스트 픽스처
```python
# tests/conftest.py
import pytest
import tempfile
import os
from crm_app import app
from database.database import init_db

@pytest.fixture(scope='session')
def test_app():
    """테스트용 Flask 앱"""
    # 임시 데이터베이스 파일 생성
    db_fd, app.config['DATABASE'] = tempfile.mkstemp()
    app.config['TESTING'] = True
    
    with app.app_context():
        init_db()
        yield app
    
    os.close(db_fd)
    os.unlink(app.config['DATABASE'])

@pytest.fixture
def sample_organization():
    """샘플 조직 데이터"""
    return {
        'name': '샘플 교회',
        'address': '서울시 샘플구',
        'phone': '02-0000-0000',
        'email': 'sample@church.org'
    }

@pytest.fixture
def mock_crawling_response():
    """크롤링 응답 모킹 데이터"""
    return {
        'places': [
            {
                'name': '테스트 교회 1',
                'address': '서울시 강남구',
                'phone': '02-1111-1111'
            },
            {
                'name': '테스트 교회 2',
                'address': '서울시 서초구',
                'phone': '02-2222-2222'
            }
        ]
    }
```

## 🚀 테스트 실행

### 기본 테스트 실행
```bash
# 모든 테스트 실행
pytest

# 특정 디렉토리 테스트
pytest tests/unit/

# 특정 파일 테스트
pytest tests/unit/test_services/test_organization_service.py

# 특정 테스트 메서드 실행
pytest tests/unit/test_services/test_organization_service.py::TestOrganizationService::test_create_organization_with_valid_data
```

### 테스트 옵션
```bash
# 상세 출력
pytest -v

# 실패한 테스트만 재실행
pytest --lf

# 병렬 테스트 실행 (pytest-xdist 필요)
pytest -n 4

# 느린 테스트 표시
pytest --durations=10

# 특정 마커 테스트만 실행
pytest -m "not slow"
```

### CI/CD에서 테스트 실행
```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.10'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: |
        pytest --cov=services --cov=api --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v1
      with:
        file: ./coverage.xml
```

---

테스트 관련 추가 질문이 있으시면 [Support](Support) 페이지를 참조해 주세요! 