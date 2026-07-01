# ERD

## 테이블 구조

### users (회원)
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | BIGINT PK | 회원 ID |
| email | VARCHAR(100) | 이메일 (unique) |
| password | VARCHAR(255) | 비밀번호 (암호화) |
| nickname | VARCHAR(50) | 닉네임 |
| created_at | DATETIME | 가입일 |

### travel_plan (여행 일정)
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | BIGINT PK | 일정 ID |
| user_id | BIGINT FK | 회원 ID |
| title | VARCHAR(200) | 일정 제목 |
| start_date | DATE | 시작일 |
| end_date | DATE | 종료일 |
| created_at | DATETIME | 생성일 |

### plan_item (일정 항목)
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | BIGINT PK | 항목 ID |
| plan_id | BIGINT FK | 일정 ID |
| content_id | VARCHAR(50) | TourAPI 관광지 ID |
| title | VARCHAR(200) | 관광지명 |
| visit_date | DATE | 방문일 |
| order_num | INT | 순서 |

### favorite (즐겨찾기)
| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | BIGINT PK | 즐겨찾기 ID |
| user_id | BIGINT FK | 회원 ID |
| content_id | VARCHAR(50) | TourAPI 관광지 ID |
| title | VARCHAR(200) | 관광지명 |
| created_at | DATETIME | 추가일 |

## 관계
- users 1 : N travel_plan
- travel_plan 1 : N plan_item
- users 1 : N favorite
