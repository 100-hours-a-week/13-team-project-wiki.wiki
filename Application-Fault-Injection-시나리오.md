## 개요

Fault Injection은 의도적으로 장애를 발생시켜 시스템이 올바르게 대응하는지 검증하는 카오스 엔지니어링 기법이다.

각 시나리오는 정상 상태 기준선(Steady State)을 기준으로 "장애 주입 후 SLO를 위반했는가"를 판단한다.

---

## AWS FIS (Fault Injection Service) 사용 이유

수동으로 인스턴스를 종료하거나 SSH로 직접 명령어를 실행하는 방식은 실수 위험이 있고 재현성이 낮다.

AWS FIS를 사용하는 이유는 다음과 같다.

- **안전한 실험 환경**: Stop Condition(CloudWatch Alarm)을 설정하면 SLO 임계값 초과 시 실험이 자동 중단됨
- **AWS 리소스와 네이티브 통합**: EC2, RDS, ASG 등 AWS 리소스를 직접 타겟으로 지정 가능. 별도 에이전트 불필요
- **재현 가능한 실험 템플릿**: 실험을 템플릿으로 저장하여 동일한 조건으로 반복 실행 가능
- **실험 범위(Blast Radius) 제어**: 태그 기반으로 타겟 리소스를 정밀하게 지정하여 의도치 않은 영향 최소화
- **실험 이력 관리**: 콘솔에서 실험 실행 이력, 결과, 중단 사유를 기록으로 남길 수 있음

---

## 모여밥 Critical Path

실무에서는 가장 많은 사용자가 가장 자주 사용하는 경로(Critical Path)에 장애를 주입하여 핵심 기능의 가용성을 검증한다.

점심/저녁 피크 타임 기준 모여밥의 Critical Path는 다음과 같다.

```
로그인(Kakao OAuth)
  → 모임 조회 (GET /api/v1/meetings)
  → 투표 후보 조회 (GET /api/v1/meetings/{meetingId}/votes/{voteId}/candidates)
  → 투표 제출 (POST /api/v1/meetings/{meetingId}/votes/{voteId}/submissions)
  → 최종 선택 (POST /api/v1/meetings/{meetingId}/votes/{voteId}/final-selection)
```

각 시나리오는 이 Critical Path의 어느 구간에 영향을 주는지 함께 명시한다.

---

## 장애 감지 흐름

```
장애 주입 (AWS FIS 실험 시작)
  → Grafana Alert 발동 (Error Rate > 0.5%, Latency P95 임계값 초과)
  → Discord 알림 수신
  → Grafana 대시보드에서 이상 시점 확인
  → Data Link 클릭 → Loki에서 해당 시간대 ERROR 로그 드릴다운
  → traceId로 특정 요청 전체 흐름 추적
  → OCR 관련이면 LangSmith에서 analyze_receipt 트레이스 확인
```

---

## 시나리오 실행 순서

영향 범위가 작고 격리된 것부터 시작하여 복합 영향 순으로 진행한다.

| 순서 | 시나리오 | 영향 범위 | Critical Path 영향 구간 | FIS Action |
| --- | --- | --- | --- | --- |
| 1 | Redis Sentinel 마스터 다운 | 세션/채팅 | 로그인, 채팅 | `aws:ssm:send-command` |
| 2 | PostgreSQL Primary EC2 종료 | 서비스 전체 | Critical Path 전 구간 | `aws:ec2:terminate-instances` |
| 3 | Recommend 서버 응답 지연 | 추천 기능 | 투표 후보 조회 | `aws:ssm:send-command` |
| 4 | Backend ASG 인스턴스 종료 | 서비스 전체 | Critical Path 전 구간 | `aws:ec2:terminate-instances` |
| 5 | RunPod OCR 서버 다운 | OCR 기능 | 정산(영수증 처리) | 수동 (FIS 미지원 외부 서비스) |

---

## 시나리오 1: Redis Sentinel 마스터 다운

### 가설

Redis 마스터가 다운되더라도 Sentinel 자동 페일오버로 10초 이내 복구되며, SLO를 위반하지 않는다.

### Critical Path 영향 구간

| API | 영향 | 예상 동작 |
| --- | --- | --- |
| `POST /api/v1/auth/refresh` | 세션 토큰 조회 실패 가능 | 로그인 불가 |
| `GET /api/v2/meetings/{meetingId}/messages` | 채팅 메시지 조회 실패 가능 | 채팅 중단 |
| `POST /api/v2/meetings/{meetingId}/read-pointer` | 읽음 처리 실패 가능 | 읽음 처리 중단 |

### Steady State

| 지표 | 기준 |
| --- | --- |
| Redis 가용성 | `redis_up` = 1 |
| 페일오버 시간 | < 10s |
| Backend Error Rate | < 1% |
| Backend Latency P95 | < 500ms |

### AWS FIS 실험 구성

```
Action    : aws:ssm:send-command
Target    : Redis 마스터 EC2 인스턴스 (태그: Role=redis-master)
Command   : sudo systemctl stop redis
Duration  : PT2M (2분 후 자동 복구)
Stop Condition: Backend Error Rate > 5%
```

### 검증 항목

- [ ]  Sentinel이 Slave를 새 마스터로 승격하는가
- [ ]  페일오버 시간이 SLO(10s) 이내인가
- [ ]  토큰 갱신(`/auth/refresh`) 오류가 SLO(1%) 이내인가
- [ ]  채팅 API 오류가 SLO(1%) 이내인가
- [ ]  Grafana `redis_up` 메트릭이 0으로 떨어졌다가 복구되는가
- [ ]  Discord Alert가 발송되는가

### 모니터링 포인트

- Grafana: Redis 가용성 패널, Backend Error Rate 패널
- Loki: `{container="backend-app"} |= "RedisConnectionException"`

---

## 시나리오 2: PostgreSQL Primary EC2 종료

### 가설

PostgreSQL Primary EC2가 종료되더라도 수동 승격 절차를 통해 RTO(5분) 이내에 복구되며, 복구 후 SLO를 위반하지 않는다.

### Critical Path 영향 구간

| API | 영향 | 예상 동작 |
| --- | --- | --- |
| `GET /api/v1/meetings` | 모임 목록 조회 실패 | 5xx |
| `GET /api/v1/meetings/{meetingId}/votes/{voteId}/candidates` | 투표 후보 조회 실패 | 5xx |
| `POST /api/v1/meetings/{meetingId}/votes/{voteId}/submissions` | 투표 제출 실패 | 5xx |
| `POST /api/v1/onboarding/preferences` | 취향 저장 실패 | 5xx |
| `POST /api/v1/meetings/{meetingId}/settlement/ocr` | 정산 트리거 실패 | 5xx |

### Steady State

| 지표 | 기준 |
| --- | --- |
| DB 가용성 | `pg_up` = 1 |
| RTO | < 5분 (수동 승격 완료까지) |
| Backend Error Rate | 복구 후 < 1% |
| Backend Latency P95 | 복구 후 < 500ms |

### AWS FIS 실험 구성

```
Action    : aws:ec2:terminate-instances
Target    : moyeobab-prod-v2-postgresql-primary (인스턴스 ID 직접 지정)
Duration  : PT10M
Stop Condition: Backend Error Rate > 5%
```

### 검증 항목

- [ ]  Primary 종료 후 Backend에서 DB 연결 오류(5xx)가 발생하는가
- [ ]  Grafana `pg_up` 메트릭이 0으로 감지되는가
- [ ]  Discord Alert가 발송되는가
- [ ]  수동 승격 완료까지 RTO(5분) 이내인가
- [ ]  승격 후 Backend가 새 Primary(Standby EC2)에 자동 재연결되는가
- [ ]  복구 후 Backend Error Rate가 SLO(1%) 이내로 돌아오는가

### 모니터링 포인트

- Grafana: DB 가용성 패널, Backend Error Rate 패널, Latency P95 패널
- Loki: `{container="backend-app"} |= "could not connect to server"`

### 주의사항

- 자동 페일오버 미설정으로 **수동 승격 필요** (인프라 시나리오 문서의 수동 승격 절차 참고)
- 피크 타임(점심/저녁) 외 시간대에 실행할 것
- 승격 후 기존 Primary EC2 복구 시 Split-Brain 방지를 위해 Standby로 재구성 필요
- 페일오버 중 진행 중인 트랜잭션은 롤백됨

---

## 시나리오 3: Recommend 서버 응답 지연

### 가설

Recommend 서버 응답이 지연되면 Backend 타임아웃(5초) 후 투표 후보 조회가 실패하며, Backend Error Rate가 SLO(1%)를 위반한다.

> **참고**: Qdrant 장애 시에는 Recommend 서버 내부에서 CF Fallback으로 흡수되어 정상 응답이 반환된다. 본 시나리오는 Recommend 서버 자체의 응답 지연을 대상으로 한다.
> 

### Critical Path 영향 구간

| API | 영향 | 예상 동작 |
| --- | --- | --- |
| `GET /api/v1/meetings/{meetingId}/votes/{voteId}/candidates` | 투표 후보 조회 지연 | 타임아웃 후 기본 목록 Fallback |
| `GET /api/v1/quick-meetings/{meetingId}/votes/{voteId}/candidates` | 퀵 모임 후보 조회 지연 | 타임아웃 후 기본 목록 Fallback |

### Steady State

| 지표 | 기준 |
| --- | --- |
| Recommend 가용성 | `up{job=~"recommend|prod-recommend"}` = 1 |
| Recommend Latency P95 | < 1s |
| Recommend Error Rate | < 1% |
| Backend Error Rate | < 1% |
| Backend Latency P95 | < 500ms |

### AWS FIS 실험 구성

```
Action    : aws:ssm:send-command
Target    : Recommend EC2 인스턴스 (태그: Role=recommend)
Command   : sudo tc qdisc add dev eth0 root netem delay 3000ms
Duration  : PT3M
Stop Condition: Backend Error Rate > 5%
복구 Command: sudo tc qdisc del dev eth0 root
```

### 검증 항목

- [ ]  Recommend Latency P95가 SLO(1s)를 초과하는가 (의도된 결과)
- [ ]  Backend가 타임아웃(5초) 후 `AI_RECOMMENDATION_FAILED` 에러를 반환하는가
- [ ]  Backend Error Rate가 SLO(1%)를 위반하는가 (의도된 결과)
- [ ]  Grafana Alert가 발동되는가 (Error Rate > 0.5%)
- [ ]  Discord 알림이 발송되는가
- [ ]  Loki에서 타임아웃 로그가 확인되는가

### 모니터링 포인트

- Grafana: Recommend Latency P95 패널, Backend Error Rate 패널
- Loki: `{container="recommend-app-1"} |= "timeout"`

### 주의사항

- **현재 Recommend ASG가 1대로 운영 중임을 전제로 한다.** Scale-out으로 2대 이상이 되면 ALB가 다른 인스턴스로 트래픽을 분산하여 지연 주입이 무의미해지므로 시나리오 재설계 필요
- 피크 타임 외 시간대에 실행할 것
- 실험 종료 후 반드시 `sudo tc qdisc del dev eth0 root` 복구 명령 실행

---

## 시나리오 4: ASG 인스턴스 종료 (Backend / Recommend)

### 가설

ASG 인스턴스가 종료되더라도 ALB Health Check와 ASG 자동 복구로 SLO를 위반하지 않는다.

### Critical Path 영향 구간

| API | 영향 | 예상 동작 |
| --- | --- | --- |
| Critical Path 전 구간 | 일부 요청 실패 가능 | ALB가 종료된 인스턴스 제외 후 정상 처리 |
| `POST /api/v1/meetings/{meetingId}/votes/{voteId}/submissions` | 투표 제출 중 인스턴스 교체 시 실패 가능 | ALB 재라우팅으로 복구 |
| `GET /api/v2/meetings/{meetingId}/messages` | 채팅 조회 중단 가능 | ALB 재라우팅으로 복구 |
| `GET /api/v1/meetings/{meetingId}/votes/{voteId}/candidates` | Recommend 인스턴스 교체 중 실패 가능 | ALB 재라우팅으로 복구 |

### Steady State

**Backend**

| 지표 | 기준 |
| --- | --- |
| Backend 가용성 | `up{job=~"backend|prod-backend"}` = 1 |
| Backend Error Rate | < 1% |
| Backend Latency P95 | < 500ms |

**Recommend**

| 지표 | 기준 |
| --- | --- |
| Recommend 가용성 | `up{job=~"recommend|prod-recommend"}` = 1 |
| Recommend Error Rate | < 1% |
| Recommend Latency P95 | < 1s |

### AWS FIS 실험 구성

**Backend ASG**

```
Action    : aws:ec2:terminate-instances
Target    : Backend EC2 인스턴스 (태그: Role=backend, 선택 모드: PERCENT(50))
Duration  : PT5M
Stop Condition: Backend Error Rate > 5%
```

**Recommend ASG**

```
Action    : aws:ec2:terminate-instances
Target    : Recommend EC2 인스턴스 (태그: Role=recommend, 선택 모드: PERCENT(50))
Duration  : PT5M
Stop Condition: Backend Error Rate > 5%
```

> `PERCENT(50)`: 전체 인스턴스 중 50%만 종료하여 완전한 서비스 중단 방지
> 

### 검증 항목

**공통**

- [ ]  ALB가 종료된 인스턴스를 즉시 제외하는가
- [ ]  ASG가 새 인스턴스를 자동으로 생성하는가
- [ ]  새 인스턴스가 ALB Target Group에 정상 등록되는가
- [ ]  Prometheus EC2 태그 기반 서비스 디스커버리가 새 인스턴스를 자동 감지하는가

**Backend ASG**

- [ ]  나머지 인스턴스로 트래픽이 정상 분산되는가
- [ ]  인스턴스 교체 중 Backend Error Rate가 SLO(1%) 이내인가

**Recommend ASG**

- [ ]  인스턴스 교체 중 Recommend Error Rate가 SLO(1%) 이내인가
- [ ]  인스턴스 교체 중 Backend Error Rate가 SLO(1%) 이내인가

### 모니터링 포인트

- Grafana: Backend/Recommend 가용성 패널, Traffic 패널, Error Rate 패널
- Loki: `{container="backend-app"} |= "ERROR"`

### 주의사항

- Backend: 인스턴스가 2대 이상인 상태에서 실행할 것
- Recommend: 현재 1대 운영 중이므로 PERCENT(50) 적용 시 사실상 전체 종료. **Scale-out 후 실행 권장**
- 피크 타임 외 시간대에 실행할 것

---

## 시나리오 5: RunPod OCR 서버 다운

### 가설

OCR 서버가 다운되더라도 재시도 큐에 적재되어 복구 후 자동 재처리되며, Critical Path(투표/모임)에는 영향이 없다. 단, 복구 전까지 OCR SLO(가용성 98%)를 위반한다.

### Critical Path 영향 구간

| API | 영향 | 예상 동작 |
| --- | --- | --- |
| `POST /api/v1/meetings/{meetingId}/settlement/receipt/confirm` | 영수증 업로드 후 OCR 트리거 실패 | 5xx 또는 `OCR_FAILED` 상태 반환 |
| `POST /api/v1/meetings/{meetingId}/settlement/ocr` | OCR 처리 실패 | `settlementStatus: OCR_FAILED` |
| `GET /api/v1/meetings/{meetingId}/settlement/progress` | OCR 진행 상태 조회 | `error` 필드에 실패 사유 반환 |
| `GET /api/v1/meetings` | 영향 없음 | 정상 |
| `GET /api/v1/meetings/{meetingId}/votes/{voteId}/candidates` | 영향 없음 | 정상 |

### Steady State

| 지표 | 기준 |
| --- | --- |
| OCR 가용성 | LangSmith 성공률 ≥ 98% |
| OCR Latency P95 | < 10s |
| Backend Error Rate | < 1% |
| Backend Latency P95 | < 500ms |

### 장애 주입

RunPod는 AWS 외부 서비스로 FIS 미지원. 콘솔에서 수동 중지.

```
RunPod 콘솔 → Pod 선택 → Stop
```

### 검증 항목

- [ ]  OCR 요청 실패 시 `settlementStatus: OCR_FAILED`로 상태가 전환되는가
- [ ]  OCR 장애가 모임 조회/투표 API에 영향을 주지 않는가
- [ ]  Backend Error Rate가 SLO(1%) 이내인가
- [ ]  LangSmith에서 트레이스가 끊기는 시점이 확인되는가
- [ ]  Discord Alert가 발송되는가

### 모니터링 포인트

- LangSmith: `moyeobab-ocr` 프로젝트 성공률 확인
- Grafana: Backend Error Rate 패널
- Loki: `{container="backend-app"} |= "OCR" |= "ERROR"`

### 복구

```
RunPod 콘솔 → Pod 선택 → Start
```
