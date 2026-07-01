# API 명세

## Base URL
- Local: `http://localhost:8080/api`
- Production: TBD

## 인증
JWT Bearer Token 방식
```
Authorization: Bearer {token}
```

---

## 회원 API

| Method | URL | 설명 | 인증 |
|--------|-----|------|------|
| POST | /auth/signup | 회원가입 | X |
| POST | /auth/login | 로그인 | X |
| POST | /auth/refresh | 토큰 갱신 | X |
| GET | /users/me | 내 정보 조회 | O |

---

## 여행 일정 API

| Method | URL | 설명 | 인증 |
|--------|-----|------|------|
| GET | /plans | 내 일정 목록 | O |
| POST | /plans | 일정 생성 | O |
| GET | /plans/{id} | 일정 상세 | O |
| PUT | /plans/{id} | 일정 수정 | O |
| DELETE | /plans/{id} | 일정 삭제 | O |

---

## 관광지 API (TourAPI 연동)

| Method | URL | 설명 | 인증 |
|--------|-----|------|------|
| GET | /tours/search | 관광지 검색 | X |
| GET | /tours/{contentId} | 관광지 상세 | X |

---

## 즐겨찾기 API

| Method | URL | 설명 | 인증 |
|--------|-----|------|------|
| GET | /favorites | 즐겨찾기 목록 | O |
| POST | /favorites | 즐겨찾기 추가 | O |
| DELETE | /favorites/{id} | 즐겨찾기 삭제 | O |
