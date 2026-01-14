# 4단계: Docker 컨테이너화 배포

---

# 1. Docker 도입 전략 설명서

## 1.1 서비스 개요

### **1.1.1 서비스 소개 및 MAU 설정**

본 서비스는 유저의 취향과 위치 데이터를 정밀하게 분석하여 최적의 맛집을 제안하고, 실시간 투표를 통해 그룹 내 의사결정을 돕는 **데이터 기반 음식점 추천 서비스**입니다.

시장 내 음식점 추천 서비스인 '캐치테이블'의 초기 성장 지표와 현재 MAU 사이의 중간 지점을 벤치마킹하여, 저희 서비스의 **MAU도 100만**으로 가정하고 설계하였습니다.

### **1.1.2 트래픽 특성**

음식점 추천 서비스의 특성상, **점심 및 저녁 시간대에 트래픽이 증가하는 특성**이 있습니다.

---

## 1.2 Docker 도입 이유

점심과 저녁에 집중되는 급격한 피크 타임 트래픽 속에서도 100만 유저에게 끊김 없는 가용성을 제공하기 위해, **자원 격리**와 **성능 효율성**이 검증된 컨테이너화 전략을 채택했습니다. 이는 단순히 관리의 편의성을 넘어, 실제 벤치마크 지표가 증명하는 최적의 선택입니다.

### **1.2.1 자원 격리 및 높은 처리 성능 (CPU Utilization)**

단순 JAR 실행이나 기존 VM 방식과 달리, Docker는 커널 수준의 자원 격리를 통해 오버헤드를 최소화하고 시스템 자원을 최대한 활용합니다.

- **높은 처리량 확보**: 성능 테스트 결과, 동일한 CPU 사용률 대비 컨테이너 환경(Container)이 VM 환경보다 더 높은 TPS(Transactions Per Second)를 처리할 수 있음을 확인했습니다.
- **부하 한계치 확장**: VM은 약 120,000 TPS 부근에서 한계에 도달하는 반면, 컨테이너 환경은 **160,000 TPS 이상의 고부하 상황**에서도 안정적인 CPU utilization 곡선을 유지하며 더 많은 요청을 수용합니다.
- 아래 사진은 container 사용 유무에 따른 CPU 활용율 차이를 보여줌
    
    <img width="500" height="225" alt="image" src="https://github.com/user-attachments/assets/3ac4e054-258c-400f-996e-d714b1503336" />
    

### **1.2.2 낮은 지연 시간 유지 (Latency Mean-Write)**

피크 타임에 유저가 체감하는 서비스 품질은 응답 속도에 결정됩니다.

- **지연 시간 안정화**: 트래픽이 증가할수록 VM 환경의 응답 지연(Latency)은 10ms 이상으로 가파르게 상승하지만, 컨테이너 환경은 동일 부하 조건에서 **약 50% 수준인 5~6ms대의 낮은 지연 시간**을 유지합니다.
- **부하 전이 차단**: 특정 WAS 컨테이너에 부하가 집중되더라도 `cgroups`를 통한 자원 제한으로 인해 호스트 OS나 다른 컴포넌트의 성능을 저하시키지 않고 개별 서비스의 가용성을 보장합니다.
- 아래 사진은 container 사용 유무에 따른 지연율 차이를 보여줌
    
    <img width="500" height="224" alt="image" src="https://github.com/user-attachments/assets/032c93a1-01bd-4045-bfc4-384b58f5ec2f" />
    

### **1.2.3 환경 일관성 및 신속한 수평 확장 (Scale-out)**

100만 유저의 피크 트래픽에 대응하기 위해서는 서버 자원의 즉각적인 확장이 필요합니다.

- **배포 신뢰성**: "내 로컬에선 됐는데 서버에선 안 된다"는 의존성 문제를 이미지 단위 패키징으로 해결하여, 배포 속도와 신뢰성을 획기적으로 높였습니다.
- **Scale-out 최적화**: 가벼운 컨테이너 기반 배포는 이미지 가용성이 확보된 상태에서 JAR 직접 실행보다 더 빠르게 인스턴스를 증설할 수 있어, 예측 불가능한 트래픽 급증에도 유연하게 대처할 수 있습니다.

*사진 자료 출처:(논문)**Performance evaluation of containers and virtual machines when running Cassandra workload concurrently**

---

## 1.3 컨테이너화 범위

| 컴포넌트 | 컨테이너화 여부 |
| --- | --- |
| Spring Boot | 컨테이너화 |
| Redis | 컨테이너화 |
| Frontend | S3 + CloudFront 사용 |
| Database | RDS 사용 |
| AI | RunPod 사용 |

## 1.4 인프라 구성

- EC2 타입: Burstable unlimited
    - 선정 이유:
- AZ 분리: 2개 AZ, EC2 2대로 선정 하였으며 이유는 아래와 같습니다.
    - **과부하로 인한 연쇄 장애 방지:** 대규모 트래픽 폭주로 한쪽 AZ의 서버가 뻗더라도, 물리적으로 격리된 다른 AZ의 서버가 즉시 트래픽을 이어받아 서비스 전체가 먹통이 되는 '셧다운'을 막아줍니다.
    - **자동 우회를 통한 가용성 유지:** 특정 데이터 센터의 네트워크 장애나 하드웨어 결함 발생 시, 로드밸런서가 **정상적인 AZ로만 트래픽을 자동 우회**시켜 사용자는 장애를 느끼지 못하게 합니다.
    - **단일 장애점(SPOF) 제거:** 모든 자원을 한 바구니에 담지 않음으로써, 예기치 못한 국지적 사고가 비즈니스 전체의 중단으로 번지는 치명적인 위험을 근본적으로 차단합니다.
    - **대규모 장애 시의 생존 전략:** 트래픽 스파이크 상황에서 발생하는 예측 불가능한 인프라 이슈에 대응하기 위한 **최소한의 안전장치이자 비즈니스 연속성을 위한 핵심 설계**입니다.
- ALB 를 단독으로 사용한 이유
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

# 서비스 인프라 아키텍처 설계 분석 및 결정

## 1. 비즈니스 및 기술적 요구사항

- 외부 사용자 접근 관리: 불특정 다수의 사용자가 원활하게 서비스에 접속할 수 있는 환경 필요
- 사용자 인증 및 보안: OAuth 기반 로그인 연동 및 사용자 식별 정보, 인증 토큰의 안전한 관리
- 데이터 무결성 및 로깅: 사용자 행동 로그 및 민감 데이터를 신뢰성 있게 저장하고 보호
- 외부 통신 필수성: OAuth 인증 서버 및 다양한 외부 API 호출을 위한 아웃바운드 통신 환경 필요

## 2. 아키텍처 대안 분석 및 비교

A: 단일 계층(Single-Tier) 구성

- 특징: 모든 구성 요소(Web, App, DB)를 하나의 서브넷 또는 인스턴스에 배치
- 운영 편의성: 구성이 단순하고 초기 구축 속도가 빠름
- 구조적 한계:
    - 웹 서버 침해 시 DB와 모든 사용자 식별 정보가 즉시 노출됨
    - 외부 API 호출을 위해 인터넷을 열 경우 DB 보안 취약성이 극도로 높아짐

B: 다계층(3-Tier) 분리 구성 (채택)

- 구조적 특징: 네트워크 성격에 따라 Public - Private(App) - Private(Data)로 서브넷을 물리적 격리
- 전략적 이점:
    - 방어 계층화: 웹 서버가 침해되더라도 App/Data 계층으로의 접근을 네트워크 단에서 단계별 차단
    - 통제된 외부 연동: DB는 완전 격리하되, App 서버만 NAT Gateway를 통해 필요한 외부 API와 안전하게 통신
    - 자원 최적화: 각 계층의 부하 특성에 맞춰 독립적인 리소스 확장 및 유연한 유지보수 가능

## 3. 최종 아키텍처 설계 근거

### Public 계층: **외부 트래픽 수용 및 아웃바운드 통로**

- 설계: 인터넷 게이트웨이와 연결된 Public 서브넷에 ALB(Application Load Balancer) 및 NAT Gateway 배치
- 근거: 외부 사용자의 요청을 수용(ALB)함과 동시에, 내부 Private 서버들이 외부 API(OAuth 등)와 통신할 수 있는 단일 통로(NAT Gateway)를 제공합니다. 이를 통해 실제 서버들의 IP는 감추면서도 필요한 외부 연동은 안전하게 수행합니다.

### Private App 계층: 비즈니스 로직 보호 및 외부 API 연동

- 설계: 애플리케이션 서버를 배치하고 NAT Gateway를 통해 제한된 아웃바운드 통신만 허용
- 근거: 우리 서비스의 핵심인 OAuth 인증 처리가 발생하는 구간입니다. 직접적인 외부 접속은 차단하되, NAT Gateway를 통해 인증 서버에 안전하게 접근합니다. 사용자 식별 정보 및 토큰 처리 로직이 외부와 격리된 환경에서 수행되므로 데이터 탈취 위협을 크게 낮춥니다.

### Private Data 계층: 핵심 데이터 자산의 최심단 격리

- **설계**: 외부 인터넷 및 NAT Gateway와의 통신조차 불필요한 독립적인 Private 서브넷에 데이터베이스(DB) 배치
- 근거: 사용자 개인정보 및 행동 로그가 저장되는 최중요 구간입니다. App 계층과도 서브넷을 분리하여, 설령 App 서버가 침해당하더라도 DB까지 도달하기 위해 별도의 네트워크 장벽(보안 그룹 및 NACL)을 통과해야 하도록 구축했습니다.

## 4. 결론 및 기대 효과

우리 서비스는 OAuth 인증 체계와 민감한 사용자 로그를 관리해야 하는 핵심 요구사항을 가지고 있습니다. 따라서 보안 사고 시 피해 범위를 물리적으로 한정하고 ALB와 NAT Gateway를 통해 인/아웃바운드 트래픽을 정교하게 통제할 수 있는 3계층(3-Tier) 분리 구조를 최종 인프라 모델로 결정하였습니다.

# 서비스 인프라 아키텍처: 외부 통신 및 관리 설계 분석

## 1. 비즈니스 및 기술적 요구사항

- 외부 통신 필수성: OAuth 인증 서버 및 다양한 외부 API 호출을 위한 아웃바운드 통신 환경 필요

### 2. 외부 통신을 위한 대안 분석 및 비교

- NAT Gateway, NAT Instance, VPC Endpoint
- 우리서비스 nat로 바로 외부로 나가는 요청은 별로 안큼 텍스트 위주
- NAT Gateway
    - AWS에서 제공하는 완전 관리형 NAT 서비스
    - 관리형이기 때문에 특별히 관리가 필요없음
    - 시간당 비용이 큼, 30일 기준 약 6만원 정도
    - 데이터 처리 비용도 있음
    - 우리 가용 영역 2개라 2개 설치 고려 안정성을 위해 가용 영역을 두개 뒀으면 가용 영역당 nat
- NAT Instance
    - 인스턴스 2개 필요
    - 인스턴스 용량 확인 필요
- VPC Endpoint
    - 이거 S3, Dynamodb 무료 였음 → S3 쓰니깐 의미있지만 외부 API 요청에 대처 되는지 확인만 하셈