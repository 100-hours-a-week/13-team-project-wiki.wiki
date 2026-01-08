# 맛침반 Cloud Wiki

### [서비스 바로가기](https://example.com)

[Cloud 관련 문서/레포](https://github.com/100-hours-a-week/13-team-project-cloud)

## 단계별 확장 로드맵

### 1단계: 수작업 배포 기반 정리

#### 1. 수작업 배포 아키텍처 다이어그램

![step1 시스템 구성도](https://raw.githubusercontent.com/wiki/100-hours-a-week/13-team-project-wiki/.github/cloud/images/step1_architecture.png)

---

#### 2. 배포 절차 설명서

##### 2.1 상세 배포 절차

| 단계 | 작업 내용                  | 담당자    | 사용 도구/명령어                                                      | 예상 소요 시간 | 비고               |
| ---- | -------------------------- | --------- | --------------------------------------------------------------------- | -------------- | ------------------ |
| 1    | 서비스 공지 및 사용자 알림 | 운영팀    | 공지사항 게시                                                         | 5분            | 배포 10분 전 실시  |
| 2    | 데이터베이스 백업          | DevOps    | `pg_dump -U postgres -d {db_name} > backup_YYYYMMDD.sql`              | 3분            | 롤백용 데이터 백업 |
| 3    | Backend 로컬 빌드          | BE 개발자 | `./gradlew clean build -x test`                                       | 5분            | 로컬에서 실행      |
| 4    | Frontend 로컬 빌드         | FE 개발자 | `npm install && npm run build`                                        | 3분            | 로컬에서 실행      |
| 5    | Backend 서비스 중단        | DevOps    | `sudo systemctl stop spring-boot`                                     | 1분            | **다운타임 시작**  |
| 6    | Frontend 서비스 중단       | DevOps    | `pm2 stop nextjs`                                                     | 1분            |                    |
| 7    | Backend jar 전송           | BE 개발자 | `scp build/libs/app.jar user@server:/app/backend/`                    | 2분            |                    |
| 8    | Frontend 빌드 결과 전송    | FE 개발자 | `scp -r .next user@server:/app/frontend/`                             | 2분            |                    |
| 9    | DB 스키마 변경             | DevOps    | 수동 SQL 실행 (필요 시)                                               | 2분            | 스키마 변경 시     |
| 10   | Backend 서비스 시작        | DevOps    | `sudo systemctl start spring-boot`                                    | 1분            |                    |
| 11   | Frontend 서비스 시작       | DevOps    | `pm2 start nextjs`                                                    | 1분            | **다운타임 종료**  |
| 12   | Health Check 확인          | DevOps    | `curl http://localhost:8080/health` <br> `curl http://localhost:3000` | 2분            | 정상 응답 확인     |
| 13   | 로그 모니터링              | DevOps    | `tail -f /app/backend/logs/app.log` <br> `pm2 logs nextjs`            | 10분           | 초기 안정화 확인   |
| 14   | 서비스 정상화 공지         | 운영팀    | 공지사항 업데이트                                                     | 2분            |                    |

**예상 총 소요 시간:** 약 38분
**예상 서비스 중단 시간 (다운타임):** 약 8분 (5단계~11단계)

##### 2.2 배포 체크리스트

**배포 전**

- 배포할 Git 브랜치/커밋 해시 확인
- Backend 로컬 빌드 성공 (`./gradlew clean build -x test`)
- Frontend 로컬 빌드 성공 (`npm install && npm run build`)
- DB 스키마 변경 여부 확인 (변경 시 마이그레이션 SQL 준비)
- 서비스 공지 작성 완료

**배포 중**

- 데이터베이스 백업 완료
- 기존 파일 백업 완료 (`app.jar.bak`, `.next.bak`)
- Backend/Frontend 서비스 중단 확인
- 파일 전송 완료
- DB 스키마 변경 적용 (해당 시)
- Backend/Frontend 서비스 시작 확인

**배포 후**

- Health Check 통과 (Backend: 200 OK, Frontend: 200 OK)
- 주요 기능 동작 확인 (로그인, 메인 페이지)
- 에러 로그 없음 확인
- 서비스 정상화 공지 완료

##### 2.3 배포 스크립트

**배포 전 백업 스크립트** (`backup.sh`)

```bash
#!/bin/bash
set -e

BACKUP_DIR="/app/backup"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
DB_NAME="your_db_name"

echo "===== 배포 전 백업 시작: $TIMESTAMP ====="

mkdir -p $BACKUP_DIR

# 1. 데이터베이스 백업
echo "[1/3] DB 백업 중..."
pg_dump -U postgres -d $DB_NAME > "$BACKUP_DIR/db_backup_$TIMESTAMP.sql"
echo "✓ DB 백업 완료"

# 2. Backend jar 백업
echo "[2/3] Backend 백업 중..."
[ -f /app/backend/app.jar ] && cp /app/backend/app.jar "$BACKUP_DIR/app.jar.bak"
echo "✓ Backend 백업 완료"

# 3. Frontend 빌드 결과 백업
echo "[3/3] Frontend 백업 중..."
[ -d /app/frontend/.next ] && cp -r /app/frontend/.next "$BACKUP_DIR/.next.bak"
echo "✓ Frontend 백업 완료"

echo "===== 백업 완료! ====="
```

**배포 실행 스크립트** (`deploy.sh`)

```bash
#!/bin/bash
set -e

echo "===== 배포 시작: $(date) ====="

# 1. 파일 확인
echo "[1/4] 배포 파일 확인 중..."
[ ! -f /app/backend/app.jar ] && echo "✗ Backend jar 없음!" && exit 1
[ ! -d /app/frontend/.next ] && echo "✗ Frontend .next 없음!" && exit 1
echo "✓ 배포 파일 확인 완료"

# 2. Backend 재시작 (systemd)
echo "[2/4] Backend 재시작 중..."
sudo systemctl restart spring-boot
echo "✓ Backend 재시작 완료 - 다운타임 시작"

# 3. Frontend 재시작 (pm2)
echo "[3/4] Frontend 재시작 중..."
pm2 restart nextjs
sleep 5
echo "✓ Frontend 재시작 완료 - 다운타임 종료"

# 4. Health Check
echo "[4/4] Health Check 중..."
sleep 10  # 애플리케이션 초기화 대기

BE_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/health || echo "000")
FE_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000 || echo "000")

[ "$BE_STATUS" == "200" ] && echo "✓ Backend OK" || echo "✗ Backend 실패 ($BE_STATUS)"
[ "$FE_STATUS" == "200" ] && echo "✓ Frontend OK" || echo "✗ Frontend 실패 ($FE_STATUS)"

echo "===== 배포 완료: $(date) ====="
```

**롤백 스크립트** (`rollback.sh`)

```bash
#!/bin/bash
set -e

BACKUP_DIR="/app/backup"

echo "===== 롤백 시작: $(date) ====="

# 1. 서비스 중단
echo "[1/4] 서비스 중단 중..."
sudo systemctl stop spring-boot || true
pm2 stop nextjs || true

# 2. 백업본 복원
echo "[2/4] 백업본 복원 중..."
[ -f "$BACKUP_DIR/app.jar.bak" ] && cp "$BACKUP_DIR/app.jar.bak" /app/backend/app.jar
[ -d "$BACKUP_DIR/.next.bak" ] && rm -rf /app/frontend/.next && cp -r "$BACKUP_DIR/.next.bak" /app/frontend/.next
echo "✓ 복원 완료"

# 3. 서비스 재시작
echo "[3/4] 서비스 재시작 중..."
sudo systemctl restart spring-boot
pm2 restart nextjs
sleep 5

# 4. Health Check
echo "[4/4] Health Check 중..."
sleep 10  # 애플리케이션 초기화 대기

BE_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/health || echo "000")
FE_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000 || echo "000")

[ "$BE_STATUS" == "200" ] && echo "✓ Backend OK" || echo "✗ Backend 실패 ($BE_STATUS)"
[ "$FE_STATUS" == "200" ] && echo "✓ Frontend OK" || echo "✗ Frontend 실패 ($FE_STATUS)"

echo "===== 롤백 완료: $(date) ====="
```

**로컬 빌드 및 전송 스크립트** (`local-deploy.sh`) - 로컬에서 실행

```bash
#!/bin/bash
set -e

# ===== 설정 (환경에 맞게 수정) =====
SERVER_USER="ubuntu"
SERVER_HOST="your-server-ip"
SERVER_KEY="~/.ssh/your-key.pem"

BACKEND_DIR="./backend"
FRONTEND_DIR="./frontend"
REMOTE_BACKEND="/app/backend"
REMOTE_FRONTEND="/app/frontend"
# ==================================

echo "===== 로컬 빌드 및 배포 시작: $(date) ====="

# 1. Backend 빌드
echo "[1/4] Backend 빌드 중..."
cd $BACKEND_DIR
./gradlew clean build -x test
cd ..
echo "✓ Backend 빌드 완료"

# 2. Frontend 빌드
echo "[2/4] Frontend 빌드 중..."
cd $FRONTEND_DIR
npm install && npm run build
cd ..
echo "✓ Frontend 빌드 완료"

# 3. Backend jar 전송
echo "[3/4] Backend jar 전송 중..."
scp -i $SERVER_KEY $BACKEND_DIR/build/libs/*.jar \
    $SERVER_USER@$SERVER_HOST:$REMOTE_BACKEND/app.jar
echo "✓ Backend 전송 완료"

# 4. Frontend 빌드 결과 전송
echo "[4/4] Frontend 빌드 결과 전송 중..."
scp -i $SERVER_KEY -r $FRONTEND_DIR/.next \
    $SERVER_USER@$SERVER_HOST:$REMOTE_FRONTEND/
echo "✓ Frontend 전송 완료"

echo "===== 전송 완료! ====="
echo "서버에서 deploy.sh를 실행하세요."
```

**사전 설정 필요**

> 배포 스크립트 실행 전, 서버에 systemd 서비스와 pm2 설정이 완료되어 있어야 합니다.
> 상세 설정 방법은 [배포 상세 절차 - E. 프로세스 관리 설정](./.github/cloud/docs/step1/reference-deployment-details.md#e-프로세스-관리-설정)을 참고하세요.

**스크립트 사용법**

```bash
# 실행 권한 부여
chmod +x backup.sh deploy.sh rollback.sh local-deploy.sh

# 전체 배포 순서
# 1. (서버) 백업 실행
ssh user@server './backup.sh'

# 2. (로컬) 빌드 및 전송
./local-deploy.sh

# 3. (서버) 배포 실행
ssh user@server './deploy.sh'

# 문제 발생 시 (서버)
ssh user@server './rollback.sh'
```

---

#### 3. 도입 배경 및 한계 분석

##### 3.1 Big Bang 수작업 배포 선택 배경

**현행 배포 방식 정의:**
본 서비스는 초기 단계에서 가장 단순한 형태의 수작업(Big Bang) 배포 방식을 채택한다.

- 단일 EC2 인스턴스에 Spring + Front + DB(PostgreSQL + pgvector)를 함께 배포
- GPU가 필요한 AI 기능은 별도의 GPU 서버(vLLM)로 분리
- 배포는 자동화 파이프라인 없이 직접 접속 후 수작업으로 일괄 반영
- 무중단 배포를 보장하지 않으며, 배포 시 일시적 서비스 중단을 허용

**서비스 현황 (초기 단계 가정):**
| 항목 | 가정치 | 비고 |
|------|--------|------|
| DAU | ~60명 | 출시 직후 예상 |
| 동시접속 | 3~6명 | 피크 시간 기준 |
| 일평균 트래픽 | ~600 requests/day | 저트래픽 구간 |
| 배포 빈도 | 주 1회 이하 | 주요 기능 안정화 후 |
| 개발 팀 규모 | 6명 | 풀스택 2 + 클라우드 2 + AI 2 |

**선택 이유:**

1. **우선 출시 전략**

   - CI/CD 파이프라인 구축보다 서비스 출시가 우선
   - 인프라 자동화는 초기 안정화 후 순차적으로 전환 예정

2. **초기 단계의 비용 효율성**

   - CI/CD 파이프라인 구축에 필요한 시간과 인력을 서비스 배포에 집중
   - EC2 1대로 비용 최소화, GPU는 RunPod Active로 임시 운영 (추후 전환 예정)

3. **배포 빈도가 낮음**

   - 현재 주 1회 이하 배포로 수작업 배포 소요 시간이 길어도 허용 가능
   - 배포 자동화 ROI가 낮은 단계

4. **시스템 구조의 단순성**

   - 단일 서버 구조로 복잡한 오케스트레이션 불필요
   - 문제 파악 속도가 빠름 (컴포넌트가 한 곳에 있어 트러블슈팅이 단순)

5. **빠른 실험/검증 가능**
   - 서비스 기능(모임 생성/투표/채팅/정산 등)을 빠르게 검증 가능
   - 아키텍처 변경, 기술 스택 변경, 서버 스펙 변경이 빈번한 초기 단계에 적합

---

##### 3.2 수작업 배포의 한계 및 위험 요소

##### 3.2.1 정량적 분석

| 항목                 | 현재 상태 | 문제점                                   |
| -------------------- | --------- | ---------------------------------------- |
| **배포 소요 시간**   | 약 38분   | 담당자의 수작업 의존으로 시간 변동 폭 큼 |
| **서비스 중단 시간** | 약 8분    | 사용자 경험 저하, 트래픽 손실            |
| **배포 실패율**      | 편차 큼   | 수작업으로 인한 Human Error 가능성       |
| **롤백 소요 시간**   | 약 11분   | 장애 지속 시간 증가 위험                 |
| **배포 가능 인원**   | 2명       | 담당자 부재 시 배포 불가 (단일 장애점)   |

##### 3.2.2 관점별 한계 분석

**1) 네트워크/보안 관점**
| 문제 | 설명 |
|------|------|
| 퍼블릭 서브넷 DB 존재 | 인바운드 규칙 실수 시 즉시 공격 대상 노출 |
| 키/시크릿 관리 | .env 방식의 느슨한 관리로 유출 리스크, 휴먼 에러 가능성 |
| 보안 경계가 얇음 | 애플리케이션 계층에서만 방어, 네트워크 레벨 방어 약함 |
| TLS/인증서/도메인 운영 | 직접 인증서 갱신/리다이렉트 처리 시 실수 여지 |
| AI 서버 공격면 | 퍼블릭 노출 시 비용형 공격에 취약 → 비용 폭발 위험 |

> "기능 개발 속도는 빠르지만, 보안 사고는 한 번이면 서비스 신뢰가 끝날 수 있음"

**2) 가용성/장애 격리 관점**
| 문제 | 설명 |
|------|------|
| 단일 장애 지점 | EC2 한 대 장애 시 Back/Front/DB 동시 다운 |
| 연쇄 장애 | DB I/O 상승 → API 지연 → 벡터 검색 타임아웃 → 전체 장애 |
| 복구 시간 | 수동 대응으로 MTTR이 운에 좌우됨 |

> 문제 파악은 빠르지만, **장애 영향 범위가 전체**

**3) 성능/리소스 경쟁 관점**
| 문제 | 설명 |
|------|------|
| CPU/메모리/디스크/IO 경쟁 | DB(디스크+벡터 검색) + Spring(CPU) + Front 빌드가 한 머신에서 경쟁 |
| 벡터 검색 성능 | pgvector HNSW 인덱스 메모리 사용량 증가 시 일반 쿼리와 경쟁 |
| 간헐적 지연 | 가끔 5~10초 같은 디버깅 어려운 증상 증가 |

<!-- | 커넥션/파일 디스크립터 한계 | WebSocket/동시 접속 증가 시 OS 튜닝 없이는 한계 | -->

**4) 확장성 관점**
| 문제 | 설명 |
|------|------|
| 수평 확장 시 구조 변경 필요 | DB가 로컬이면 확장 전 분리 필요 (그대로 확장 시 비효율적 구조) |
| 무중단 배포 시 리소스 부담 | 단일 인스턴스에서 Blue-Green 시 2배 리소스 필요 (현재 스펙에서 부담) |

> 트래픽이 조금 늘 때는 버티지만, **확장은 구조 변경을 요구**

**5) 배포/운영(DevOps) 관점**
| 문제 | 설명 |
|------|------|
| 인적 오류 리스크 | 순서 실수, 환경변수 누락, 롤백 미흡 |
| 롤백 어려움 | 한 덩어리로 배포하면 일부만 되돌리기 어려움 |
| 관측 한계 | 트래픽 증가 시 요청 단위 병목(핸들러/DB/외부호출)을 빠르게 특정하기 어려움 |

> 초기엔 단순함이 장점이지만, **배포 빈도가 올라가면 곧 리스크가 됨**

**6) 데이터/백업/복구 관점**
| 문제 | 설명 |
|------|------|
| 백업/복구 | 자동 백업 없으면 사고 시 복구가 느림 |
| 데이터 손실 리스크 | 인스턴스 디스크 장애, 삭제 실수 시 치명적 |

**7) 비용 관점**
| 문제 | 설명 |
|------|------|
| 초기엔 저렴 | 인스턴스 1~2대로 종료 |
| 장애/공격 시 비용 폭발 | 퍼블릭 노출 + AI 추론 엔드포인트 = 요청 폭탄 → 비용 폭발 |
| 스케일업 단가 상승 | 어느 순간 큰 인스턴스로 점프 필요 |

<!-- **8) 컴플라이언스/신뢰 관점**

- 사용자 데이터/결제/정산이 들어가면 퍼블릭 DB는 설명이 어려움
- 보안 감사/평가에서 감점 포인트

> 기술이 문제가 아니라 **신뢰 문제** -->

---

#### 4. 추가 자료

##### 4.1 배포 프로세스 플로우차트

```mermaid
graph TD
    A[1. 준비: DB 백업] --> B[2. 중단: 점검 페이지 활성화]
    B --> C[3. 교체: 새 코드/DB 반영]
    C --> D[4. 검증: 내부 기능 확인]
    D -- 통과 --> E[5. 완료: 서비스 개방]
    D -- 실패 --> F[긴급 복구: 백업본으로 원복]
```

##### 4.2 수작업 배포 vs 자동화 배포 비교

| 비교 항목        | 수작업 배포 (현재) | 자동화 배포 (목표)    |
| ---------------- | ------------------ | --------------------- |
| 배포 소요 시간   | 약 38분            | 10분 이내             |
| 서비스 중단 시간 | 약 8분             | 0분 (무중단 배포)     |
| 인적 오류 가능성 | 높음               | 낮음                  |
| 담당자 의존도    | 높음 (2명)         | 낮음 (자동화)         |
| 초기 구축 비용   | 없음               | 구축 시간 필요        |
| 유지보수 비용    | 높음 (반복 작업)   | 낮음                  |
| 롤백 속도        | 약 11분            | 배포 전략에 따라 단축 |

---

#### 5. 참고 자료

본문에서 다루지 않은 상세 내용과 의사결정 배경은 아래 문서에서 확인할 수 있습니다.

| 문서                                                                                                     | 설명        |
| -------------------------------------------------------------------------------------------------------- | ----------- |
| [인프라 의사결정 상세](https://github.com/100-hours-a-week/13-team-project-wiki/wiki/Provider-Selection) | 인프라 분석 |

<!-- | [인프라 의사결정 상세](https://github.com/100-hours-a-week/13-team-project-wiki/wiki/reference-infrastructure-decisions) | 온프레미스 제외 이유, AWS vs PaaS, GPU 인프라, EC2 아키텍처 대안, 인스턴스/비용 분석 | -->

<!-- | [배포 상세 절차](https://github.com/100-hours-a-week/13-team-project-wiki/wiki/reference-deployment-details)               | 배포 개요, 준비사항 체크리스트, 롤백 절차, **프로세스 관리 설정 (systemd/pm2)**, GPU 서버 배포 |
| [문제 시나리오 및 개선 계획](https://github.com/100-hours-a-week/13-team-project-wiki/wiki/reference-improvement-plan)     | 구체적 문제 시나리오, 임계점, 단계별 개선 로드맵                                               |
| [RunPod 배포 방식 상세](https://github.com/100-hours-a-week/13-team-project-wiki/wiki/reference-runpod-deployment-methods) | GPU Serverless 배포 방법, VLM 비용 비교, 손익분기점 분석                                       |
| [벡터 DB 비교](https://github.com/100-hours-a-week/13-team-project-wiki/wiki/reference-vector-db-comparison)               | pgvector vs 전용 벡터 DB 비교 분석                                                             | -->

---

<!-- ### 2단계: CI 파이프라인 정착

**Why (서비스 기준)**

- [작성 가이드] 통합 충돌, 테스트 누락 등 현재 경험한 문제를 근거로 씁니다.
- [예시] "PR 병합 후 장애를 막기 위해 자동 테스트와 품질 게이트가 필요."

**How (적용 방법)**

- [작성 가이드] CI 도구, 트리거 조건, 실행 스테이지를 명시합니다.
- [예시] "GitHub Actions 사용, PR 생성/업데이트마다 Lint+Test 실행."

**파이프라인 구성 (예시)**

```text
Lint → Unit Test → Build → Artifact 저장
```

**산출물**

- CI 다이어그램
- 워크플로우 설정 요약
- 테스트 통과 기준

**완료 조건**

- [작성 가이드] PR 기준으로 CI가 자동 실행되고 실패 시 머지가 막히는 상태
- [예시] "PR 생성 시 Lint/Test 자동 실행, 실패 시 머지 불가 확인"

<br />

### 3단계: CD 파이프라인 안정화

**Why (서비스 기준)**

- [작성 가이드] 배포 속도와 장애 리스크를 동시에 낮춰야 하는 이유를 적습니다.
- [예시] "버그 수정 반영 속도를 높이되, 장애 확산을 막기 위해 안전한 전환이 필요."

**How (적용 방법)**

- [작성 가이드] 승인형/완전자동 여부와 배포 전략(Blue-Green 등)을 기록합니다.
- [예시] "스테이징 자동, 프로덕션 승인형. Blue-Green으로 무중단 전환."

**배포 흐름 (예시)**

```text
CI 산출물 → 스테이징 자동 배포 → 승인 → 프로덕션 전환 → 모니터링
```

**산출물**

- CD 흐름도
- 배포 전략 선택 이유
- 롤백/모니터링 기준

**완료 조건**

- [작성 가이드] 스테이징 자동 배포가 안정적으로 동작하고, 프로덕션 승인 배포가 재현 가능함
- [예시] "스테이징 자동 배포 1회 이상 성공 + 프로덕션 전환/롤백 시나리오 검증" -->

## 트래픽 기준

| 항목        | 예상치       | 산정 근거                |
| ----------- | ------------ | ------------------------ |
| MAU         | 100명        | 초기 목표 사용자         |
| DAU         | 60명         | MAU의 12%                |
| 일일 요청량 | ~600 req/day | 사용자당 평균 10 req/day |

- 부트캠프 수강생 약 100명을 1차 사용자 풀로 가정하고, 과제·협업 맥락에서 약 60%가 일 1회 이상 사용한다고 가정 (MAU 500, DAU 60)
- 유저 플로우 (일일 요청량, 사용자당 평균 10 req/day, 10 \* 60(DAU) → 600 req/day)
  1. GET - 목록 조회
  2. POST - 모임 생성
  3. GET - 초대 코드
  4. GET - 모임 상세
  5. GET - 참여자 확인
  6. GET - 식당 목록
  7. POST - 투표 제출
  8. GET - 결과 조회
  9. POST - 최종 확정
  10. GET - 확정 후 상세 재조회

## 테스트

### 가설: T-series 적합

- 우리 트래픽은 상시 고부하가 아니라 피크가 짧게 오는 패턴
- T-series는 Burstable(크레딧 기반)이라 idle 시간에 크레딧을 쌓고 피크에 Burst로 대응 가능
- 따라서 비용을 최소화하면서 피크를 버틸 수 있음

### 인스턴스 후보 선정

- 후보 : t3.micro / t3.small / t3.medium / t3.large
- 목적 : “최소 스펙”을 찾기 위해 한 단계씩 올리며 한계점을 확인
- t3.micro
  ![image.png](./.github/cloud/images/step1_idle_t3_micro.png)
- t3.small
  ![image.png](./.github/cloud/images/step1_idle_t3_small.png)
- t3.medium
  ![image.png](./.github/cloud/images/step1_idle_t3_medium.png)
- t3.large
  ![image.png](./.github/cloud/images/step1_idle_t3_large.png)

## 부하 테스트

- t3.micro
  ![image.png](./.github/cloud/images/step1_peak_t3_micro.png)
- t3.small
  ![image.png](./.github/cloud/images/step1_peak_t3_small.png)
- t3.medium
  ![image.png](./.github/cloud/images/step1_peak_t3_medium.png)
- t3.large
  ![image.png](./.github/cloud/images/step1_peak_t3_large.png)

<br>

### 2단계: CI(지속적 통합) 파이프라인 구축 설계

### 1. CI 파이프라인 다이어그램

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

---

### CI 도구 비교분석

### **코드 통합** 과정에서 발생하는 문제 해결과 **안정적인** 코드베이스 유지를 우선고려하였습니다.

### 평가 기준

| 기준                    | 세부 항목                                  |
| ----------------------- | ------------------------------------------ |
| **빌드 실패 감지**      | 트리거 속도, 실패 알림 명확성, 로그 접근성 |
| **의존성 충돌 방지**    | 캐싱, 환경 격리, 다중 버전 테스트          |
| **기능 병합 오류 검출** | PR 연동, 머지 차단, 충돌 감지              |
| **테스트 자동화**       | 테스트 실행, 리포트, 병렬화                |
| **품질 관리**           | 정적 분석, 커버리지, 품질 게이트           |
| **GitHub 연동**         | 네이티브 통합 vs 외부 연동 설정 필요       |

### 7개 CI 도구 비교표

| 항목                   | GitHub Actions      | Jenkins              | GitLab CI           | CircleCI            | Travis CI      | Bitbucket Pipelines | Azure Pipelines       |
| ---------------------- | ------------------- | -------------------- | ------------------- | ------------------- | -------------- | ------------------- | --------------------- |
| **빌드 실패 감지**     | ◎ PR에 즉시 표시    | ○ 대시보드 확인      | ◎ MR에 즉시 표시    | ◎ PR 상태 연동      | ○ PR 상태 연동 | ◎ PR에 즉시 표시    | ◎ PR 상태 연동        |
| **의존성 충돌 방지**   | ○ 캐싱, Matrix 빌드 | ◎ Docker 완전 격리   | ○ 캐싱, Docker 기반 | ◎ Docker Layer 캐싱 | ○ 캐싱 지원    | ○ Docker 기반       | ○ 캐싱, 다중 에이전트 |
| **머지 차단**          | ◎ Branch Protection | ○ 플러그인 필요      | ◎ 네이티브          | ○ GitHub 연동       | ○ GitHub 연동  | ◎ 네이티브          | ◎ Branch Policy       |
| **테스트 리포트**      | △ 액션 추가 필요    | ◎ JUnit 플러그인     | ◎ 빌트인            | ○ Insights          | △ 외부 도구    | △ 기본적            | ○ 빌트인              |
| **정적 분석 통합**     | ○ Annotation 표시   | ◎ SonarQube 최고     | ◎ 빌트인            | △ Orb 필요          | △ 외부 도구    | △ 외부 도구         | ○ SonarCloud 연동     |
| **커버리지 게이트**    | △ Codecov 연동      | ◎ JaCoCo + SonarQube | ◎ 빌트인 임계값     | △ 외부 도구         | △ 외부 도구    | △ 외부 도구         | ○ 빌트인              |
| **GitHub 연동**        | ◎ 네이티브          | △ Webhook + 플러그인 | △ 미러링 필요       | ○ OAuth 연동        | ○ OAuth 연동   | △ 별도 플랫폼       | ○ GitHub App          |
| **(Public 레포) 비용** | ◎ 무제한            | - 서버 비용          | ○ 월 400분          | ◎ 무제한            | ◎ 무제한       | △ 월 50분           | ◎ 무제한 (10개 병렬)  |

(◎: 우수, ○: 양호, △: 보통/추가 작업 필요)

### GitHub Actions를 선택한 이유

Public GitHub 레포에서 추가 비용 없이 네이티브 PR 연동으로 코드 통합 문제를 효과적으로 해결하고, 운영 부담 없이 안정적인 코드베이스를 유지할 수 있다는 점에서 GitHub Actions를 선택했습니다.

### CI 도입 효과

---

### 코드 통합 문제 해결 관점

### 1. 빌드 실패 조기 감지

| 항목      | CI 도입 전                        | CI 도입 후       |
| --------- | --------------------------------- | ---------------- |
| 발견 시점 | 다른 개발자가 pull 받고 빌드할 때 | PR 생성 즉시     |
| 영향 범위 | 팀 전체 작업 중단                 | PR 작성자만 수정 |
| 해결 시간 | 누가 깨뜨렸는지 추적 필요         | 원인 커밋 명확   |

**구체적 효과:**

- 컴파일 에러가 develop 브랜치에 유입되지 않음
- "내 로컬에서는 되는데" 문제 방지
- 빌드 깨진 상태로 팀이 작업하는 시간 제거

---

### 2. 의존성 충돌 방지

| 항목                 | CI 도입 전                      | CI 도입 후                        |
| -------------------- | ------------------------------- | --------------------------------- |
| 라이브러리 버전 충돌 | 배포 시점에 발견                | PR 단계에서 차단                  |
| 환경 차이 문제       | 개발자 로컬 환경마다 다름       | 일관된 빌드 환경에서 검증         |
| Java 버전 호환성     | 운영 서버에서 장애 발생 후 인지 | Matrix 빌드로 다중 버전 사전 검증 |

**구체적 효과:**

- Gradle/Maven 의존성 변경 시 즉시 호환성 확인
- 새 라이브러리 추가가 기존 코드를 깨뜨리는지 자동 검증
- 운영 환경과 동일한 조건에서 빌드 테스트

---

### 3. 기능 병합 오류 검출

| 항목      | CI 도입 전                    | CI 도입 후                                        |
| --------- | ----------------------------- | ------------------------------------------------- |
| 머지 충돌 | 머지 후 수동 테스트로 발견    | PR 브랜치 + 대상 브랜치 통합 상태에서 자동 테스트 |
| 기능 간섭 | QA 단계 또는 운영에서 발견    | 통합 테스트로 PR 단계에서 감지                    |
| 리그레션  | 기존 기능 깨진 줄 모르고 배포 | 회귀 테스트 자동 실행                             |

**구체적 효과:**

- A 기능 PR과 B 기능 PR이 각각 통과해도, 합쳤을 때 문제 발생 가능 → develop 브랜치 CI로 이중 검증
- 기존에 잘 되던 음식점 검색이 새 기능 추가로 깨지는 것 방지

---

### 테스트 자동화 관점

### 4. 수동 검증 제거

| 항목        | CI 도입 전              | CI 도입 후              |
| ----------- | ----------------------- | ----------------------- |
| 테스트 실행 | 개발자가 기억나면 실행  | 모든 PR에 강제 실행     |
| 테스트 범위 | 변경한 부분만 대충 확인 | 전체 테스트 스위트 실행 |
| 테스트 누락 | 바쁘면 생략             | 생략 불가능 (머지 차단) |

**구체적 효과:**

- "테스트 돌려봤어?" 질문 불필요
- 코드 리뷰 시 기능 동작 여부는 CI가 보장, 리뷰어는 설계/로직에 집중

---

### 5. 빠른 피드백 루프

| 항목           | CI 도입 전                      | CI 도입 후                   |
| -------------- | ------------------------------- | ---------------------------- |
| 피드백 시점    | QA 단계 (며칠 후)               | PR 생성 후 수 분 내          |
| 버그 수정 비용 | 컨텍스트 잃어버린 상태에서 수정 | 방금 작성한 코드라 즉시 수정 |
| 반복 속도      | 느림                            | 빠름                         |

**구체적 효과:**

- 버그를 만든 직후 발견 → 수정 비용 최소화
- 개발자가 다른 작업으로 넘어가기 전에 문제 해결

---

### 품질 관리 관점

### 6. 코드 품질 기준 강제

| 항목            | CI 도입 전           | CI 도입 후                        |
| --------------- | -------------------- | --------------------------------- |
| 코딩 컨벤션     | 리뷰어가 일일이 지적 | Checkstyle 자동 검사              |
| 잠재적 버그     | 사람이 못 보면 통과  | SpotBugs/PMD가 정적 분석          |
| 테스트 커버리지 | 측정 안 함           | 커버리지 임계값 미달 시 머지 차단 |

**구체적 효과:**

- "이 변수명 컨벤션 안 맞아요" 같은 반복 피드백 제거
- 코드 리뷰에서 스타일 지적 대신 비즈니스 로직 논의에 집중
- 커버리지 70% 미만이면 머지 불가 같은 품질 게이트 설정 가능

---

### 7. 품질 트렌드 가시화

| 항목             | CI 도입 전                   | CI 도입 후                     |
| ---------------- | ---------------------------- | ------------------------------ |
| 기술 부채        | 느낌으로 "코드가 더러워졌다" | 수치로 품질 변화 추적          |
| 테스트 건강 상태 | 모름                         | Flaky 테스트, 느린 테스트 식별 |
| 개선 근거        | 없음                         | 데이터 기반 의사결정           |

**구체적 효과:**

- "이번 스프린트에서 커버리지 65% → 72%로 개선" 같은 객관적 지표
- 기술 부채 해결 우선순위 판단 근거

---

### 팀 협업 관점

### 8. 코드 리뷰 효율화

| 항목        | CI 도입 전                               | CI 도입 후                        |
| ----------- | ---------------------------------------- | --------------------------------- |
| 리뷰어 부담 | 빌드 되는지, 테스트 통과하는지 직접 확인 | CI가 보장, 로직만 검토            |
| 리뷰 속도   | 체크아웃 받아서 실행해봐야 함            | PR 페이지에서 바로 리뷰           |
| 머지 기준   | 사람마다 다름                            | CI 통과 = 머지 가능 (객관적 기준) |

**구체적 효과:**

- 리뷰어가 코드 내려받아서 테스트 돌려볼 필요 없음
- "이거 테스트 통과해?" 질문 대신 CI 상태만 확인

---

### 9. 안정적인 메인 브랜치 유지

| 항목              | CI 도입 전                   | CI 도입 후                   |
| ----------------- | ---------------------------- | ---------------------------- |
| develop/main 상태 | 누군가 실수하면 깨짐         | 항상 빌드/테스트 통과 상태   |
| 새 팀원 온보딩    | "지금 develop 좀 깨져있어요" | 언제든 클론 받아서 바로 시작 |
| 핫픽스 대응       | 깨진 코드 위에서 작업 불가   | 안정된 베이스에서 즉시 분기  |

**구체적 효과:**

- "develop 브랜치 pull 받았는데 빌드가 안 돼요" 상황 제거
- 긴급 수정 필요할 때 항상 배포 가능한 상태 유지

---

### 음식점 추천 서비스에 적용 시

| 상황                     | CI 효과                              |
| ------------------------ | ------------------------------------ |
| 새 음식점 필터 기능 추가 | 기존 검색 기능 회귀 테스트 자동 실행 |
| 추천 알고리즘 수정       | 기존 테스트 케이스로 결과 품질 검증  |
| 외부 API 연동 변경       | Mock 테스트로 통합 오류 사전 감지    |
| 팀원 추가                | 안정된 코드베이스에서 바로 개발 시작 |

### CI 파이프라인 구체화

---

### 트리거 정책

| 이벤트               | 대상 브랜치 | CI 실행 범위                              | 목적                    |
| -------------------- | ----------- | ----------------------------------------- | ----------------------- |
| **PR 생성/업데이트** | → develop   | 전체 (Build → Test → Analysis → Artifact) | 통합 전 검증            |
| **PR 생성/업데이트** | → main      | 전체 + 추가 검증                          | 배포 전 최종 검증       |
| **Merge**            | develop     | 전체                                      | 머지된 코드 이중 검증   |
| **Merge**            | main        | 전체                                      | 배포 가능 상태 확인     |
| **Push**             | feature/\*  | 빌드만                                    | 빠른 피드백 (생략 가능) |

여러 개발자가 동시에 작업해도 코드 통합 문제는 PR 생성/업데이트시 CI 과정으로 모두 해결할 수 있다.

대신 Branch Protection 설정이 필요하다. (Push 트리거는 중복 검증일 뿐, 필수가 아님)

### Branch Protection 설정

| 조건             | 설정                      |
| ---------------- | ------------------------- |
| CI 통과 필수     | 활성화                    |
| 코드 리뷰 승인   | 최소 1명                  |
| 브랜치 최신 상태 | 대상 브랜치와 동기화 필수 |
| 직접 Push 금지   | develop, main 브랜치      |

| 설정 항목                                        | 하위 옵션                                                        | 활성화           | 설명                           |
| ------------------------------------------------ | ---------------------------------------------------------------- | ---------------- | ------------------------------ |
| **Branch name pattern**                          | -                                                                | `develop`,`main` | 보호할 브랜치 이름             |
| **Require a pull request before merging**        | -                                                                | ✅               | PR 없이 직접 push 금지         |
|                                                  | Require approvals                                                | ✅ (1명)         | 최소 1명 코드 리뷰 승인 필요   |
|                                                  | Dismiss stale pull request approvals when new commits are pushed | ✅               | 새 커밋 시 기존 승인 무효화    |
| **Require status checks to pass before merging** | -                                                                | ✅               | CI 통과해야 머지 가능          |
|                                                  | Require branches to be up to date before merging                 | ✅               | 대상 브랜치 최신 상태 강제     |
|                                                  | Status checks (검색해서 추가)                                    | ✅               | `build`, `test` 등 CI job 선택 |
| **Do not allow bypassing the above settings**    | -                                                                | ✅               | 관리자도 규칙 우회 불가        |

### 비활성화 유지 항목

| 설정 항목          | 활성화 | 이유               |
| ------------------ | ------ | ------------------ |
| Allow force pushes | ❌     | 히스토리 변조 방지 |
| Allow deletions    | ❌     | 브랜치 삭제 방지   |

### 브랜치별 적용

| 브랜치      | 규칙 생성 | 비고                          |
| ----------- | --------- | ----------------------------- |
| `develop`   | ✅        | 통합 브랜치 보호              |
| `main`      | ✅        | 배포 브랜치 보호              |
| `feature/*` | ❌        | 개인 작업 브랜치, 보호 불필요 |

---

### Stage 1: Build (빌드 단계)

### 목적

코드가 정상적으로 컴파일되고, 의존성이 충돌 없이 해결되는지 검증

### 작업 내용

| 작업             | 설명                               | 실패 시 의미                 |
| ---------------- | ---------------------------------- | ---------------------------- |
| Checkout         | 소스 코드 가져오기                 | -                            |
| JDK 설정         | Java 버전 설정 (예: 17)            | -                            |
| 의존성 캐시 복원 | Gradle/Maven 캐시로 빌드 속도 향상 | -                            |
| 컴파일           | `./gradlew compileJava`            | 문법 오류, import 누락       |
| 의존성 검증      | `./gradlew dependencies`           | 버전 충돌, 누락된 라이브러리 |

### 산출물

- 컴파일된 클래스 파일
- 의존성 트리 검증 완료

---

### Stage 2: Test (테스트 단계)

### 목적

기능이 의도대로 동작하는지, 기존 기능이 깨지지 않았는지 검증

### 작업 내용

| 작업          | 설명                                | 실패 시 의미                 |
| ------------- | ----------------------------------- | ---------------------------- |
| 단위 테스트   | `./gradlew test`                    | 개별 메서드/클래스 로직 오류 |
| 통합 테스트   | `./gradlew integrationTest`         | 컴포넌트 간 연동 오류        |
| 커버리지 측정 | JaCoCo로 커버리지 리포트 생성       | -                            |
| 커버리지 검증 | 최소 커버리지 임계값 확인 (예: 70%) | 테스트 부족                  |

### 산출물

- JUnit 테스트 결과 XML
- JaCoCo 커버리지 리포트
- 테스트 실패 시 상세 로그

---

### Stage 3: Static Analysis (정적 분석 단계)

### 목적

코#드 품질 기준 충족 여부 검증, 잠재적 버그 사전 탐지

### 작업 내용

| 작업        | 도구       | 검사 내용                        | 실패 시 의미       |
| ----------- | ---------- | -------------------------------- | ------------------ |
| 코드 스타일 | Checkstyle | 네이밍 규칙, 포맷팅, 코딩 컨벤션 | 스타일 가이드 위반 |
| 코드 품질   | SonarCloud | 중복 코드, 복잡도, 기술 부채     | 품질 게이트 미달   |

### 품질 게이트 기준 (예시)

| 항목      | 임계값   |
| --------- | -------- |
| 커버리지  | 70% 이상 |
| 중복 코드 | 3% 이하  |
| 코드 스멜 | 신규 0개 |
| 버그      | 신규 0개 |
| 취약점    | 신규 0개 |

### 산출물

- Checkstyle 리포트
- SonarCloud 분석 결과 (대시보드 링크)

---

### Stage 4: Artifact (산출물 저장 단계)

### 목적

빌드 결과물 보관, 추후 디버깅/감사 용도

### 작업 내용

| 작업                    | 설명                      | 보관 기간 |
| ----------------------- | ------------------------- | --------- |
| JAR 패키징              | `./gradlew bootJar`       | 7일       |
| 테스트 리포트 업로드    | JUnit XML, HTML 리포트    | 30일      |
| 커버리지 리포트 업로드  | JaCoCo HTML 리포트        | 30일      |
| 정적 분석 리포트 업로드 | Checkstyle, SpotBugs 결과 | 30일      |

### 산출물

- `app-0.0.1-SNAPSHOT.jar`

---
