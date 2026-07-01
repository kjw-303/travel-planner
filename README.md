# 🗺️ Travel Planner

공공 API(한국관광공사 TourAPI)를 활용한 여행 일정 플래너 웹 서비스

## 기술 스택

### Frontend
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS

### Backend
- Spring Boot 3.x
- Spring Security (JWT)
- Spring Data JPA
- MariaDB

### External API
- 한국관광공사 TourAPI

### Deployment
- Frontend: Vercel
- Backend: Spring Boot 서버

## 프로젝트 구조

```
travel-planner/
├── frontend/       # Next.js 프론트엔드
├── backend/        # Spring Boot 백엔드
├── docs/           # 프로젝트 문서
└── docker-compose.yml  # 로컬 개발 환경 (MariaDB)
```

## 시작하기

### 사전 요구사항
- Java 17
- Node.js 18+
- Docker (MariaDB 로컬 환경용)

### 로컬 실행

**1. MariaDB 실행**
```bash
docker-compose up -d
```

**2. Backend 실행**
```bash
cd backend
./gradlew bootRun
```

**3. Frontend 실행**
```bash
cd frontend
npm install
npm run dev
```

## 팀원

| 역할 | 이름 |
|------|------|
| Frontend | - |
| Backend | - |

## 문서
- [API 명세](docs/API.md)
- [ERD](docs/ERD.md)
- [컨벤션](docs/Convention.md)
- [요구사항](docs/Requirements.md)
