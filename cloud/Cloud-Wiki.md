# 맛침반 Cloud Wiki

## 목차

- [단계별 확장 로드맵](#단계별-확장-로드맵)
- [마일스톤](#마일스톤)

## 단계별 확장 로드맵

### [1단계: Big Bang 방식 수작업 배포 설계](./design/stage-1-bigbang)

### [2단계: CI(지속적 통합) 파이프라인 구축 설계](./design/stage-2-ci)

### [3단계: CD(지속적 배포) 파이프라인 구축 설계](./design/stage-3-cd)

### [4단계: Docker 컨테이너화 배포](./design/stage-4-container)

## 마일스톤

### [M1] 빅뱅 배포 구현 (VM 환경 기반 구축)

**목표:** VM(가상머신) 환경에서 애플리케이션을 수동으로 배포하고 실행하는 초기 배포 구조를 구현합니다. 서버 프로비저닝부터 애플리케이션 실행까지 전체 배포 흐름을 경험하고 문서화합니다.

- [EC2 인스턴스 생성 및 보안 그룹 설정](./milestone/m1/ec2-sg-setup)

- [애플리케이션 의존성 설치 및 환경 구성 완료](./milestone/m1/app-dependency-env)

- [애플리케이션 정상 실행 및 접속 확인](./milestone/m1/app-execution-check)

- [배포 과정 문서화 완료](./milestone/m1/deployment-documentation)

- [도메인 확정 및 Nginx SSL 인증서 발급 및 적용 (Let’s Encrypt/Certbot)](./milestone/m1/domain-nginx-ssl)

### [M2] 빅뱅 배포용 CI/CD 파이프라인 구현

**목표:** 빅뱅 배포를 자동화하기 위한 기본 CI/CD 파이프라인을 구현합니다. 코드 푸시 시 자동 빌드, 테스트, 배포가 이루어지는 기본 자동화 흐름을 구축합니다.

- [FE 빌드 및 테스트 자동화 파이프라인 구현](./milestone/m2/fe-ci-pipeline)

- [BE 빌드 및 테스트 자동화 파이프라인 구현](./milestone/m2/be-ci-pipeline)

- [VM 환경으로 자동 배포 스크립트 작성](./milestone/m2/vm-deploy-script)

- [파이프라인 정상 동작 검증](./milestone/m2/pipeline-verification)

- [CheckStyle 설정 오류](./milestone/m2/checkstyle-fix.md)

- [SpotBugs 설정 완화](./milestone/m2/spotbugs-relaxation.md)

### [M3] IaC를 활용한 인프라 변환 (Terraform)

**목표:** 수동으로 생성한 인프라(VPC, EC2, Security Group)를 IaC(Infrastructure as Code)를 활용하여 코드로 변환합니다. 인프라의 버전 관리 및 재현 가능한 환경 구성을 목표로 합니다.

- [VPC 및 서브넷 구성 코드화](./milestone/m3/vpc-subnet-iac)

- [IaC 도구 선정 문서화](./milestone/m3/iac-tool-selection)

- [EC2 인스턴스 프로비저닝 코드화](./milestone/m3/ec2-provision-iac)

- [Security Group 규칙 코드화](./milestone/m3/sg-rules-iac)

- [IaC 코드로 인프라 생성/삭제 테스트](./milestone/m3/iac-test)

- [VPN을 활용한 DB 보안 접속 방법 조사](./milestone/m3/vpn-db-security)

- [dev-core 환경 구성 (EIP, DB EBS 볼륨 분리 관리)](./milestone/m3/dev-core-env)

- [EC2 모듈에 EBS 볼륨 연결 기능 추가](./milestone/m3/ec2-ebs-attach)

### [M4] SLI/SLO 설계 문서화 및 CD 검증

**목표:** 서비스 안정성 측정을 위한 SLI(Service Level Indicator)와 SLO(Service Level Objective)를 설계하고 문서화합니다.

- [우리 서비스에 적합한 SLI 지표 선정](./milestone/m4/sli-indicator-selection)

- [SLO 목표값 설정 및 근거 문서화](./milestone/m4/slo-target-setting)

- [SLI/SLO 설계 문서 작성](./milestone/m4/sli-slo-design-report)

### [M5] 수동 롤백 프로세스 정립 및 장애 알림 시스템 구축

**목표:** 배포 실패 또는 장애 상황에서 빠르게 이전 버전으로 복구할 수 있는 수동 롤백 프로세스를 정립하고, 장애 발생 시 팀에게 알림을 전달하는 시스템을 구축합니다.

- [수동 롤백 시나리오 정의 (언제, 누가, 어떻게)](./milestone/m5/manual-rollback-scenario)

- [수동 롤백 스크립트 또는 절차서 작성](./milestone/m5/manual-rollback-procedure)

- [롤백 테스트 수행 및 검증](./milestone/m5/rollback-test-verification)

- [장애 감지 기준 정의 (어떤 상황을 장애로 볼 것인가)](./milestone/m5/incident-detection-criteria)

- [장애 알림 채널 구축](./milestone/m5/alert-channel-setup)

- [장애 대응 프로세스 문서화](./milestone/m5/incident-response-process)

### [M6] 부하 테스트 시나리오 설계, 구현 및 문서화

**목표:** 서비스의 성능 한계와 병목 지점을 파악하기 위한 부하 테스트 시나리오를 설계하고 구현합니다.

- [부하 테스트 도구 선정 (k6, JMeter, Locust 등)](./milestone/m6/load-test-tool-selection)

- [테스트 시나리오 설계 (주요 API 엔드포인트, 동시 사용자 수, 테스트 기간)](./milestone/m6/load-test-scenario-design)

- [테스트 환경 구성 (운영 환경과 분리된 테스트 환경 또는 시간대 분리)](./milestone/m6/load-test-env-setup)

- [부하 테스트 스크립트 작성 및 실행](./milestone/m6/load-test-script-execution)

- [테스트 결과 분석 및 병목 지점 식별](./milestone/m6/load-test-analysis-bottleneck)

- [부하 테스트 결과 문서화 (성능 기준선 확립)](./milestone/m6/load-test-report-baseline)

<!-- ## 서비스/레포

- 서비스 바로가기: https://example.com
- Cloud 관련 문서/레포: https://github.com/100-hours-a-week/13-team-project-cloud

## 원본 자산

- 이미지/레퍼런스 파일은 `../.github/cloud/` 하위에 위치합니다. -->
