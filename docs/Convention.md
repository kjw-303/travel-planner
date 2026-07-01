# 컨벤션

## 브랜치 전략

```
main        ← 배포 브랜치
develop     ← 개발 통합 브랜치
feat/xxx    ← 기능 개발
fix/xxx     ← 버그 수정
hotfix/xxx  ← 긴급 수정
```

### 브랜치 규칙
- `main`에 직접 push 금지
- `develop` → PR → 코드 리뷰 후 merge

---

## 커밋 메시지

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅 (기능 변경 없음)
refactor: 코드 리팩토링
test: 테스트 코드
chore: 빌드/설정 변경
```

### 예시
```
feat: 여행 일정 생성 API 추가
fix: 로그인 토큰 만료 오류 수정
docs: API 명세 업데이트
```

---

## 코드 컨벤션

### Frontend (Next.js)
- 컴포넌트: PascalCase (`TravelCard.tsx`)
- 훅: camelCase (`useTravelPlan.ts`)
- 상수: UPPER_SNAKE_CASE

### Backend (Spring Boot)
- 클래스: PascalCase
- 메서드/변수: camelCase
- 상수: UPPER_SNAKE_CASE
- DB 컬럼: snake_case

---

## PR 규칙
- PR 제목: 커밋 메시지 규칙 동일하게
- PR 본문: 변경 사항, 테스트 방법 작성
- 최소 1명 리뷰 후 merge
