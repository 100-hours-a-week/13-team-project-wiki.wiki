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
