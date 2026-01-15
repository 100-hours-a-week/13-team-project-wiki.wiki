# 4단계: Docker 컨테이너화 배포

---

# 1. Docker 도입 전략 설명서

## 1.1 서비스 개요

### **1.1.1 서비스 소개 및 MAU 설정**

본 서비스는 유저의 취향과 위치 데이터를 정밀하게 분석하여 최적의 맛집을 제안하고, 실시간 투표를 통해 그룹 내 의사결정을 돕는 **데이터 기반 음식점 추천 서비스**입니다.

시장 내 음식점 추천 서비스인 '캐치테이블'의 초기 성장 지표와 현재 MAU 사이의 중간 지점을 벤치마킹하여, 저희 서비스의 **MAU도 100만**으로 가정하고 설계하였습니다.

### **1.1.2 트래픽 특성**

음식점 추천 서비스의 특성상, **점심·저녁·이벤트 시간대에 트래픽이 급증**하는 특성이 있습니다.

---

## 1.2 Docker 도입 이유

저희는 100만 유저에게 안정적으로 서비스를 제공하기 위해, 점심·저녁·이벤트 시간대의 트래픽 급증 문제 해결에 주목했습니다.

### 1.2.1 스파이크 트래픽을 즉시 방어하는 '확장성'

접속자가 한꺼번에 몰릴 때, 인프라의 대응 속도는 곧 서비스 생존과 직결됩니다.

- 더 빠른 가동 속도: 가상 머신(VM)은 부팅에 29.3초가 소요되는 반면, 컨테이너는 단 1.1초 만에 서비스를 시작합니다. (컨테이너는 os를 추가로 구동하지 않고 프로세스를 띄우는 방식 )
- 트래픽이 치솟는 시점에 VM 기반은 대응 서버를 띄우는 동안 이미 대기 열이 쌓여 서버가 마비될 수 있지만, 컨테이너는 실시간으로 감지하여 즉각적으로 수십 개의 인스턴스를 추가 투입할 수 있습니다.

### 1.2.2 가용 영역(AZ) 간의 유연한 부하 분산

다중 가용 영역에 EC2를 배치한 경우, 특정 영역의 부하가 심해지면 자원을 이동시켜야 합니다.

- 이동 지연 시간 (Migration Latency): 부하를 재배치하거나 이동할 때 발생하는 지연 시간이 VM은 200~450ms이지만, 컨테이너는 50ms 미만입니다.
- 실전 적용: 점심시간에 특정 지역(AZ)의 맛집 검색 트래픽이 몰려 해당 EC2가 불안정해지면, 컨테이너 오케스트레이터는 4~9배 더 빠르게 부하를 다른 영역으로 분산시켜 전체 서비스 안정성을 유지합니다.

<img width="1248" height="526" alt="image" src="https://github.com/user-attachments/assets/5c2f1906-54c4-40a1-ad48-fa596362bebd" />


**Damarapati, A.** (2025). **Containers vs. Virtual machines: Understanding the shift to Kubernetes.** *World Journal of Advanced Engineering Technology and Sciences*, *15*(1), 852-861.

---

## 1.3 컨테이너화 범위

| 컴포넌트 | 컨테이너화 여부 |
| --- | --- |
| Spring Boot | 컨테이너화 |
| Redis | ElastiCache 사용 |
| Frontend | S3 + CloudFront 사용 |
| Database | RDS 사용 |
| AI | RunPod 사용 |

## 1.4 인프라 구성

### 1.4.1 EC2 타입: Burstable unlimited

- 선정 이유:

### 1.4.2 2개의 가용 영역

- **과부하로 인한 연쇄 장애 방지**: 대규모 트래픽 폭주로 한쪽 AZ의 서버가 뻗더라도, 물리적으로 격리된 다른 AZ의 서버가 즉시 트래픽을 이어받아 서비스 전체가 먹통이 되는 '셧다운'을 막아줍니다.
- **자동 우회를 통한 가용성 유지**: 특정 데이터 센터의 네트워크 장애나 하드웨어 결함 발생 시, 로드밸런서가 정상적인 AZ로만 트래픽을 자동 우회시켜 사용자는 장애를 느끼지 못하게 합니다.
- **단일 장애점(SPOF) 제거**: 모든 자원을 한 바구니에 담지 않음으로써, 예기치 못한 국지적 사고가 비즈니스 전체의 중단으로 번지는 치명적인 위험을 근본적으로 차단합니다.
- **대규모 장애 시의 생존 전략**: 트래픽 스파이크 상황에서 발생하는 예측 불가능한 인프라 이슈에 대응하기 위한 최소한의 안전장치이자 비즈니스 연속성을 위한 핵심 설계입니다.

### 1.4.3 ALB 단독 사용

- 관리 부담이 있는 Nginx의 SPOF 위험을 줄이고자 하였고 Nginx 의 로컬 캐시 기능은 Redis로 대체가능하며 고가용성이 보장되는 ALB 를 단독으로 사용해도 되겠다고 판단하였습니다.

## 1.5 배포 전략

### Blue-Green 무중단 배포

### 1. "새벽에 배포하고, 점심에 터질 때"를 위한 보험

- **상황:** 새벽 3시에 배포가 끝났을 때는 사용자가 없어 조용합니다. 하지만 진짜 검증은 트래픽이 몰리는 오전 11시 30분(점심 직전)에 시작됩니다.
- **전략:** **Blue-Green**은 새벽에 배포를 마쳤어도 Blue **환경을 그대로 남겨두고 퇴근**할 수 있습니다. 점심에 문제가 터지면 그냥 버튼 하나로 새벽 배포 상태로 빠르게 전환이 가능합니다.

### 2. "사람의 실수"를 방어하는 환경 격리

- **상황:** 새벽 배포는 담당자가 가장 피곤하고 집중력이 떨어지는 시간입니다. 설정 실수 하나가 치명적일 수 있습니다.
- **전략:** 실서버를 건드리는 게 아니라 **독립된 Green 환경**에 먼저 올리는 방식이라, 새벽에 실수로 환경 변수를 잘못 넣거나 Redis 연결 설정을 틀려도 실제 사용자에게는 장애가 가지 않습니다. "완벽한 사전 테스트"로 사람의 실수를 방어할 수 있다고 판단했습니다.

### 3. "예열(Pre-warming)"된 상태로 피크 타임 맞이

- **상황:** 음식점 추천 서비스는 점심시간이 되면 트래픽이 수직으로 상승합니다.
- **전략:** 배포 직후에 인스턴스가 막 생성되거나 초기화 중이라면 이 급증하는 트래픽을 감당하지 못하고 뻗을 수 있습니다. Blue-Green은 새벽에 **이미 100% 용량으로 셋팅을 끝내놓은 Green 환경**으로 전환하는 것이기에, 점심 트래픽을 받아낼 충분한 준비가 가능합니다.

## 1.6 이미지

- 이미지 캐싱 전략
    - 
- 이미지 레지스트리: ECR
    - 

| 항목 | 도입 전 (JAR) | 도입 후 (Docker) |
| --- | --- | --- |
| 배포 시간 |  |  |
| 롤백 시간 |  |  |
| 환경 일관성 |  |  |
| 자동 복구 |  |  |

---

## 2. 컨테이너 구조 다이어그램

### 2.1 전체 아키텍처

```mermaid
graph TB
    %% Styles
    classDef public fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef private fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef database fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    classDef external fill:#f5f5f5,stroke:#212121,stroke-dasharray: 5 5;

    %% External
    User((사용자)) --> R53[Route 53]
    R53 --> CF[CloudFront/S3]
    R53 --> ALB

    subgraph VPC ["AWS VPC (Seoul Region)"]
        direction TB
        
        %% 1. Internet Gateway (Top)
        IGW[Internet Gateway]

        %% 2. Public Subnet (Upper Layer)
        subgraph Public_Zone ["Public Subnet"]
            direction LR
            ALB[ALB: SSL 종료 & 부하분산]
            NAT[NAT Gateway]
        end

        %% 3. Private Subnets (Middle Layer)
        subgraph Private_Subnet_A ["Private Subnet A (AZ-A)"]
            W1["WAS Container"] --> R1["Redis Container"]
        end

        subgraph Private_Subnet_B ["Private Subnet B (AZ-B)"]
            W2["WAS Container"] --> R2["Redis Container"]
        end

        %% 4. Database Subnet (Bottom Layer)
        subgraph Private_DB_Zone ["Private DB Subnet"]
            RDS[(RDS Multi-AZ)]
        end

        %% --- Layout Positioning (Forces Public > Private > DB) ---
        IGW --- Public_Zone
        Public_Zone --- Private_Subnet_A
        Public_Zone --- Private_Subnet_B
        Private_Subnet_A --- Private_DB_Zone
        Private_Subnet_B --- Private_DB_Zone

        %% --- Logic Flows ---
        ALB ==>|8080| W1
        ALB ==>|8080| W2
        
        W1 -.-> RDS
        W2 -.-> RDS

        %% Internet Access for Private
        Private_Subnet_A -.-> NAT
        Private_Subnet_B -.-> NAT
        NAT --- IGW
    end

    IGW --- ECR[AWS ECR]

    %% Apply Styles
    class Public_Zone public;
    class Private_Subnet_A,Private_Subnet_B private;
    class Private_DB_Zone database;
    class ECR,User external;
```

### 2.2 EC2 내부 컨테이너 구조

```mermaid
graph TB
    subgraph EC2_Instance ["EC2 Host"]
        direction TB
        
        subgraph Docker_Network ["Docker Network"]
            direction LR
            
            Nginx["<b>Nginx Container</b><br/>Port 80"]
            WAS["<b>WAS Container</b><br/>Port 8080"]
            Redis["<b>Redis Container</b><br/>Port 6379"]
            
            %% 컨테이너 간 논리적 흐름
            Nginx -.-> WAS
            WAS -.-> Redis
        end
    end
```

### 2.3 단일 컨테이너 운영 결정

- 같은 EC2 내 컨테이너 복제는 처리량 증가와 무관
- 향후 분리 검토 예정
---

## 3. 기술 구성 명세

### 3.1 컨테이너 이미지 명세

| 컨테이너 | 베이스 이미지 | 역할 |
| --- | --- | --- |
| nginx-proxy | nginx:1.25-alpine |  |
| was | eclipse-temurin:17-jre-alpine |  |
| redis-cache | redis:7.0-alpine |  |

### 3.2 리소스 할당 명세

| 컨테이너 | CPU Limit | Memory Limit | 비고 |
| --- | --- | --- | --- |
| nginx-proxy |  |  |  |
| was |  |  |  |
| redis-cache |  |  |  |

### 3.3 포트 및 네트워크 명세

| 컨테이너 | 내부 포트 | 외부 노출 | 접근 경로 |
| --- | --- | --- | --- |
| nginx-proxy | 80 | 80 (Host) | ALB → EC2:80 |
| was | 8080 | 미노출 | Nginx → was:8080 |
| redis-cache | 6379 | 미노출 | WAS → redis:6379 |

### 3.4 환경 변수 명세

| 변수명 | 컨테이너 | 설명 |
| --- | --- | --- |
| SPRING_PROFILES_ACTIVE | was |  |
| JAVA_OPTS | was |  |
| DB_HOST | was |  |
| REDIS_HOST | was |  |
| ... |  |  |

### 3.5 볼륨 마운트 명세

| 호스트 경로 | 컨테이너 경로 | 용도 |
| --- | --- | --- |
| ./logs | /var/log/app | 로그 영속화 |
| ./nginx/nginx.conf | /etc/nginx/nginx.conf | 설정 파일 |

### 3.6 헬스 체크 명세

| 대상 | 체크 주체 | 엔드포인트 | 간격 | 실패 임계값 |
| --- | --- | --- | --- | --- |
| EC2 | ALB | /health |  |  |
| WAS | Docker | /actuator/health |  |  |

---

## 4. 추가 자료

### 4.1 Docker Compose 파일

```yaml
version: '3.8'

services:
  nginx-proxy:
    # 설정 작성

  was:
    # 설정 작성

  redis-cache:
    # 설정 작성

networks:
  app-network:
    driver: bridge

```

### 4.2 Nginx 설정 파일

```
# 설정 작성

```

### 4.3 Dockerfile (Spring Boot)

```docker
# 설정 작성

```

### 4.4 트래픽 폭증 대응 전략

### 예방 (오토스케일링)

- 예측형 스케일링 스케줄
- 반응형 스케일링 조건

### 복구 (모니터링)

- 모니터링 지표
- 알람 설정
- 장애 시나리오별 대응

----

<img width="691" height="537" alt="image" src="https://github.com/user-attachments/assets/89b4d310-f001-43fd-82f7-33c5b7293fa6" />

## 멀티 AZ(Multi-Availability Zone)

### 1. 우리 서비스의 트래픽 구조

- MAU 100만 규모
- 사용 패턴이 분산형이 아니라 **시간 집중형**
- 대부분의 사용자가 **점심·저녁 피크 타임**에 몰림

**예상 피크 타임**

- 점심: 11:30 ~ 13:30 (2시간)
- 저녁: 17:30 ~ 21:00 (3시간 30분)

→ 전체 트래픽과 핵심 액션(채팅, 이벤트, 참여)이 **짧은 시간에 집중**됨

### 2. 장애 발생 시 사용자 행동 특성

- 세션이 끊기면 재진입을 포기하는 비율이 높음
- 채팅이 불가능하면 즉시 이탈로 이어짐

채팅, 이벤트, OCR, 추천 등 주요 기능은 **짧은 체류시간**을 전제로 사용되며, 사용자는 대부분 목적성으로 잠깐 접속함.

따라서 장애가 접속 시점과 겹치면 복구를 기다리지 않고 이탈하며, 짧은 장애도 **대규모 동시 이탈**로 확대될 수 있음.

### 3. SLA 관점에서 단일 AZ는 충분하지 않음

| 가용성 | 월 허용 다운타임 |
| --- | --- |
| 99.5% | 약 **3시간 36분** |
| 99.95% | 약 **21분** |
- 99.5%는 **저녁 피크 전체가 중단될 수 있는 수준**
- 허용 다운타임이 피크 시간에 집중되면 체감 장애는 더 커짐

→ **AZ 장애를 전제로 설계하지 않으면 리스크를 감당하기 어려움**

### 4. Multi-AZ를 선택하는 이유

- AZ 단위 장애가 발생해도 **다른 AZ에서 서비스가 지속**되어야 함
- 트래픽이 다른 AZ로 유지되어 **사용자 영향이 최소화**되어야 함
    
    → 결과적으로 사용자는 장애를 거의 인지하지 않음
    

## 3티어 아키텍처

### 1. 외부 노출 면적 최소화

- Public Subnet에는 **ALB(+NAT)**만 두고, App/DB/Redis는 Private Subnet에 둠
- 인터넷에서 직접 접근 가능한 대상은 ALB로 고정되고, 나머지는 구조적으로 숨겨짐

→ 취약점 스캔 및 직접 침투 경로가 크게 줄어듦

### 2. 침해 시 피해 범위 축소

우리 서비스는 채팅/세션/미읽음/이벤트 카운터처럼 상태 의존 기능이 많고, 사용자 로그 등 민감 데이터를 보유함.

따라서 “한 번 뚫리면 전체가 무너지는 구조”를 피해야 함.

- 3티어는 통신 경로를 강제로 단순화함
    - 외부 → ALB → App
    - App → (필요 시) Redis/DB
    - DB/Redis는 App 외 접근 금지
- App 서버가 침해되더라도 DB/Redis 접근은 허용된 포트/대상/자격증명을 모두 통과해야 함

→ 횡적 이동과 데이터 유출 가능성을 낮춤

### 3. 운영 표준화와 복구 속도 개선

계층이 분리되면 장애 발생 시 “어디를 격리/교체할지”가 명확해짐.

- 의심 App 인스턴스는 격리 SG 적용으로 빠르게 차단함
- App은 교체/스케일아웃으로 복구함(무상태 전제)
- DB/Redis는 접근 경로가 제한되어 2차 피해를 줄이기 쉬움

→ 결과적으로 장애 영향 범위를 줄이고, 복구 판단과 조치가 단순해짐

## 4. 3티어 아키텍처 선택

3티어 아키텍처는 우리 서비스에서 외부 노출 최소화, 침해 확산 차단, 빠른 격리/복구를 동시에 만족시키는 기본 구조임.

즉, 실시간 기능과 민감 로그 특성을 고려하면 3티어 분리는 운영 리스크를 감당 가능한 수준으로 낮추기 위해 필요한 설계임.

또한 보안은 어떤 서비스에서든 중요한 요구사항이지만, 우리 서비스는 사용자 로그 등 민감 데이터를 직접 보유하고 있어 침해 시 영향도가 더 큼.

따라서 “사후 대응” 중심이 아니라, 네트워크 경계에서 접근 경로를 최소화하고 계층을 분리하는 구조적 방어를 적용함.