# 🏢 Advanced Church CRM System Wiki

![Advanced Crawling](https://img.shields.io/badge/Version-2.1.0-blue.svg)
![Python](https://img.shields.io/badge/Python-3.8+-green.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-teal.svg)
![Status](https://img.shields.io/badge/Status-Production-brightgreen.svg)
![GCP](https://img.shields.io/badge/GCP-Deployed-orange.svg)

## 🌟 최신 소식 (2025.07.07)

### 🌐 GCP 프로덕션 배포 완료!
Advanced Crawling System이 **Google Cloud Platform**에 성공적으로 배포되었습니다!

#### 🚀 바로 사용해보세요
- **메인 서비스**: http://34.47.113.22:8000
- **대시보드**: http://34.47.113.22:8000/dashboard
- **API 문서**: http://34.47.113.22:8000/docs

#### ✨ 주요 성과
- ☁️ **클라우드 배포**: GCP Compute Engine e2-medium
- 🗄️ **데이터베이스**: PostgreSQL 15 (11,000개 기관 데이터)
- 🔐 **보안**: 이중 방화벽 + SSH 키 인증
- 📊 **24시간 운영**: 무중단 서비스 제공

## 🎯 프로젝트 개요

**Advanced Crawling System**은 교회 및 종교기관 정보를 체계적으로 수집, 관리, 분석하는 종합 CRM 플랫폼입니다. AI 기반 크롤링 기술과 현대적인 웹 아키텍처를 결합하여 효율적인 데이터 관리를 제공합니다.

### 📊 주요 통계
- **수집된 기관 수**: 218,039개
- **지원 지역**: 전국 17개 시도
- **데이터 품질**: 95% 이상
- **API 엔드포인트**: 40개
- **마지막 업데이트**: 2025.06.27

## 🏗️ 시스템 아키텍처

```
Frontend (Templates/JS) → API Layer → Service Layer → Database Layer
```

### 4-Layer Architecture
1. **Frontend Layer**: React 기반 사용자 인터페이스
2. **API Layer**: RESTful API (FastAPI)
3. **Service Layer**: 비즈니스 로직 처리
4. **Database Layer**: SQLite 데이터 저장소

## 🚀 주요 기능

### 📡 크롤링 시스템
- **AI 기반 크롤링**: Gemini API 활용 지능형 데이터 추출
- **다중 소스 지원**: 네이버 지도, 공식 웹사이트, 소셜미디어
- **실시간 진행률**: WebSocket 기반 실시간 상태 업데이트
- **품질 검증**: 자동 데이터 검증 및 정제

### 🎯 CRM 기능
- **조직 관리**: 교회/기관 정보 체계적 관리
- **연락처 강화**: AI 기반 연락처 정보 보완
- **통계 분석**: 실시간 데이터 분석 및 시각화
- **데이터 내보내기**: Excel, CSV, JSON 다중 포맷 지원

### 📈 분석 도구
- **지역별 분석**: 시도/시군구별 기관 분포
- **품질 지표**: 데이터 완성도 및 신뢰도 측정
- **트렌드 분석**: 시계열 데이터 분석
- **대시보드**: 실시간 KPI 모니터링

## 📚 문서 구조

| 페이지 | 설명 |
|--------|------|
| [Getting Started](Getting-Started) | 설치 및 시작 가이드 |
| [Architecture](Architecture) | 시스템 아키텍처 상세 |
| [API Documentation](API-Documentation) | API 엔드포인트 문서 |
| [Database Schema](Database-Schema) | 데이터베이스 구조 |
| [Frontend Guide](Frontend-Guide) | 프론트엔드 개발 가이드 |
| [Deployment](Deployment) | 배포 및 운영 가이드 |
| [GCP Deployment Guide](GCP-Deployment-Guide) | GCP 클라우드 배포 가이드 |
| [Testing Guide](Testing-Guide) | 테스트 방법론 |
| [Changelog](Changelog) | 버전별 변경사항 |
| [FAQ](FAQ) | 자주 묻는 질문 |
| [Contributing](Contributing) | 기여 가이드 |
| [Support](Support) | 지원 및 문의 |

## 🔧 기술 스택

### Backend
- **Python 3.8+**: 메인 개발 언어
- **FastAPI**: 현대적 웹 프레임워크 (ASGI)
- **SQLite**: 데이터베이스
- **SQLAlchemy**: ORM
- **Gemini API**: AI 크롤링

### Frontend
- **HTML5/CSS3**: 마크업 및 스타일링
- **JavaScript ES6+**: 클라이언트 로직
- **Bootstrap 5**: UI 프레임워크
- **Chart.js**: 데이터 시각화

### DevOps
- **Git**: 버전 관리
- **GitHub**: 코드 저장소
- **GitHub Wiki**: 문서화

## 🎯 최신 업데이트 (v2.0.0)

### 🚀 Phase 4 리팩토링 완료
- **코드 최적화**: crm_app.py 63% 코드 감소 (1003 → 365라인)
- **아키텍처 개선**: 4-Layer 구조 완성
- **API 정리**: 중복 API 20개 제거, 기능별 분류
- **성능 향상**: 싱글톤 패턴, 메모리 최적화
- **문서화**: 완전한 Wiki 구축

### 🎨 UI/UX 개선
- **통계 페이지**: 완전한 CSS 구현
- **반응형 디자인**: 모바일 최적화
- **사용자 경험**: 직관적인 인터페이스

## 🤝 기여하기

이 프로젝트는 오픈소스이며, 기여를 환영합니다!

1. 이슈 리포팅: [GitHub Issues](https://github.com/EnzoMH/advanced_crawling/issues)
2. 기능 제안: [Feature Requests](https://github.com/EnzoMH/advanced_crawling/issues/new)
3. 코드 기여: [Contributing Guide](Contributing)

## 📞 지원

- **문의**: [Support 페이지](Support) 참조
- **FAQ**: [자주 묻는 질문](FAQ)
- **GitHub Issues**: 버그 리포트 및 기능 요청

---

**Advanced Crawling System** - 교회 및 종교기관을 위한 현대적 CRM 솔루션

*Last Updated: 2025.07.07 | Version: 2.1.0 | GCP Production Deployed* 