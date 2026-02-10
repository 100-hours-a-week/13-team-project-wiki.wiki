# moyeobab Infrastructure Migration Plan

> **Single Instance → Multi-Instance High Availability Architecture**

| 항목 | 내용 |
|------|------|
| Version | 1.0 |
| 작성일 | 2025-02-10 |
| 작성자 | Felix (DevOps) |
| 리뷰어 | ellim (DevOps) |
| 상태 | Draft |

---

## 1. 개요

### 1.1 현재 아키텍처 (AS-IS)

단일 EC2 인스턴스에 모든 컴포넌트가 배포되어 있다.

- Nginx (Reverse Proxy / Static Files)
- Spring Boot Application Server
- PostgreSQL (Primary Database)
- Redis (사용자 세션/상태 정보 저장)

### 1.2 목표 아키텍처 (TO-BE)

| 컴포넌트 | 마이그레이션 전략 | 설명 |
|----------|------------------|------|
| Traffic Routing | ALB → Route 53 Weighted | Route 53 Weighted Routing을 활용한 Canary 배포로 Old/New 인프라 간 트래픽 비율 조정 |
| Application | Docker + Multi-Instance | Spring Boot 컨테이너화 및 ALB 기반 멀티 인스턴스 배포 |
| PostgreSQL | PgBouncer + CDC | PgBouncer로 Connection Pooling, CDC(Change Data Capture)로 무중단 데이터 동기화 |
| Redis | Replication | Redis Replication을 통한 세션/상태 데이터 동기화 및 전환 |

> **참고:** PostgreSQL은 PgBouncer + Replication 방식도 대안으로 고려 가능하다. 이 경우 Old DB를 Primary, New DB를 Standby로 설정한 뒤 `pg_promote`로 승격시킨다. CDC 대비 설정이 단순하지만 전환 시점에 짧은 다운타임(수 초)이 발생할 수 있다.

### 1.3 마이그레이션 단계 요약

| Phase | 이름 | 핵심 활동 | 위험도 |
|-------|------|----------|--------|
| 1 | 기초 인프라 구성 | New 인프라 프로비저닝 및 기본 설정 | 🟢 Low |
| 2 | 모니터링 연결 | 로그/메트릭 수집 및 Canary 검증 준비 | 🟢 Low |
| 3 | Canary 트래픽 전환 | Route 53 Weighted로 점진적 트래픽 이동 | 🟡 Medium |
| 4 | DB 마이그레이션 | PostgreSQL CDC + Redis Replication 전환 | 🔴 High |
| 5 | 인프라 확장 | 멀티 인스턴스 + DB 이중화 완성 | 🟡 Medium |

---

## 2. Phase 1: 기초 인프라 구성

**목표:** New 환경의 기본 인프라를 프로비저닝하고 애플리케이션이 정상 구동하는지 검증한다.

**예상 소요:** 2~3일 | **위험도:** 🟢 Low

### 2.1 Network & VPC

1. VPC 및 Subnet 구성 (Public/Private Subnet 분리)
2. Security Group 설정 (ALB, Application, DB 계층별 분리)
3. NAT Gateway 설정 (Private Subnet의 외부 통신용)

### 2.2 Application Layer

1. Spring Boot 애플리케이션 Docker 이미지 빌드 및 ECR Push
2. ALB(Application Load Balancer) 생성 및 Target Group 설정
3. ECS Fargate 또는 EC2 인스턴스에 컨테이너 배포
4. Health Check Endpoint 구성 (`/actuator/health`)

### 2.3 Database Layer (초기 설정)

1. New 환경 PostgreSQL 인스턴스 프로비저닝 (RDS 또는 EC2)
2. PgBouncer 설치 및 Connection Pool 구성
3. New 환경 Redis 인스턴스 프로비저닝 (ElastiCache 또는 EC2)
4. 스키마 및 초기 데이터 구조 반영 (DDL 동기화)

### 2.4 DNS 준비

1. Route 53 Hosted Zone 확인 및 Weighted Record 생성 준비
2. 초기 설정: Old 인프라 100% / New 인프라 0%

### 2.5 완료 기준

- New 인스턴스에서 Spring Boot 애플리케이션 정상 기동 확인 (Health Check Pass)
- ALB Target Group Healthy 상태 확인
- PgBouncer를 통한 DB 연결 정상 확인
- Redis 연결 및 기본 동작 검증

---

## 3. Phase 2: 모니터링 연결

**목표:** Canary 배포 전환 전에 이상 징후를 빠르게 감지할 수 있는 모니터링 파이프라인을 구성한다.

**예상 소요:** 1~2일 | **위험도:** 🟢 Low

### 3.1 Logging

1. Application 로그 수집 구성 (CloudWatch Agent 또는 Promtail → Loki)
2. ALB Access Log 활성화 (S3 저장)
3. Nginx Access/Error Log 수집
4. PostgreSQL slow query log 및 PgBouncer 로그 수집

### 3.2 Metrics & Dashboard

1. Prometheus 설치 및 Spring Boot Actuator Metrics Scraping
2. Grafana Dashboard 구성 (Application, DB, Redis, ALB 메트릭)
3. Node Exporter 및 Redis Exporter 연동
4. PgBouncer 메트릭 수집 구성

### 3.3 Alerting

1. Alertmanager 구성 (Slack/Discord Webhook 연동)
2. 핵심 Alert Rule 설정:
   - Error Rate > 1% (5분 이동평균)
   - Response Time P95 > 500ms
   - CPU/Memory 사용률 > 80%
   - DB Connection Pool 고갈 > 90%
   - Redis Memory 사용률 > 80%

### 3.4 완료 기준

- Grafana 대시보드에서 Old/New 인프라 메트릭 동시 확인 가능
- Alert 발송 테스트 완료 (Slack/Discord에 정상 수신)
- Application Log에서 에러 없이 정상 요청 처리 확인

---

## 4. Phase 3: Canary 트래픽 전환

**목표:** Route 53 Weighted Routing을 활용하여 New 인프라로 트래픽을 점진적으로 전환하며, 모니터링을 통해 이상 여부를 실시간 검증한다.

**예상 소요:** 3~5일 (단계별 관찰 포함) | **위험도:** 🟡 Medium

> 이 단계에서는 Old/New 인프라가 모두 **기존 데이터베이스(Old 인스턴스의 PostgreSQL/Redis)를 바라보는 상태**에서 트래픽만 분산한다. 데이터베이스 마이그레이션은 Phase 4에서 진행한다.

### 4.1 Traffic Weight Schedule

| Step | Old (%) | New (%) | 관찰 기간 | Rollback Trigger |
|------|---------|---------|-----------|-----------------|
| 1 | 95% | 5% | 24h | Error Rate > 1% |
| 2 | 80% | 20% | 24h | P95 Latency > 500ms |
| 3 | 50% | 50% | 24~48h | Error Rate > 0.5% |
| 4 | 20% | 80% | 24h | Any anomaly |
| 5 | 0% | 100% | 48h 안정화 | Any anomaly |

### 4.2 Weight 변경 절차

1. Route 53 Weighted Record의 Weight 값 변경 (AWS CLI 또는 Console)
2. TTL을 고려하여 DNS 반영 대기 (권장 TTL: 60초)
3. Grafana 대시보드에서 Old/New 인프라 메트릭 비교 확인
4. Alert 발생 시 즉시 이전 단계로 Rollback

### 4.3 검증 항목 (각 단계별)

- HTTP Status Code 분포 (2xx/4xx/5xx 비율)
- API Response Time (P50, P95, P99)
- Application Error Log 발생 빈도
- DB Connection Pool 사용률 및 Query 응답 시간
- Redis Hit/Miss Rate 및 Latency
- 사용자 세션 정상 유지 여부 (로그인 상태 유지)

### 4.4 Rollback Plan

Rollback은 Route 53 Weight를 Old 100% / New 0%로 변경하는 것으로 즉시 수행 가능하다.

1. Route 53 Weight 변경: New → 0%, Old → 100%
2. DNS TTL 만료 대기 (60초)
3. New 인프라의 에러 원인 분석
4. 수정 후 재배포 및 Phase 3 재시작

### 4.5 완료 기준

- New 인프라 100% 트래픽 상태에서 48시간 이상 안정 운영
- Error Rate < 0.1%, P95 Latency 기존 대비 유사 또는 개선
- Team 전체 Sign-off

---

## 5. Phase 4: 데이터베이스 마이그레이션

**목표:** Old 인스턴스의 PostgreSQL과 Redis 데이터를 New 인프라의 DB로 무중단/최소중단 전환한다.

**예상 소요:** 2~4일 | **위험도:** 🔴 High

### 5.1 PostgreSQL Migration (PgBouncer + CDC)

#### 5.1.1 사전 준비

1. Old PostgreSQL에서 WAL Level 확인 및 `logical`로 변경 (`wal_level = logical`)
2. CDC 도구 선택 및 설치 (Debezium, pglogical 등)
3. New PostgreSQL에 스키마 및 테이블 구조 동기화 (DDL 전체 복제)
4. 초기 데이터 복제 (`pg_dump`/`pg_restore` 또는 Initial Snapshot)

#### 5.1.2 CDC 동기화 및 전환

1. CDC Connector 시작 → Old DB의 변경사항을 실시간으로 New DB에 반영
2. Replication Lag 모니터링 (Grafana 대시보드 확인)
3. Lag이 0에 수렴하면 전환 준비 완료
4. 애플리케이션 DB 연결 전환 (PgBouncer 설정 변경으로 무중단 전환 가능)
5. 전환 후 데이터 정합성 검증 (Row Count, Checksum 비교)

**PgBouncer PAUSE/RESUME을 활용한 무중단 전환 절차:**

1. `PgBouncer PAUSE` → 진행 중인 쿼리 완료 대기
2. PgBouncer backend DB 설정을 New DB로 변경
3. `PgBouncer RESUME` → 새 연결은 New DB로 연결

#### 5.1.3 참고: PgBouncer + Replication 방식

CDC 대신 PostgreSQL Native Streaming Replication을 사용하는 방법도 고려할 수 있다. Old DB를 Primary, New DB를 Standby로 설정한 후 `pg_promote`로 Standby를 Primary로 승격시킨다. CDC 방식 대비 설정이 단순하지만, 전환 시점에 짧은 다운타임(수 초)이 발생할 수 있다.

### 5.2 Redis Migration (Replication)

#### 5.2.1 전환 절차

1. New Redis 인스턴스를 Old Redis의 Replica로 구성 (`REPLICAOF` 명령)
2. Replication 상태 확인 (`INFO replication`으로 `master_link_status:up` 검증)
3. Replication Lag 확인 (`master_repl_offset` 비교)
4. Lag 0 확인 후 New Redis에서 `REPLICAOF NO ONE` 실행 (독립 Master로 승격)
5. 애플리케이션 Redis 연결 정보를 New Redis로 변경
6. 세션/상태 데이터 정상 유지 확인

#### 5.2.2 주의사항

- `REPLICAOF NO ONE` 실행부터 애플리케이션 연결 전환까지의 시간 차이를 최소화해야 함 (세션 유실 방지)
- Redis Sentinel이나 Cluster 사용 시 추가 구성 필요
- 전환 전 Redis 데이터의 TTL 정책 확인 필수

### 5.3 완료 기준

- New 인프라의 PostgreSQL/Redis에서 모든 애플리케이션 기능 정상 동작
- 데이터 정합성 검증 완료 (PostgreSQL Row Count/Checksum, Redis Key Count)
- Old DB 연결 완전 제거 후 24시간 안정 운영 확인
- 사용자 세션 정상 유지 확인

---

## 6. Phase 5: 인프라 확장

**목표:** 멀티 인스턴스 및 데이터베이스 이중화를 통해 고가용성 아키텍처를 완성한다.

**예상 소요:** 3~5일 | **위험도:** 🟡 Medium

### 6.1 Application Multi-Instance

1. ALB Target Group에 추가 인스턴스 등록 (Minimum 2개 인스턴스)
2. Auto Scaling Policy 구성 (CPU/Memory 기반)
3. Rolling Update 배포 전략 설정
4. Session Affinity 확인 (Redis 기반 세션이므로 Sticky Session 불필요)

### 6.2 PostgreSQL 이중화

1. Standby(Read Replica) 인스턴스 구성 (Streaming Replication)
2. PgBouncer에서 Read/Write 분리 구성 (Primary: Write, Replica: Read)
3. Failover 시나리오 테스트 (`pg_promote` 및 PgBouncer 전환)
4. 백업 전략 수립 (`pg_basebackup` + WAL Archiving)

### 6.3 Redis 이중화

1. Redis Sentinel 구성으로 자동 Failover 구현
2. Master-Replica 구조 구성 (Minimum 1 Replica)
3. Sentinel Failover 테스트 수행
4. Application의 Redis 연결을 Sentinel-aware로 변경

### 6.4 Load Test

1. k6 부하 테스트 실행 (멀티 인스턴스 환경 검증)
2. DB Failover 시나리오 테스트
3. Redis Failover 시나리오 테스트
4. 인스턴스 장애 시 Auto Scaling 확인

### 6.5 완료 기준

- Multi-Instance 환경에서 k6 부하 테스트 통과
- DB/Redis Failover 시나리오 테스트 성공 (자동 복구 확인)
- Auto Scaling 정상 동작 확인
- Old 인프라 완전 종료 및 리소스 정리

---

## 7. Rollback 전략 및 위험 관리

### 7.1 Phase별 Rollback 방법

| Phase | Rollback 방법 | RTO | 데이터 손실 위험 |
|-------|--------------|-----|-----------------|
| Phase 1 | 인프라 삭제 후 재구성 | N/A | None |
| Phase 2 | 모니터링 에이전트 제거 | N/A | None |
| Phase 3 | Route 53 Weight → Old 100% | ~60초 (TTL) | None |
| Phase 4 | PgBouncer → Old DB로 재연결, Redis → Old Redis로 재연결 | ~5분 | CDC Lag 분만 허용 |
| Phase 5 | 인스턴스 수 축소 / 이전 구성 복원 | ~10분 | None |

### 7.2 Risk Matrix

| 위험 | 영향도 | 완화 방안 |
|------|--------|----------|
| DNS 캐싱으로 인한 트래픽 지연 전환 | 🟡 Medium | Route 53 TTL을 60초로 설정, 전환 전 TTL 만료 대기 |
| CDC Replication Lag으로 데이터 불일치 | 🔴 High | Lag 모니터링 및 0 수렴 확인 후에만 전환 진행 |
| Redis 전환 시 세션 유실 | 🟡 Medium | REPLICAOF NO ONE 후 즉시 연결 전환, 시간 차 최소화 |
| PgBouncer 설정 오류로 연결 장애 | 🔴 High | 사전 Staging 환경에서 PAUSE/RESUME 테스트 완료 |
| 멀티 인스턴스 배포 시 세션 불일치 | 🟢 Low | Redis 기반 세션으로 Sticky Session 불필요, 이미 해결 |

---

## 8. Pre-Migration Checklist

| ✅ | 항목 | 담당 |
|----|------|------|
| ☐ | 모든 인프라 IaC(Terraform/CDK) 코드 리뷰 완료 | Felix / ellim |
| ☐ | Staging 환경에서 전체 마이그레이션 리허설 완료 | Felix |
| ☐ | PostgreSQL Full Backup 완료 및 복원 테스트 | Felix / ellim |
| ☐ | Redis RDB/AOF Snapshot 백업 | Felix |
| ☐ | Docker Image Build & Push 성공 확인 | Felix |
| ☐ | Monitoring Dashboard 구성 및 Alert 테스트 | Felix |
| ☐ | Rollback 절차서 작성 및 팀 공유 | Felix / ellim |
| ☐ | Team 전체 마이그레이션 일정 공유 및 Sign-off | All |

---