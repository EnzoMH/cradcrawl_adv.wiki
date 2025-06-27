# Frontend Guide

Advanced Crawling System의 프론트엔드 개발 및 커스터마이징 가이드입니다.

## 🎨 Frontend 아키텍처

### 기술 스택
- **HTML5**: 시맨틱 마크업
- **CSS3**: 모던 스타일링 (Grid, Flexbox)
- **JavaScript ES6+**: 모던 클라이언트 로직
- **Bootstrap 5**: 반응형 UI 프레임워크
- **Chart.js**: 데이터 시각화
- **Jinja2**: 서버사이드 템플릿 (FastAPI 지원)

### 디렉토리 구조
```
templates/
├── html/                    # HTML 템플릿
│   ├── index.html          # 메인 대시보드
│   ├── organizations.html   # 조직 관리
│   ├── enrichment.html     # 데이터 강화
│   ├── statistics.html     # 통계 분석
│   ├── dashboard.html      # 종합 대시보드
│   ├── login.html          # 로그인 페이지
│   ├── 404.html           # 404 오류 페이지
│   ├── 500.html           # 500 오류 페이지
│   └── shared-navigation.html # 공통 네비게이션
├── css/
│   └── style.css           # 통합 스타일시트
└── js/                     # JavaScript 모듈
    ├── api.js              # API 통신
    ├── dashboard.js        # 대시보드 로직
    ├── organizations.js    # 조직 관리 로직
    ├── enrichment.js       # 데이터 강화 로직
    ├── statistics.js       # 통계 분석 로직
    ├── main.js             # 메인 애플리케이션
    ├── ui.js               # UI 유틸리티
    └── utils.js            # 공통 유틸리티
```

## 🔧 개발 환경 설정

### 1. 개발 도구
```bash
# 브라우저 개발자 도구 사용
# Chrome DevTools, Firefox Developer Tools

# 코드 에디터 확장
- Live Server (VS Code)
- Prettier (코드 포맷팅)
- ESLint (JavaScript 린팅)
```

### 2. 로컬 개발 서버
```bash
# FastAPI 개발 서버 실행
uvicorn crm_app:app --reload --host 0.0.0.0 --port 8000

# 브라우저에서 접속
http://localhost:8000
```

### 3. 핫 리로드 설정
```bash
# 개발 모드에서 자동 리로드 활성화
uvicorn crm_app:app --reload --host 0.0.0.0 --port 8000
```

## 📱 HTML 템플릿 구조

### 기본 템플릿 구조
```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Advanced Crawling System{% endblock %}</title>
    
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet">
    
    <!-- Custom CSS -->
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
    
    {% block head %}{% endblock %}
</head>
<body>
    <!-- Navigation -->
    {% include 'html/shared-navigation.html' %}
    
    <!-- Main Content -->
    <main class="container-fluid">
        {% block content %}{% endblock %}
    </main>
    
    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"></script>
    
    <!-- Custom JS -->
    {% block scripts %}{% endblock %}
</body>
</html>
```

### 페이지별 템플릿 예시
```html
<!-- organizations.html -->
{% extends "base.html" %}

{% block title %}조직 관리 - Advanced Crawling System{% endblock %}

{% block content %}
<div class="row">
    <div class="col-12">
        <h1>조직 관리</h1>
        <div id="organizations-container">
            <!-- 동적 콘텐츠 -->
        </div>
    </div>
</div>
{% endblock %}

{% block scripts %}
<script src="{{ url_for('static', filename='js/organizations.js') }}"></script>
{% endblock %}
```

## 🎨 CSS 스타일링

### CSS 변수 시스템
```css
:root {
    /* 색상 팔레트 */
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --success-color: #28a745;
    --danger-color: #dc3545;
    --warning-color: #ffc107;
    --info-color: #17a2b8;
    
    /* 간격 */
    --spacing-xs: 0.25rem;
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --spacing-xl: 3rem;
    
    /* 폰트 */
    --font-family-primary: 'Noto Sans KR', sans-serif;
    --font-size-base: 1rem;
    --font-size-lg: 1.25rem;
    --font-size-sm: 0.875rem;
}
```

### 반응형 디자인
```css
/* 모바일 우선 접근법 */
.container {
    padding: var(--spacing-md);
}

/* 태블릿 */
@media (min-width: 768px) {
    .container {
        padding: var(--spacing-lg);
    }
}

/* 데스크톱 */
@media (min-width: 1024px) {
    .container {
        padding: var(--spacing-xl);
    }
}
```

### 컴포넌트 스타일
```css
/* 카드 컴포넌트 */
.card-custom {
    border: none;
    border-radius: 12px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card-custom:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

/* 통계 위젯 */
.stats-widget {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: var(--spacing-lg);
    border-radius: 12px;
}
```

## 💻 JavaScript 개발

### 모듈 구조
```javascript
// api.js - API 통신 모듈
class APIClient {
    constructor(baseURL = '/api') {
        this.baseURL = baseURL;
    }
    
    async get(endpoint) {
        const response = await fetch(`${this.baseURL}${endpoint}`);
        return response.json();
    }
    
    async post(endpoint, data) {
        const response = await fetch(`${this.baseURL}${endpoint}`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(data)
        });
        return response.json();
    }
}

// 전역 API 클라이언트
const api = new APIClient();
```

### 컴포넌트 패턴
```javascript
// organizations.js - 조직 관리 컴포넌트
class OrganizationManager {
    constructor() {
        this.container = document.getElementById('organizations-container');
        this.init();
    }
    
    async init() {
        await this.loadOrganizations();
        this.bindEvents();
    }
    
    async loadOrganizations() {
        try {
            const data = await api.get('/organizations');
            this.renderOrganizations(data.organizations);
        } catch (error) {
            this.showError('조직 데이터를 불러오는데 실패했습니다.');
        }
    }
    
    renderOrganizations(organizations) {
        const html = organizations.map(org => `
            <div class="col-md-6 col-lg-4 mb-3">
                <div class="card card-custom">
                    <div class="card-body">
                        <h5 class="card-title">${org.name}</h5>
                        <p class="card-text">${org.address}</p>
                        <button class="btn btn-primary" onclick="organizationManager.editOrganization(${org.id})">
                            수정
                        </button>
                    </div>
                </div>
            </div>
        `).join('');
        
        this.container.innerHTML = html;
    }
    
    bindEvents() {
        // 이벤트 리스너 등록
    }
}

// 초기화
document.addEventListener('DOMContentLoaded', () => {
    window.organizationManager = new OrganizationManager();
});
```

### 상태 관리
```javascript
// utils.js - 상태 관리 유틸리티
class StateManager {
    constructor() {
        this.state = {};
        this.listeners = {};
    }
    
    setState(key, value) {
        this.state[key] = value;
        this.notifyListeners(key, value);
    }
    
    getState(key) {
        return this.state[key];
    }
    
    subscribe(key, callback) {
        if (!this.listeners[key]) {
            this.listeners[key] = [];
        }
        this.listeners[key].push(callback);
    }
    
    notifyListeners(key, value) {
        if (this.listeners[key]) {
            this.listeners[key].forEach(callback => callback(value));
        }
    }
}

// 전역 상태 관리자
const stateManager = new StateManager();
```

## 📊 데이터 시각화

### Chart.js 설정
```javascript
// statistics.js - 통계 차트
class StatisticsChart {
    constructor(canvasId) {
        this.canvas = document.getElementById(canvasId);
        this.chart = null;
    }
    
    createRegionChart(data) {
        const ctx = this.canvas.getContext('2d');
        
        this.chart = new Chart(ctx, {
            type: 'doughnut',
            data: {
                labels: data.labels,
                datasets: [{
                    data: data.values,
                    backgroundColor: [
                        '#FF6384',
                        '#36A2EB',
                        '#FFCE56',
                        '#4BC0C0',
                        '#9966FF'
                    ]
                }]
            },
            options: {
                responsive: true,
                plugins: {
                    legend: {
                        position: 'bottom'
                    },
                    tooltip: {
                        callbacks: {
                            label: function(context) {
                                const label = context.label || '';
                                const value = context.parsed;
                                const total = context.dataset.data.reduce((a, b) => a + b, 0);
                                const percentage = ((value / total) * 100).toFixed(1);
                                return `${label}: ${value} (${percentage}%)`;
                            }
                        }
                    }
                }
            }
        });
    }
    
    updateChart(newData) {
        if (this.chart) {
            this.chart.data = newData;
            this.chart.update();
        }
    }
}
```

## 🔄 AJAX 및 실시간 업데이트

### 실시간 진행률 표시
```javascript
// enrichment.js - 크롤링 진행률
class CrawlingProgress {
    constructor() {
        this.progressBar = document.getElementById('crawling-progress');
        this.statusText = document.getElementById('status-text');
        this.isPolling = false;
    }
    
    startCrawling() {
        api.post('/enrichment/start', {})
            .then(() => {
                this.startPolling();
            })
            .catch(error => {
                this.showError('크롤링 시작에 실패했습니다.');
            });
    }
    
    startPolling() {
        this.isPolling = true;
        this.pollProgress();
    }
    
    async pollProgress() {
        if (!this.isPolling) return;
        
        try {
            const data = await api.get('/enrichment/status');
            this.updateProgress(data);
            
            if (data.status === 'running') {
                setTimeout(() => this.pollProgress(), 1000);
            } else {
                this.isPolling = false;
            }
        } catch (error) {
            console.error('진행률 조회 실패:', error);
            setTimeout(() => this.pollProgress(), 5000);
        }
    }
    
    updateProgress(data) {
        const percentage = Math.round(data.progress);
        this.progressBar.style.width = `${percentage}%`;
        this.progressBar.textContent = `${percentage}%`;
        this.statusText.textContent = `${data.processed}/${data.total} 처리 완료`;
    }
}
```

## 🎯 성능 최적화

### 이미지 최적화
```css
/* 이미지 지연 로딩 */
img[data-src] {
    opacity: 0;
    transition: opacity 0.3s;
}

img[data-loaded="true"] {
    opacity: 1;
}
```

```javascript
// 지연 로딩 구현
const imageObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            const img = entry.target;
            img.src = img.dataset.src;
            img.dataset.loaded = "true";
            imageObserver.unobserve(img);
        }
    });
});

document.querySelectorAll('img[data-src]').forEach(img => {
    imageObserver.observe(img);
});
```

### 코드 번들링
```javascript
// 모듈 동적 로딩
async function loadModule(moduleName) {
    const module = await import(`./modules/${moduleName}.js`);
    return module.default;
}

// 페이지별 스크립트 로딩
const currentPage = document.body.dataset.page;
if (currentPage) {
    loadModule(currentPage).then(PageModule => {
        new PageModule();
    });
}
```

## 🧪 테스트

### 단위 테스트
```javascript
// tests/frontend/test-api.js
describe('APIClient', () => {
    let api;
    
    beforeEach(() => {
        api = new APIClient();
    });
    
    test('should fetch organizations', async () => {
        const mockResponse = { organizations: [] };
        global.fetch = jest.fn().mockResolvedValue({
            json: () => Promise.resolve(mockResponse)
        });
        
        const result = await api.get('/organizations');
        expect(result).toEqual(mockResponse);
    });
});
```

### E2E 테스트
```javascript
// cypress/integration/organizations.spec.js
describe('Organizations Page', () => {
    beforeEach(() => {
        cy.visit('/organizations');
    });
    
    it('should display organizations list', () => {
        cy.get('[data-testid="organizations-list"]').should('be.visible');
        cy.get('.card-custom').should('have.length.greaterThan', 0);
    });
    
    it('should create new organization', () => {
        cy.get('[data-testid="add-organization-btn"]').click();
        cy.get('[data-testid="organization-name"]').type('테스트 교회');
        cy.get('[data-testid="organization-address"]').type('서울시 강남구');
        cy.get('[data-testid="save-btn"]').click();
        
        cy.contains('테스트 교회').should('be.visible');
    });
});
```

## 🔧 디버깅 도구

### 브라우저 개발자 도구
```javascript
// 디버깅 헬퍼 함수
window.debug = {
    logState: () => console.log('Current State:', stateManager.state),
    logAPI: (endpoint) => api.get(endpoint).then(console.log),
    clearCache: () => localStorage.clear(),
    toggleDebugMode: () => {
        document.body.classList.toggle('debug-mode');
    }
};
```

### 성능 모니터링
```javascript
// 성능 측정
class PerformanceMonitor {
    static measureFunction(fn, name) {
        return function(...args) {
            const start = performance.now();
            const result = fn.apply(this, args);
            const end = performance.now();
            console.log(`${name} 실행시간: ${end - start}ms`);
            return result;
        };
    }
    
    static measureRender(component) {
        const start = performance.now();
        component.render();
        const end = performance.now();
        console.log(`렌더링 시간: ${end - start}ms`);
    }
}
```

---

프론트엔드 개발에 대한 추가 질문이 있으시면 [Support](Support) 페이지를 참조해 주세요! 