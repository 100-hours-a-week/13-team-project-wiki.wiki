# 2단계: CI(지속적 통합) 파이프라인 구축 설계

## CI 도구 비교분석

---

코드 통합 과정에서 발생하는 **빌드 실패 및 병합 오류를 근본적으로 해결**하기 위해 **'피드백 루프의 속도'를 중요한 전제 조건으로 설정**했습니다. 피드백 루프란 개발자가 코드를 푸시한 시점부터 그 결과를 확인하기까지의 '대기 시간'을 의미하며, 이 시간이 짧을수록 개발자의 작업 맥락(Context)이 온전히 보존되어 오류 수정 비용이 획기적으로 낮아집니다.

나아가 피드백 속도의 향상은 코드 통합 빈도를 높이는 트리거가 되고, 통합 빈도가 높아질수록 한 번에 발생하는 오류의 파급 범위와 크기는 작아져 해결 난이도가 낮아지는 선순환을 만듭니다. 특히 Spring Boot처럼 빌드 부하가 큰 환경에서는 이 루프를 5~10분 이내로 단축하는 것이 의존성 충돌과 기능 병합 오류를 기술적으로 제어하기 위한 필수 전제 조건입니다.

**현대의 주요 CI 도구들은 캐싱 기능을 통해 이 속도 조건을 충족**할 수 있으므로(CI 도구 자체가 속도에 미치는 영향은 제한적), 실제 도구 선정의 핵심 기준은 다음과 같습니다.

**1순위: 플랫폼 연동** - 사용 중인 플랫폼과의 네이티브 통합 여부
**2순위: 설정 편의성** - 빠른 구축과 낮은 유지보수 부담

해당 순위를 고려한 이유는 플랫폼 연동과 설정 편의성이 피드백 루프의 속도와 가장 연관이 있다고 판단했기 때문입니다.

## 평가 기준 정의

**플랫폼 연동**

| 등급 | 정의 |
| --- | --- |
| (상) | 네이티브 통합, 파일 추가만으로 동작 |
| (중) | 별도 서비스 가입 후 OAuth 연동 (클릭 몇 번) |
| (하) | 웹훅 + 플러그인 수동 설정, 또는 미러링/사용 불가 |

**설정 편의성**

| 등급 | 정의 |
| --- | --- |
| (상) | YAML 파일 추가만으로 동작 |
| (하) | 서버 구축, 플러그인 설치 및 관리 필요 |

---

아래는 사용하는 공유 저장소 플랫폼에 따라 평가를 작성한 내용입니다.

## GitHub 사용 시

| 도구 | 플랫폼 연동 | 설정 편의성 |
| --- | --- | --- |
| GitHub Actions | (상) 네이티브 통합, 파일 추가만으로 PR 트리거 자동 연결 | (상) YAML 파일 추가만으로 동작 |
| CircleCI | (중) 별도 가입 후 OAuth 연동, 클릭 몇 번으로 완료 | (상) YAML 파일 추가만으로 동작 |
| GitLab CI | (하) GitHub 저장소를 GitLab으로 미러링해야 사용 가능 | (상) YAML 파일 추가만으로 동작 |
| Jenkins | (하) 서버에 플러그인 설치 후 웹훅 URL 수동 등록 필요 | (하) 서버 구축, 플러그인 설치 및 관리 필요 |

---

## GitLab 사용 시

| 도구 | 플랫폼 연동 | 설정 편의성 |
| --- | --- | --- |
| GitLab CI | (상) 네이티브 통합, 파일 추가만으로 MR 트리거 자동 연결 | (상) YAML 파일 추가만으로 동작 |
| CircleCI | (중) 별도 가입 후 OAuth 연동, 클릭 몇 번으로 완료 | (상) YAML 파일 추가만으로 동작 |
| Jenkins | (하) 서버에 플러그인 설치 후 웹훅 URL 수동 등록 필요 | (하) 서버 구축, 플러그인 설치 및 관리 필요 |
| GitHub Actions | (하) GitLab 저장소 직접 지원하지 않음 | - |

---

## Bitbucket 사용 시

| 도구 | 플랫폼 연동 | 설정 편의성 |
| --- | --- | --- |
| Bitbucket Pipelines | (상) 네이티브 통합, 파일 추가만으로 PR 트리거 자동 연결 | (상) YAML 파일 추가만으로 동작 |
| CircleCI | (중) 별도 가입 후 OAuth 연동, 클릭 몇 번으로 완료 | (상) YAML 파일 추가만으로 동작 |
| Jenkins | (하) 서버에 플러그인 설치 후 웹훅 URL 수동 등록 필요 | (하) 서버 구축, 플러그인 설치 및 관리 필요 |
| GitHub Actions | (하) GitLab 저장소 직접 지원하지 않음 | - |

---

## 플랫폼 미정 시

| 도구 | 플랫폼 연동 | 설정 편의성 |
| --- | --- | --- |
| CircleCI | (중) GitHub, GitLab, Bitbucket 모두 OAuth 연동 지원 | (상) YAML 파일 추가만으로 동작 |
| Jenkins | (하) 어떤 플랫폼이든 웹훅 + 플러그인 수동 설정 필요 | (하) 서버 구축, 플러그인 설치 및 관리 필요 |

---

### 현재 GitHub를 사용하고 있으므로, 플랫폼 연동 (상)과 설정 편의성 (상)을 모두 충족하는 **GitHub Actions**를 CI 도구로 선택했습니다.

# CI 도입 효과

---

## 코드 통합 문제 해결 관점

### 1. 빌드 실패 조기 감지

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 발견 시점 | 다른 개발자가 pull 받고 빌드할 때 | PR 생성 즉시 |
| 영향 범위 | 팀 전체 작업 중단 | PR 작성자만 수정 |
| 해결 시간 | 누가 깨뜨렸는지 추적 필요 | 원인 커밋 명확 |

**구체적 효과:**

- 컴파일 에러가 develop 브랜치에 유입되지 않음
- "내 로컬에서는 되는데" 문제 방지
- 빌드 깨진 상태로 팀이 작업하는 시간 제거

---

### 2. 의존성 충돌 방지

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 라이브러리 버전 충돌 | 배포 시점에 발견 | PR 단계에서 차단 |
| 환경 차이 문제 | 개발자 로컬 환경마다 다름 | 일관된 빌드 환경에서 검증 |
| Java 버전 호환성 | 운영 서버에서 장애 발생 후 인지 | Matrix 빌드로 다중 버전 사전 검증 |

**구체적 효과:**

- Gradle/Maven 의존성 변경 시 즉시 호환성 확인
- 새 라이브러리 추가가 기존 코드를 깨뜨리는지 자동 검증
- 운영 환경과 동일한 조건에서 빌드 테스트

---

### 3. 기능 병합 오류 검출

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 머지 충돌 | 머지 후 수동 테스트로 발견 | PR 브랜치 + 대상 브랜치 통합 상태에서 자동 테스트 |
| 기능 간섭 | QA 단계 또는 운영에서 발견 | 통합 테스트로 PR 단계에서 감지 |
| 리그레션 | 기존 기능 깨진 줄 모르고 배포 | 회귀 테스트 자동 실행 |

**구체적 효과:**

- A 기능 PR과 B 기능 PR이 각각 통과해도, 합쳤을 때 문제 발생 가능 → develop 브랜치 CI로 이중 검증
- 기존에 잘 되던 음식점 검색이 새 기능 추가로 깨지는 것 방지

---

## 테스트 자동화 관점

### 4. 수동 검증 제거

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 테스트 실행 | 개발자가 기억나면 실행 | 모든 PR에 강제 실행 |
| 테스트 범위 | 변경한 부분만 대충 확인 | 전체 테스트 스위트 실행 |
| 테스트 누락 | 바쁘면 생략 | 생략 불가능 (머지 차단) |

**구체적 효과:**

- "테스트 돌려봤어?" 질문 불필요
- 코드 리뷰 시 기능 동작 여부는 CI가 보장, 리뷰어는 설계/로직에 집중

---

### 5. 빠른 피드백 루프

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 피드백 시점 | QA 단계 (며칠 후) | PR 생성 후 수 분 내 |
| 버그 수정 비용 | 컨텍스트 잃어버린 상태에서 수정 | 방금 작성한 코드라 즉시 수정 |
| 반복 속도 | 느림 | 빠름 |

**구체적 효과:**

- 버그를 만든 직후 발견 → 수정 비용 최소화
- 개발자가 다른 작업으로 넘어가기 전에 문제 해결

---

## 품질 관리 관점

### 6. 코드 품질 기준 강제

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 코딩 컨벤션 | 리뷰어가 일일이 지적 | Checkstyle 자동 검사 |
| 테스트 커버리지 | 측정 안 함 | 커버리지 임계값 미달 시 머지 차단 |

**구체적 효과:**

- "이 변수명 컨벤션 안 맞아요" 같은 반복 피드백 제거
- 코드 리뷰에서 스타일 지적 대신 비즈니스 로직 논의에 집중
- 커버리지 70% 미만이면 머지 불가 같은 품질 게이트 설정 가능

---

### 7. 품질 트렌드 가시화

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 기술 부채 | 느낌으로 "코드가 더러워졌다" | 수치로 품질 변화 추적 |
| 테스트 건강 상태 | 모름 | Flaky 테스트, 느린 테스트 식별 |
| 개선 근거 | 없음 | 데이터 기반 의사결정 |

**구체적 효과:**

- "이번 스프린트에서 커버리지 65% → 72%로 개선" 같은 객관적 지표
- 기술 부채 해결 우선순위 판단 근거

---

## 팀 협업 관점

### 8. 코드 리뷰 효율화

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| 리뷰어 부담 | 빌드 되는지, 테스트 통과하는지 직접 확인 | CI가 보장, 로직만 검토 |
| 리뷰 속도 | 체크아웃 받아서 실행해봐야 함 | PR 페이지에서 바로 리뷰 |
| 머지 기준 | 사람마다 다름 | CI 통과 = 머지 가능 (객관적 기준) |

**구체적 효과:**

- 리뷰어가 코드 내려받아서 테스트 돌려볼 필요 없음
- "이거 테스트 통과해?" 질문 대신 CI 상태만 확인

---

### 9. 안정적인 메인 브랜치 유지

| 항목 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| develop/main 상태 | 누군가 실수하면 깨짐 | 항상 빌드/테스트 통과 상태 |
| 새 팀원 온보딩 | "지금 develop 좀 깨져있어요" | 언제든 클론 받아서 바로 시작 |
| 핫픽스 대응 | 깨진 코드 위에서 작업 불가 | 안정된 베이스에서 즉시 분기 |

**구체적 효과:**

- "develop 브랜치 pull 받았는데 빌드가 안 돼요" 상황 제거
- 긴급 수정 필요할 때 항상 배포 가능한 상태 유지

---

# CI 파이프라인 구체화

---

## 브랜치 전략 연계 CI 정책

```mermaid
flowchart TD
    subgraph feature["feature/* (기능 개발)"]
        A[코드 작성] --> B[git push]
    end

    subgraph pr_develop["PR → develop"]
        B --> C{PR 존재?}
        C -->|No| D[Create Pull Request]
        C -->|Yes| E[PR 업데이트]
        D --> F[🔄 CI 작동]
        E --> F
        F --> G{CI 결과}
        G -->|실패| H[❌ 머지 차단]
        H --> A
        G -->|성공| I[✅ 리뷰 대기]
        I --> J[코드 리뷰 승인]
        J --> K[Merge to develop]
    end

    subgraph pr_main["PR → main"]
        K --> L[Create Pull Request]
        L --> M[🔄 CI 작동]
        M --> N{CI 결과}
        N -->|실패| O[❌ 머지 차단]
        N -->|성공| P[✅ 리뷰 대기]
        P --> Q[코드 리뷰 승인]
        Q --> R[Merge to main]
    end

    subgraph main_branch["main (배포용)"]
        R --> S[🚀 배포 가능 상태]
    end

    style F fill:#4CAF50,color:#fff
    style M fill:#4CAF50,color:#fff
    style H fill:#f44336,color:#fff
    style O fill:#f44336,color:#fff
    style S fill:#2196F3,color:#fff
```

여러 개발자가 동시에 작업해도 코드 통합 문제는 PR 생성/업데이트 시 CI 검증으로 해결할 수 있습니다. 

단, Branch Protection 설정을 통해 검증 통과 전 머지를 차단해야 합니다. 

Push 트리거는 PR 검증과 중복되어 피드백 속도와 리소스 효율을 저하시키므로 제외했습니다.

### 트리거 정책

| 이벤트 | 대상 브랜치 | CI 실행 범위 | 목적 |
| --- | --- | --- | --- |
| **PR 생성/업데이트** | → develop | Stage 1: Lint (ESLint, Checkstyle) → 빠른 스타일 검사
Stage 2: Build → 컴파일
Stage 3: Analysis (SpotBugs) → 바이트코드 분석
Stage 4: Test → 단위테스트 + 통합테스트 + 커버리지
Stage 5: Artifact → 산출물 저장 | 통합 전 검증 |
| **PR 생성/업데이트** | → main | Stage 1: Lint (ESLint, Checkstyle) → 빠른 스타일 검사
Stage 2: Build → 컴파일
Stage 3: Analysis (SpotBugs) → 바이트코드 분석
Stage 4: Test → 단위테스트 + 통합테스트 + 커버리지
Stage 5: E2E Test → 전체 시스템 검증 (FE 레포 한정)
Stage 6: Artifact → 산출물 저장 | 배포 전 최종 검증 |
| **Merge** | develop | 전체 | 머지된 코드 이중 검증 |
| **Merge** | main | 전체 | 배포 가능 상태 확인 |
| **Push** | feature/* | 빌드만 | 빠른 피드백 (생략 가능) |

## Branch Protection 설정

| 조건 | 설정 |
| --- | --- |
| CI 통과 필수 | 활성화 |
| 코드 리뷰 승인 | 최소 1명 |
| 브랜치 최신 상태 | 대상 브랜치와 동기화 필수 |
| 직접 Push 금지 | develop, main 브랜치 |

| 설정 항목 | 하위 옵션 | 활성화 | 설명 |
| --- | --- | --- | --- |
| **Branch name pattern** | - | `develop`,`main` | 보호할 브랜치 이름 |
| **Require a pull request before merging** | - | ✅ | PR 없이 직접 push 금지 |
|  | Require approvals | ✅ (1명) | 최소 1명 코드 리뷰 승인 필요 |
|  | Dismiss stale pull request approvals when new commits are pushed | ✅ | 새 커밋 시 기존 승인 무효화 |
| **Require status checks to pass before merging** | - | ✅ | CI 통과해야 머지 가능 |
|  | Require branches to be up to date before merging | ✅ | 대상 브랜치 최신 상태 강제 |
|  | Status checks (검색해서 추가) | ✅ | `build`, `test` 등 CI job 선택 |
| **Do not allow bypassing the above settings** | - | ✅ | 관리자도 규칙 우회 불가 |

### 비활성화 유지 항목

| 설정 항목 | 활성화 | 이유 |
| --- | --- | --- |
| Allow force pushes | ❌ | 히스토리 변조 방지 |
| Allow deletions | ❌ | 브랜치 삭제 방지 |

### 브랜치별 적용

| 브랜치 | 규칙 생성 | 비고 |
| --- | --- | --- |
| `develop` | ✅ | 통합 브랜치 보호 |
| `main` | ✅ | 배포 브랜치 보호 |
| `feature/*` | ❌ | 개인 작업 브랜치, 보호 불필요 |

---

## PR 생성/업데이트 시 CI의 단계별 내용

### 트리거 조건

- PR 생성 시
- PR 업데이트 시 (새 커밋 푸시)

---

### Stage 1: Lint (코드 스타일 검사)

### 목적

빠른 피드백을 위해 코드 스타일 오류를 가장 먼저 검출합니다.

### 작업 내용

**Backend (Spring Boot)**

| 작업 | 도구 | 검사 내용 | 실패 시 의미 |
| --- | --- | --- | --- |
| 코드 스타일 | Checkstyle | 네이밍 규칙, 포맷팅, 코딩 컨벤션 | 스타일 가이드 위반 |

**Frontend (React + Vite + TS)**

| 작업 | 도구 | 검사 내용 | 실패 시 의미 |
| --- | --- | --- | --- |
| 코드 스타일 + 버그 | ESLint | 문법 오류, React 규칙, 접근성(a11y) | 코드 품질 위반 |

### 산출물

- Checkstyle 리포트
- ESLint 리포트

---

## Stage 2: Build (빌드 단계)

### 목적

코드가 정상적으로 컴파일되고, 의존성이 충돌 없이 해결되는지 검증하기 위함입니다.

### 작업 내용

| 작업 | 설명 | 실패 시 의미 |
| --- | --- | --- |
| 의존성 캐시 복원 | Gradle, npm 캐시로 빌드 속도 향상 | - |
| Backend 컴파일 | `./gradlew compileJava compileTestJava` | 문법 오류, import 누락, 의존성 충돌 |
| Frontend 빌드 | `npm run build` | TypeScript 오류, import 누락, 빌드 실패 |

### 산출물

- 컴파일된 클래스 파일
- Frontend 빌드 결과물

---

## Stage 3: Static Analysis (SpotBugs)

### 목적

바이트코드 기반 잠재적 버그를 사전에 탐지하기 위함입니다.

## 2) CI 실패 기준으로 정한 SpotBugs 항목

## (1) 실행 중 바로 터질 수 있는 문제(Runtime Safety)

- 예시:
    - null을 잘못 다뤄서 NPE가 날 수 있는 코드
    - 파일/DB 연결 등을 열어놓고 닫지 않는 코드(리소스 누수)
- 정책:
    - SpotBugs가 “심각도 높음(High)”로 표시하면, **빌드를 바로 실패 처리**합니다.
- 이유:
    - 이런 문제는 실제 서비스에서 터지면 바로 장애로 이어지기 쉽기 때문에,
        
        “나중에 고치자”가 아니라 **“애초에 서버에 못 올라가게 막는다”**는 쪽에 무게를 둡니다.
        

## (2) 동시성 문제(Concurrency)

- 예시:
    - 여러 스레드가 같은 변수를 엉겹결에 같이 수정하는 코드
    - 적절한 락/동기화 없이 공유 데이터를 쓰는 코드
- 정책:
    - 마찬가지로 SpotBugs가 “심각도 높음(High)”로 표시하면 **빌드 실패**입니다.
- 이유:
    - 동시성 버그는 재현도 어렵고, 한 번 터지면 원인 찾는 데 시간이 아주 많이 듭니다.
    - 그래서 “나중에 장애 나면 고치자”가 아니라, **“CI 단계에서 일단 의심되는 건 다 막고 보고 보자”**는 쪽으로 설계합니다.

## (3) 비효율 코드(Efficiency)

- 예시:
    - 불필요하게 매번 새 객체를 만드는 코드
    - 스트림/컬렉션을 비효율적으로 사용하는 코드
- 정책(예시):
    - 심각도가 **중간(Medium) 이상인 항목이 많아지면** 빌드를 실패시킵니다.
    - 개수가 적으면 리포트만 남기고, 코드 리뷰에서 같이 보면서 점진적으로 개선합니다.
- 이유:
    - 성능 관련 문제는 당장 장애는 아니지만, 쌓이면
        
        서버 비용 증가, 응답 시간 악화 같은 **‘서서히 오는 병’**이 됩니다.
        
    - 다만, 너무 예민하게 막으면 빌드가 자꾸 깨져서 개발 속도가 떨어지므로
        
        “심각한 건 막고, 나머지는 리포트로 관리하며 점점 줄여 나간다” 쪽으로 균형을 잡습니다.
        
    
    ### 언급된 SpotBugs 3가지 항목이 CI실패 기준으로 결정한이유
    
    SpotBugs가 제공하는 많은 규칙 중에서도, “실제 장애로 직결되거나(안전성·동시성), 성능·비용을 장기적으로 악화시키는 경고”만 골라 CI의 Quality Gate로 사용합니다. 나머지 카테고리는 코드 리뷰나 별도 품질 활동으로도 충분히 관리 가능하고, 모두를 CI 실패 조건으로 삼으면 피드백 속도가 느려지거나 알림 피로(alert fatigue)만 늘어날 위험이 있기 때문에 핵심적인 항목들로 선택을 하였습니다.
    

---

## Stage 4: Test (테스트 단계)

### 목적

기능이 의도대로 동작하는지, 기존 기능이 깨지지 않았는지 검증하기 위함입니다.

### 작업 내용

| 작업 | 설명 | 실패 시 의미 |
| --- | --- | --- |
| 전체 테스트 실행 | Backend: `./gradlew test`, Frontend: `npm run test` | 개별 메서드/클래스/컴포넌트 로직 오류 |
| 커버리지 측정 | Backend: JaCoCo, Frontend: Vitest Coverage | - |
| 커버리지 검증 | 최소 커버리지 임계값 확인 | 테스트 부족 |

### 전체 테스트 상세

| 환경 | 단위 테스트 | Mock | 통합 테스트 |
| --- | --- | --- | --- |
| Spring Boot | JUnit 5 + AssertJ | Mockito | @SpringBootTest + H2 |
| React + Vite + TS | Vitest + React Testing Library | MSW | Vitest + React Testing Library |

### Vitest 사용 이유

- Vite 네이티브 통합으로 별도 설정 최소화
- Jest 호환 API로 학습 비용 낮음
- TypeScript 기본 지원
- 빠른 실행 속도 (HMR 활용)

### JaCoCo 사용 이유

- Spring Boot 공식 지원 및 Gradle 플러그인 기본 제공
- 별도 설치 없이 `build.gradle` 설정만으로 사용 가능
- HTML 리포트로 라인별 커버리지 시각화 제공

### E2E 테스트 (main 브랜치 PR 한정)

| 작업 | 도구 | 설명 | 실패 시 의미 |
| --- | --- | --- | --- |
| E2E 테스트 실행 | playwright | 전체 시스템 검증 (UI → API → DB) | 시스템 통합 오류 |

playwright을 사용한 이유: 빠른 실행 속도로 E2E 테스트 시간 최소화, 병렬 실행 기본 지원, 크로스 브라우저 테스트 지원의 장점이 있음

적용 조건: FE 레포의 main 브랜치 PR 생성/업데이트 시 실행

이유:

- E2E 테스트는 브라우저 기반으로 UI → API → DB 전체 흐름을 검증하므로
FE 레포에서 실행하는 것이 자연스러움
- 실행 시간이 길어(10~30분) 모든 PR에 적용 시 CI 피드백 속도가 저하됨
- 배포 전 최종 검증 단계인 main PR에서만 실행하여
개발 생산성과 품질 검증의 균형을 유지함

### 산출물

- JUnit 테스트 결과 XML
- Vitest 테스트 결과
- JaCoCo 커버리지 리포트 (Backend)
- Vitest Coverage 리포트 (Frontend)
- E2E 테스트 결과 (main PR 시)

---

---

## Stage 5: Artifact (산출물 저장 단계)

### 목적

빌드 및 검증 결과물 보관, 리뷰어 확인 및 추후 디버깅 용도로 사용하기 위함입니다.

### 저장소: GitHub Actions Artifact

| 선택 이유 | 설명 |
| --- | --- |
| 설정 간편 | 별도 외부 저장소 연동 불필요 |
| GitHub 통합 | PR 페이지에서 바로 다운로드 가능 |
| 비용 | Public 레포 무료 |

### 작업 내용

| 작업 | 설명 |
| --- | --- |
| 테스트 리포트 업로드 | JUnit XML, Vitest 결과 |
| 커버리지 리포트 업로드 | JaCoCo HTML, Vitest Coverage |
| 정적 분석 리포트 업로드 | Checkstyle, SpotBugs, ESLint 결과 |

### 보관 정책

| 항목 | 설정값 |
| --- | --- |
| 보관 기간 | 14일 |
- 버전 주기(2주) 내 빌드 이력 보관으로 디버깅 충분
- PR 머지 후 2주 이후 리포트 참조 빈도 낮음

### 산출물

- 테스트 결과 리포트
- 커버리지 리포트
- 정적 분석 리포트

---

### GitHub Actions CI 설정 명세

### 파일 위치

`.github/workflows/ci.yml`

---

### 1. 트리거 설정

```yaml
name: CI Pipeline

on:
  pull_request:
    branches: [ main, develop ]
    types: [ opened, synchronize, reopened ]

```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| 트리거 이벤트 | `pull_request` | PR 관련 이벤트에서만 실행 |
| 대상 브랜치 | `main`, `develop` | 해당 브랜치로의 PR만 CI 실행 |
| 트리거 타입 | `opened`, `synchronize`, `reopened` | PR 생성, 커밋 푸시, 재오픈 시 실행 |

---

### 2. 환경 설정

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| 실행 환경 | `ubuntu-latest` | GitHub 제공 최신 Ubuntu 러너 |
| JDK 버전 | `17` | Spring Boot 3.x 호환 |
| JDK 배포판 | `temurin` | Eclipse Temurin (무료, 안정적) |

---

### 3. Build 단계

```yaml
      - name: Cache Gradle
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      - name: Package
        run: ./gradlew bootJar --no-daemon
```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| 캐시 경로 | `~/.gradle/caches`, `~/.gradle/wrapper` | Gradle 의존성 및 래퍼 캐시 |
| 캐시 키 | `gradle-${{ hashFiles(...) }}` | build.gradle 변경 시 캐시 갱신 |
| 컴파일 명령 | `compileJava compileTestJava` | 소스 및 테스트 코드 컴파일 |

---

### 4. Test 단계

```yaml
      - name: Test
        run: ./gradlew test

      - name: Verify Coverage
        run: ./gradlew jacocoTestCoverageVerification
```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| 테스트 명령 | `./gradlew test` | 전체 단위 테스트 실행 |
| 커버리지 검증 | `jacocoTestCoverageVerification` | 임계값 미달 시 빌드 실패 |

**build.gradle 커버리지 설정**

```groovy
jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = 0.70  // 70% 이상
            }
        }
    }
}
```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| 최소 커버리지 | `0.70` (70%) | 미달 시 CI 실패 |

---

### 5. Static Analysis 단계

```yaml
      - name: Checkstyle
        run: ./gradlew checkstyleMain checkstyleTest

```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| 검사 대상 | `checkstyleMain`, `checkstyleTest` | 소스 및 테스트 코드 스타일 검사 |
| 실패 조건 | 규칙 위반 시 | 빌드 실패 처리 |

**build.gradle Checkstyle 설정**

```groovy
checkstyle {
    toolVersion = '10.12.0'
    configFile = file("${rootDir}/config/checkstyle/checkstyle.xml")
    maxWarnings = 0  // 경고도 허용 안 함
}

```

| 항목 | 설정값 | 설명 |
| --- | --- | --- |
| Checkstyle 버전 | `10.12.0` | 사용할 Checkstyle 버전 |
| 설정 파일 | `config/checkstyle/checkstyle.xml` | 코딩 컨벤션 규칙 정의 |
| 최대 경고 | `0` | 경고 발생 시에도 실패 처리 |

---

### 6. Artifact 단계

```yaml
      - name: Upload Test Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test/
          retention-days: 

      - name: Upload Coverage Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: build/reports/jacoco/test/html/
          retention-days: 

      - name: Upload Checkstyle Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: checkstyle-report
          path: build/reports/checkstyle/
          retention-days: 30

```

## Backend SpringBoog CI

```yaml
name: BE PR CI Pipeline

on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17 (with Gradle cache)
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"
          cache: gradle

      - name: Lint & static analysis
        run: ./gradlew checkstyleMain checkstyleTest --no-daemon

      - name: Package
        run: ./gradlew bootJar --no-daemon

      - name: Static analysis (SpotBugs)
        run: ./gradlew spotbugsMain spotbugsTest --no-daemon

      - name: Run tests
        run: ./gradlew test --no-daemon

      - name: Verify coverage
        run: ./gradlew jacocoTestCoverageVerification --no-daemon

      - name: Upload test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: build/reports/tests/test/
          retention-days: 14

      - name: Upload coverage reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report-${{ github.sha }}
          path: build/reports/jacoco/
          retention-days: 14

      - name: Upload build artifact (jar)
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: app-jar-${{ github.sha }}
          path: build/libs/*.jar
          retention-days: 14

      - name: Upload build artifact (jar) - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: artifact-jar-latest
          path: build/libs/*.jar
          retention-days: 14
```

## Frontend CI Dev

```yaml
name: FE DEV PR CI Pipeline

on:
  pull_request:
    branches: [develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Build
        run: npm run build

      - name: Unit tests
        run: npm test --if-present

      - name: Upload lint/test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: |
            coverage/**
            test-results/**
            reports/**
            junit.xml
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

      - name: Upload build artifact - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-latest
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

```

## Frontend CI Main

```yaml
name: FE MAIN PR CI Pipeline

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Build
        run: npm run build

      - name: Unit tests
        run: npm test --if-present

      - name: Install Playwright Browsers
        run: npx playwright install --with-deps chromium

      - name: Start server
        run: |
          npm run start &
          npx wait-on http://localhost:3000 --timeout 60000
        env:
          NODE_ENV: production

      - name: Run E2E tests
        run: npm run test:e2e --if-present

      - name: Upload lint/test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: |
            coverage/**
            test-results/**
            reports/**
            junit.xml
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

      - name: Upload build artifact - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-latest
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14
```

## AI FastAPI CI

```yaml
name: AI PR CI Pipeline

on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint (ruff)
        run: ruff check .

      - name: Format check (ruff)
        run: ruff format --check .

      - name: Type check (mypy)
        run: mypy . --ignore-missing-imports

      - name: Build artifact (wheel) - sha
        if: success()
        run: |
          python -m pip install build
          python -m build

      - name: Run tests (pytest + coverage)
        run: |
          pytest -q --maxfail=1 --disable-warnings \
            --junitxml=pytest.xml \
            --cov=ai-app \
            --cov-report=term-missing \
            --cov-report=xml:coverage.xml \
            --cov-report=html:htmlcov

      - name: Upload reports (tests/coverage)
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ai-ci-reports-${{ github.sha }}
          path: |
            pytest.xml
            htmlcov/**
            coverage.xml
            reports/**
            test-results/**
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact (wheel/sdist) - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: python-dist-${{ github.sha }}
          path: dist/**
          retention-days: 14

      - name: Upload build artifact (wheel/sdist) - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: python-dist-latest
          path: dist/**
          retention-days: 14

```
<h2>Backend SpringBoot CI</h2>
<pre><code class="language-yaml">name: BE PR CI Pipeline

on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17 (with Gradle cache)
        uses: actions/setup-java@v4
        with:
          java-version: &quot;17&quot;
          distribution: &quot;temurin&quot;
          cache: gradle

      - name: Lint &amp; static analysis
        run: ./gradlew checkstyleMain checkstyleTest --no-daemon

      - name: Package
        run: ./gradlew bootJar --no-daemon

      - name: Static analysis (SpotBugs)
        run: ./gradlew spotbugsMain spotbugsTest --no-daemon

      - name: Run tests
        run: ./gradlew test --no-daemon

      - name: Verify coverage
        run: ./gradlew jacocoTestCoverageVerification --no-daemon

      - name: Upload test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: build/reports/tests/test/
          retention-days: 14

      - name: Upload coverage reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report-${{ github.sha }}
          path: build/reports/jacoco/
          retention-days: 14

      - name: Upload build artifact (jar)
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: app-jar-${{ github.sha }}
          path: build/libs/*.jar
          retention-days: 14

      - name: Upload build artifact (jar) - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: artifact-jar-latest
          path: build/libs/*.jar
          retention-days: 14
</code></pre>
<h2>Frontend CI Dev</h2>
<pre><code class="language-yaml">name: FE DEV PR CI Pipeline

on:
  pull_request:
    branches: [develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: &quot;20&quot;
          cache: &quot;npm&quot;

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Build
        run: npm run build

      - name: Unit tests
        run: npm test --if-present

      - name: Upload lint/test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: |
            coverage/**
            test-results/**
            reports/**
            junit.xml
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

      - name: Upload build artifact - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-latest
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

</code></pre>
<h2>Frontend CI Main</h2>
<pre><code class="language-yaml">name: FE MAIN PR CI Pipeline

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: &quot;20&quot;
          cache: &quot;npm&quot;

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Build
        run: npm run build

      - name: Unit tests
        run: npm test --if-present

      - name: Install Playwright Browsers
        run: npx playwright install --with-deps chromium

      - name: Start server
        run: |
          npm run start &amp;
          npx wait-on &lt;http://localhost:3000&gt; --timeout 60000
        env:
          NODE_ENV: production

      - name: Run E2E tests
        run: npm run test:e2e --if-present

      - name: Upload lint/test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-report-${{ github.sha }}
          path: |
            coverage/**
            test-results/**
            reports/**
            junit.xml
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14

      - name: Upload build artifact - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: build-latest
          path: |
            public/**
            package.json
            package-lock.json
          retention-days: 14
</code></pre>
<h2>AI FastAPI CI</h2>
<pre><code class="language-yaml">name: AI PR CI Pipeline

on:
  pull_request:
    branches: [main, develop]
    types: [opened, synchronize, reopened]

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: &quot;3.11&quot;
          cache: &quot;pip&quot;

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint (ruff)
        run: ruff check .

      - name: Format check (ruff)
        run: ruff format --check .

      - name: Type check (mypy)
        run: mypy . --ignore-missing-imports

      - name: Build artifact (wheel) - sha
        if: success()
        run: |
          python -m pip install build
          python -m build

      - name: Run tests (pytest + coverage)
        run: |
          pytest -q --maxfail=1 --disable-warnings \\
            --junitxml=pytest.xml \\
            --cov=ai-app \\
            --cov-report=term-missing \\
            --cov-report=xml:coverage.xml \\
            --cov-report=html:htmlcov

      - name: Upload reports (tests/coverage)
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ai-ci-reports-${{ github.sha }}
          path: |
            pytest.xml
            htmlcov/**
            coverage.xml
            reports/**
            test-results/**
          if-no-files-found: ignore
          retention-days: 14

      - name: Upload build artifact (wheel/sdist) - sha
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: python-dist-${{ github.sha }}
          path: dist/**
          retention-days: 14

      - name: Upload build artifact (wheel/sdist) - latest
        if: success()
        uses: actions/upload-artifact@v4
        with:
          name: python-dist-latest
          path: dist/**
          retention-days: 14

</code></pre>
<!-- notionvc: 58fd12dc-caac-4f69-9f3c-d80a5e1de1f4 -->