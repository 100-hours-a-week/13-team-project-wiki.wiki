## 1. 개요

Moyeobab 서비스의 E2E 테스트 대상 기능을 정리한다.

## 2. 핵심 플로우

서비스의 메인 사용자 여정은 다음과 같다:

```
모임 생성 → 초대 코드 공유 → 모임 참여 → 투표 진행 → 결과 조회 → 최종 선택
```

이 플로우에 포함된 기능은 (중요) 표시를 해두었다.

## 3. 테스트 전제 조건

### 3.1 인증 (Auth)

카카오 로그인은 테스트 대상이 아니라 **테스트 수행을 위한 전제 조건**이다. 카카오 인프라의 동작을 검증하는 것이 아니라, 로그인된 상태에서 서비스 기능이 정상 동작하는지를 확인하는 것이 목적이다.

- 테스트 시작 전 setup 단계에서 로그인 수행
- 인증 상태(`storageState`)를 저장하여 전체 테스트에서 재사용
- 로그아웃, 토큰 갱신은 별도 검증하지 않음

## 4. 기능 목록

### 4.1 온보딩 (Onboarding)

| 기능 | API | 비고 |
|------|-----|------|
| 약관 목록 조회 | `GET /api/v1/onboarding/agreements` | 필수 약관 목록 반환 |
| 약관 전문 조회 | `GET /api/v1/onboarding/agreements/{id}` | 약관 상세 내용 |
| 약관 동의 제출 | `POST /api/v1/onboarding/agreements/consent` | 동의 시 ONBOARDING 상태 전환 |
| 취향 선택지 조회 | `GET /api/v1/onboarding/preferences/choices` | 알레르기, 카테고리 선택지 |
| 취향 저장 | `POST /api/v1/onboarding/preferences` | 저장 시 ACTIVE 상태 전환 |

### 4.2 회원 (Member)

| 기능 | API | 비고 |
|------|-----|------|
| 내 정보 조회 | `GET /api/v1/member/me` | 프로필 및 취향 정보 |
| 회원 탈퇴 | `DELETE /api/v1/member/me` | DELETED 상태 전환, 카카오 연결 해제 |

### 4.3 모임 (Meeting)

| 기능 | API | 비고 |
|------|-----|------|
| 모임 생성 | `POST /api/v1/meetings` | **(중요)** inviteCode 반환 |
| 내 모임 목록 조회 | `GET /api/v1/meetings` | 커서 기반 페이지네이션 |
| 모임 상세 조회 | `GET /api/v1/meetings/{meetingId}` | **(중요)** 참여자, 투표 상태 포함 |
| 모임 수정 | `PATCH /api/v1/meetings/{meetingId}` | 호스트만 가능 |
| 모임 삭제 | `DELETE /api/v1/meetings/{meetingId}` | 호스트만 가능, soft delete |

### 4.4 모임 참여 (MeetingParticipate)

| 기능 | API | 비고 |
|------|-----|------|
| 모임 참여 | `POST /api/v1/participate_meetings` | **(중요)** inviteCode로 참여 |
| 모임 탈퇴 | `DELETE /api/v1/meetings/{meetingId}/members/me` | 호스트는 탈퇴 불가 |

### 4.5 투표 (Vote)

| 기능 | API | 비고 |
|------|-----|------|
| 투표 생성 | `POST /api/v1/meetings/{meetingId}/votes` | **(중요)** voteId 반환 |
| 투표 후보 조회 | `GET /api/v1/meetings/{meetingId}/votes/{voteId}/candidates` | **(중요)** AI 추천 식당 목록 |
| 투표 제출 | `POST /api/v1/meetings/{meetingId}/votes/{voteId}/submissions` | **(중요)** LIKE/DISLIKE/NEUTRAL 일괄 제출 |
| 투표 상태 조회 | `GET /api/v1/meetings/{meetingId}/votes/{voteId}/status` | **(중요)** 제출 현황 확인 |
| 투표 결과 조회 | `GET /api/v1/meetings/{meetingId}/votes/{voteId}/results` | **(중요)** Top3 결과 |
| 최종 선택 | `POST /api/v1/meetings/{meetingId}/votes/{voteId}/final-selection` | **(중요)** 호스트가 최종 식당 선택 |
| 최종 선택 조회 | `GET /api/v1/meetings/{meetingId}/final-selection` | **(중요)** 선택된 식당 정보 |

### 4.6 기타

| 기능 | API | 비고 |
|------|-----|------|
| 헬스 체크 | `GET /api/ping` | 서버 상태 확인 |
| CSRF 토큰 발급 | `GET /api/csrf` | 쓰기 API 호출 전 필수 |

## 5. Critical 기능 요약

핵심 플로우(모임 생성 → 초대 → 참여 → 투표 → 결과 → 최종 선택)에 포함된 기능이다. E2E 테스트에서 반드시 검증해야 한다.

| 영역 | 기능 |
|------|------|
| 모임 | 모임 생성, 모임 상세 조회 |
| 참여 | 모임 참여 |
| 투표 | 투표 생성, 후보 조회, 투표 제출, 상태 조회, 결과 조회, 최종 선택, 최종 선택 조회 |

## 6. API-화면 매핑

E2E 테스트는 UI를 통해 API를 호출하므로, 각 기능이 어떤 화면에서 사용되는지 매핑한다.

| 화면 | 관련 API |
|------|----------|
| 약관 동의 | 약관 목록/전문 조회, 약관 동의 제출 |
| 취향 설정 | 취향 선택지 조회, 취향 저장 |
| 홈 (모임 목록) | 내 모임 목록 조회 |
| 모임 생성 | 모임 생성 |
| 모임 상세 | 모임 상세 조회, 투표 상태 조회, 최종 선택 조회 |
| 초대 참여 | 모임 참여 |
| 투표 (스와이프) | 투표 후보 조회, 투표 제출 |
| 투표 결과 | 투표 결과 조회, 최종 선택 |
| 마이페이지 | 내 정보 조회, 회원 탈퇴 |