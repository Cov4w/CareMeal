# CareMeal

**CareMeal**은 사용자의 건강 정보, 식습관, 체성분 데이터를 분석하여 맞춤형 식단과 건강 조언을 제공하는 **RAG 기반 AI 헬스케어 플랫폼**입니다.

---

## 주요 기능

- **개인 맞춤형 AI 상담 (RAG)**: 검증된 의학 자료(삼성서울병원·세브란스 등)를 ChromaDB 벡터 스토어에 구축하고, 사용자의 연령·질환·식단 기록을 반영한 맞춤형 건강 상담 및 식단 피드백 제공
- **식단 및 혈당 기록 관리**: 아침/점심/저녁/간식/야식 식단 기록(메뉴명·이미지 기반 자동 입력 지원)과 혈당 추이 시각화
- **영양 정밀 진단 및 관리 기간 추적**: 설문 기반 일별 영양 진단 리포트 DB 동기화 및 가입일 기준 건강 관리 기간 표시
- **하이브리드 맞춤 레시피 추천**: 기록된 식단 데이터를 분석하여 개인화 레시피 추천 및 상세 정보 제공
- **체성분 분석 및 스마트 체중계 연동**: 임피던스 기반 체성분(BMI, 체지방률, 근육량, 기초대사량, 내장지방, 체형 등) 계산 및 샤오미 S400 BLE 체중계 브릿지(`scripts/scale_bridge.py`) 지원
- **UI/UX 및 보안 강화**: 다크모드 지원(`localStorage` 영속화), 브라우저 히스토리 기반 해시 라우팅, Argon2 비밀번호 해싱 및 JWT 인증

---

## 기술 스택

### Backend
- **Framework**: FastAPI, Uvicorn, SQLAlchemy, Pydantic
- **AI & RAG**: LangChain, Google Gemini / OpenAI, HuggingFace Sentence-Transformers, ChromaDB
- **Database**: PostgreSQL 15 (`psycopg2-binary`), SQLite (개발/마이그레이션 지원)
- **Security**: Passlib (`Argon2`), `python-jose` (JWT)

### Frontend
- **Framework**: React 19, Vite 6, TypeScript 5.8
- **HTTP & UI**: Axios, Lucide React, React Markdown, TailwindCSS (다크모드 지원)
- **State & Routing**: React Context (`ThemeContext`) & Browser History API

### Infrastructure & Deployment
- **Container**: Docker, Docker Compose (`docker-compose.yml`, `docker-compose.prod.yml`), Nginx

---

## 실행 방법

### 1. 환경 변수 설정
```bash
cp .env.example .env
# .env 파일에 DATABASE_URL, GEMINI_API_KEY, JWT_SECRET_KEY 등을 입력
```

### 2. Docker Compose로 실행 (권장)
```bash
docker compose up -d --build
```
- Frontend: `http://localhost` (80)
- Backend API: `http://localhost:8000`
- Swagger 문서: `http://localhost:8000/docs`

### 3. 로컬 개발 환경 실행

#### Backend
```bash
pip install -r requirements.txt

# 벡터 DB 구축 (최초 1회, data/ 폴더 문서 기반)
python ingest.py

# 서버 실행
uvicorn main:app --reload
```

#### Frontend
```bash
cd temp
npm install
npm run dev
```

#### SQLite → PostgreSQL 데이터 마이그레이션 (선택)
```bash
python scripts/migrate_to_postgres.py
```

#### 샤오미 S400 체중계 브릿지 (선택)
```bash
pip install bleak cryptography requests
python scripts/scale_bridge.py
```

---

## 프로젝트 구조

```text
careMeal/
├── main.py                      # FastAPI 백엔드 서버
├── body_metrics.py              # 임피던스 기반 체성분 계산 모듈
├── ingest.py                    # RAG 문서 전처리 및 ChromaDB 구축 스크립트
├── requirements.txt             # Python 의존성 목록
├── docker-compose.yml           # 개발/로컬 Docker Compose 구성 (PostgreSQL + Backend + Frontend)
├── docker-compose.prod.yml      # 프로덕션 배포용 Docker Compose 구성
├── Dockerfile.backend           # 백엔드 컨테이너 이미지 정의
├── Dockerfile.frontend          # 프론트엔드(Nginx) 컨테이너 이미지 정의
├── nginx.conf                   # 프론트엔드 리버스 프록시 설정
├── migrations/                  # DB 마이그레이션 및 초기 레시피 데이터
├── scripts/                     # DB 초기화, PostgreSQL 마이그레이션, 레시피 동기화, BLE 체중계 브릿지
├── data/                        # RAG 학습용 의학 문서 (PDF, HTML)
├── docs/                        # 배포 및 운영 가이드 문서
└── temp/                        # React + Vite + TypeScript 프론트엔드
    └── src/
        ├── components/          # Home, ChatInterface, MealRecord, CustomDiet, Diagnosis, BodyFat, MyPage 등
        ├── contexts/            # ThemeContext (라이트/다크 모드)
        └── services/            # API 클라이언트 (api.ts)
```

---

## 추가 문서

- [Docker Hub 배포 가이드](docs/DOCKER_HUB_DEPLOYMENT.md)
- [코드 업데이트 가이드](docs/CODE_UPDATE_GUIDE.md)
- [배포 모범 사례](docs/DEPLOYMENT_BEST_PRACTICES.md)
- [레시피 관리 가이드](docs/RECIPE_MANAGEMENT.md)
- [레시피 배포 가이드](docs/RECIPE_DEPLOYMENT_GUIDE.md)
- [서버 임포트 가이드](docs/SERVER_IMPORT_GUIDE.md)
