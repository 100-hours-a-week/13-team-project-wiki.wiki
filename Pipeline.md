# 파이프라인
## 🍽️ 음식점 추천 시스템
### 1. 목적

본 시스템은 단순한 거리·리뷰 수 기반 추천이 아니라,
**“비슷한 모임에서 실제로 만족도가 높았던 선택”**을 학습하여
모임 상황에 가장 적합한 음식점을 추천하는 것을 목표로 한다.


### 2. 전체 구조 요약

본 시스템은 두 단계로 구성된다.

- 오프라인 단계: 데이터를 정리하고 학습 가능한 형태로 저장, ranker 학습

- 온라인 단계: 현재 모임 조건에 맞춰 실시간 추천 생성


### 3. 온라인 파이프라인
```mermaid
flowchart TD

IN["input<br/>모임 조건 입력"]
CG["candidate_gen<br/>후보 식당 생성"]
SP["similar_prior<br/>유사 모임 기반 prior"]
FB["feature_build<br/>후보 feature 생성"]
RK["ranker<br/>랭킹 계산"]
OUT["recommendations<br/>최종 추천"]

IN --> CG
CG --> FB
SP --> FB
FB --> RK
RK --> OUT

style SP fill:#0000FF
style RK fill:#0000FF
```
### 1. 모임 조건 입력
사용자로부터 다음 정보를 받는다.

- 모임 위치 (위도, 경도)
- 탐색 반경 R
- 인원 수
- 시간대 (점심 / 저녁, 평일 / 주말)
- 카테고리 선호 / 비선호 투표

### 2. 후보 식당 생성
전체 식당 중에서 이 모임에 적합할 가능성이 있는 식당 후보를 고른다.

수행 내용
1. 반경 R 이내 식당만 필터링
2. 선호 카테고리 상위 그룹 선택
3. 거리별 샘플링 (너무 가까운/먼 곳에 쏠리는 것 방지)
4. 프랜차이즈 중복 제거

→ 약 50개 내외의 후보 식당 목록을 만든다.

### 3. 유사 모임 기반 보정
현재 모임과 비슷한 과거 모임을 VectorDB에서 검색한다.

수행 내용

1. 현재 모임을 벡터로 변환
2. 과거 모임 중 유사한 모임을 KNN으로 검색
3. 해당 모임들이 실제로 선택하고 만족했던 카테고리(세부 카테고리), 메뉴, 편의시설, 분위기를 확률 분포로 계산

→ “이런 상황에서는 해당 모임들이 이런 스타일을 선호했다”라는 prior를 생성한다.

### 4. 후보 Feature 생성
각 후보에 대해 랭킹 모델이 사용할 수 있는 Feature 만든다.
포함되는 정보

- 거리
- 리뷰 수
- 평균 별점
- 현재 모임이 카테고리 선호와의 일치도
- 유사 모임에서 선호했던 패턴과의 일치도
- 리뷰 텍스트 기반 분위기/서비스/리스크(안좋은 리뷰) 정보

-> 각 식당을 하나의 숫자 벡터로 표현한다.

### 5. 랭킹 모델
LightGBM Ranker가 모든 후보 식당을 평가해 이번 모임에서 가장 만족할 확률이 높은 순서로 정렬한다.

단순 인기 순이 아닌
- 거리
- 평점
- 모임 취향
- 유사 모임 경험
- 리뷰 내용

을 모두 종합해 판단한다. 

<br>



### 4. 오프라인 파이프라인
```mermaid
flowchart TD

Start["Start"]

RD["restaurant_data<br/>식당 데이터 수집·정규화"]
ML["meetup_logs<br/>모임 결과 저장"]
RS["review_structuring<br/>리뷰 구조화"]
RP["restaurant_profile<br/>식당 프로필 생성"]
SV["similar_meetup_db<br/>유사 모임 벡터DB"]
TR["train_ranker<br/>랭킹 모델 학습"]

Start --> RD
Start --> ML
ML --> RS
RS --> RP
ML --> SV
RP --> TR
SV --> TR
RD --> TR

style RS fill:#0000FF
style RP fill:#0000FF
style SV fill:#0000FF
```

<br>

## 챗봇
### 1. 파이프라인
Langchain 기반으로 사용자 질문에 문서 기반으로 신뢰도 높은 응답을 제공합니다.
```mermaid
flowchart TD

Start["Start"]

IN["chat_input<br/>사용자 질문 입력"]
HIS["history_load<br/>대화 히스토리 불러오기"]
EMB["embed_query<br/>질문 임베딩 생성"]
RET["retrieve_docs<br/>문서 검색(BM25+Vector)"]
RR["rerank_docs<br/>문서 재정렬"]
RDBF["rdb_fetch<br/>식당 최신 정보 조회"]
PRM["prompt_build<br/>프롬프트 구성"]
LLM["llm_generate<br/>근거 기반 답변 생성"]
OUT["final_answer<br/>답변 + 출처"]

VDB["VectorDB<br/>문서 임베딩 저장"]
DOCS["DocStore<br/>BM25 문서 인덱스"]
RDB["Restaurant_DB<br/>최신 메뉴·운영정보"]
MEM["Conversation_Store<br/>in-memory 대화"]

Start --> IN
IN --> HIS
MEM --> HIS

HIS --> EMB
EMB --> RET

RET --> DOCS
RET --> VDB

RET --> RR
RR --> RDBF
RDB --> RDBF

RDBF --> PRM
PRM --> LLM
LLM --> OUT

OUT --> MEM

style RET fill:#4f6bed
style RR fill:#4f6bed
style PRM fill:#4f6bed

```

### 2. 사용된 도구나 외부 리소스
본 서비스는 사용자 질문에 대한 문서 기반 응답을 생성합니다.
모델의 성능과 비용 등을 고려해 아래와 같이 선택하였습니다.

<br>


| 분류 | 도구 | 
|------------------|------|
| 문서 검색기  | `EnsembleRetriever`(`BM25Retriever` + `VectorRetriever`) |
| LLM | `Qwen/Qwen3-4B-Instruct-2507` |  
| 임베딩 모델 | `BAAI/bge-m3` |  
| Reranker | `BAAI/bge-reranker-v2-m3` | 
| 벡터DB | Qdrant |  
| 문서 포맷 | Markdown 기반 구조화 chunk 문서 | 


<br><br>



### 임베딩 모델 
1. 기능 소개
- 사용자 질문과 음식점 문서(메뉴/리뷰/옵션/시간)를 의미 벡터로 변환해 유사도 기반 검색을 수행한다.
- 짧은 키워드 질의부터 문장형 질의까지 폭넓게 대응하는 검색용 임베딩을 제공한다.
2. 사용 이유
- 음식점 도메인은 “가성비”, “분위기”, “혼밥”, “회식”처럼 의미 중심 질의가 많아 임베딩 품질이 핵심이다.
- bge-m3는 한국어 포함 다국어 환경에서 검색 성능이 안정적이라 데이터 편차(리뷰/메뉴 표현)에 강하다.
- 하이브리드 검색(BM25+Vector)에서 벡터 검색의 재현율을 높여 답변 근거 누락을 줄일 수 있다.


### LLM 모델 
1. 기능 소개
- 검색된 문서(chunk)를 근거로 사용자의 질문에 대한 최종 자연어 답변을 생성한다.
- 요청 조건(예: 만원 이하, 조용한 분위기, 주차 가능)을 충족하는 근거를 요약·정리해 설명형 응답을 만든다.
2. 사용 이유
- 8B급 모델은 응답 품질과 지연시간의 균형이 좋아 실시간 챗봇에 적합하다.
- AWQ 양자화 모델은 GPU 메모리 사용량을 줄여 운영 비용을 낮추면서도 충분한 생성 품질을 유지한다.
- RAG 구조에서 “문서 기반 요약/정리” 역할에 강해 grounded한 답변을 안정적으로 만들 수 있다.

### 벡터 DB `Qdrant`
1. 기능 소개
- 임베딩된 음식점 문서들을 저장하고 벡터 유사도 검색을 수행한다.
- 벡터 검색과 함께 필터(거리, 카테고리, 가격대 등)를 동시에 처리할 수 있다.
2. 사용 이유
- 음식점 추천에서는 “2km 이내 + 한식 + 만원 이하” 같은 조건 검색이 필수다.
- Qdrant는 벡터 유사도와 구조 필터를 함께 처리할 수 있어 실무 서비스에 매우 적합하다.


### 문서 포맷
1. 기능 소개
- 한 식당 정보를 한 덩어리로 저장하지 않고 목적별 chunk(메뉴/리뷰/옵션/시간)로 나눠 인덱싱한다.
- 질문 유형에 맞는 chunk만 정확히 검색되어 답변 근거의 밀도를 높인다.
2. 사용 이유
- “메뉴 뭐 있어?” “분위기 어때?” “주차 돼?” 같은 질문은 필요한 근거가 서로 완전히 다르다.
- 분리하지 않으면 임베딩이 평균화되어 정확한 근거 chunk가 상위에 안 뜰 확률이 커진다.
- chunk 분리는 검색 정확도·근거성(groundedness)·응답 속도(짧은 컨텍스트) 모두에 유리하다.

### BM25 Retriever + Ensemble Retriever
1. 기능 소개
- BM25로 키워드가 정확히 일치하는 문서를 찾고, 벡터 검색으로 의미적으로 유사한 문서를 함께 검색한다.
- 두 결과를 결합해 질문에 가장 적합한 음식점 정보 chunk 후보를 만든다.

2. 사용 이유
- 음식점 검색은 “제육정식”, “주차”, “브레이크타임”처럼 정확한 단어 검색과 “가성비 좋은”, “조용한” 같은 의미 검색이 동시에 필요하다.
- BM25 단독이나 벡터 단독보다, 하이브리드 방식이 검색 누락과 오답을 가장 적게 만든다.



<br>

## OCR

## 멀티스텝 체인/파이프라인 다이어그램

<img width="910" height="285" alt="image (3)" src="https://github.com/user-attachments/assets/e3325ab2-5cba-4af5-962d-521d7ba01d6b" />


## 1. Client

**역할**

- 사용자가 영수증 이미지를 업로드하고 OCR 요청을 전송
- 인증 토큰(JWT)을 포함하여 Backend API 호출

**설계 의도**

- OCR 연산은 클라이언트에서 직접 수행하지 않고 서버에서 처리
- 사용자 경험을 위해 요청은 빠르게 접수되도록 설계

---

## 2. Backend API

**역할**

- 외부 요청의 **인증 및 인가 처리**
    - JWT 검증
    - 사용자 식별
- OCR 요청을 검증한 후 **비동기 작업으로 변환**
- 이미지 저장소 경로 및 메타데이터를 기반으로 **OCR Job 생성**

**설계 의도**

- 별도의 Auth Gateway를 두지 않고 **Backend API에서 인증을 책임**져 구조를 단순화

---

## 3. Redis Queue

**역할**

- OCR 요청을 **Job 단위로 큐잉**
- Worker가 순차적으로 작업을 소비하도록 관리

**전달 데이터 예시**

- job_id
- image_path 또는 image_url
- request_id
- user_id

**설계 의도**

- OCR 및 AI 처리는 시간이 오래 걸릴 수 있으므로 **비동기 처리**
- 트래픽 급증 시에도 Backend API가 직접 블로킹되지 않도록 보호
- 작업 재시도 및 확장성 확보

---

## 4. OCR Worker

**역할**

- Redis Queue에서 OCR Job을 소비
- 이미지 저장소에서 이미지 로드
- OCR Service에 이미지 전달
- OCR 결과를 Database에 저장

**설계 의도**

- OCR 처리와 웹 요청 처리를 분리하여 **역할 분담**
- Worker 수를 늘려 OCR 처리량을 유연하게 확장 가능
- Backend API와 AI 서버 사이의 **중간 오케스트레이터 역할**

---

## 5. OCR Service (AI Service)

**역할**

- 실제 OCR 및 AI 처리를 수행하는 서비스
- 내부적으로 다음과 같은 **멀티스텝 AI 파이프라인**을 수행

### OCR Service 내부 처리 단계

1. 이미지 전처리 (리사이즈, 노이즈 제거 등)
2. 레이아웃/영역 분리
3. 텍스트 OCR 수행
4. OCR 결과 정제
5. LLM 기반 구조화 (메뉴, 수량, 금액 등)
6. 결과 검증 및 신뢰도 산출

**설계 의도**

- OCR 및 AI 모델을 Backend와 분리하여 **모델 교체 및 튜닝 용이**
- OCR 실패나 모델 변경이 전체 서비스에 영향을 주지 않도록 격리
- AI 연산에 특화된 환경(GPU 등)에서 독립 운영 가능

---

## 6. Database

**역할**

- OCR 결과(구조화된 텍스트, 금액 정보 등) 저장
- Backend API에서 조회 가능하도록 데이터 제공

**설계 의도**

- 이미지 원본은 저장소에 유지하고,
    
    Database에는 **결과와 메타데이터만 저장**하여 성능 및 관리 효율 확보
    

## 사용한 모델·도구·프레임워크 목록, 선택 이유와 기대 효과

## 1. 이미지 전처리 / 레이아웃 처리

**도구**

- OpenCV
- PIL (Pillow)

**선택 이유**

- 영수증 이미지는 촬영 환경에 따라 기울어짐, 노이즈, 해상도 차이가 큼
- OCR 정확도를 높이기 위해 **모델 이전 단계에서 입력 품질을 정규화**할 필요가 있음

**기대 효과**

- OCR 엔진의 문자 인식 정확도 향상
- 조명/촬영 각도 차이에 따른 인식 편차 감소
- 후속 단계(OCR → LLM 구조화)의 오류 전파 감소

---

## 2. 텍스트 OCR 엔진

**도구 / 모델**

- Gemma 3 Vision‐Language 4B

**선택 이유**

- 영수증처럼 **짧은 문장 + 숫자 중심 텍스트**에 적합
- 단순 문자 인식(OCR)을 넘어, 텍스트 간 의미적 관계(메뉴–수량–금액)를 함께 해석하는 데 강점
- 4B 규모로 비교적 경량화되어 있어 소규모 서비스 실험에 적합

**기대 효과**

- 메뉴명, 금액, 수량 등의 텍스트를 빠르고 안정적으로 추출
- 다양한 영수증 포맷에 대해 규칙 기반 OCR 대비 **유연한 구조화 가능**

---

## 3. OCR 결과 정제 및 룰 기반 검증

**도구**

- Python 기반 정규식 및 룰 로직
- Custom validation module

**선택 이유**

- OCR 결과에는 오탈자, 숫자 깨짐, 불완전한 라인이 빈번히 발생
- 영수증 도메인은 **명확한 규칙(수량 × 단가 = 금액, 총합 일치)** 이 존재
- 단순 모델 출력만으로는 정산에 바로 사용하기 어려움

**기대 효과**

- 명백한 OCR 오류 사전 제거
- 금액 합계/곱셈 검증을 통한 신뢰도 확보
- LLM 입력 품질 개선 → 구조화 정확도 상승

---

## 4. LLM 기반 구조화 단계

**모델**

- Gemma 3 Vision‐Language 4B
- JSON Schema 기반 응답 유도

**선택 이유**

- 정산 도메인에서 요구하는 **정확한 필드 구조(JSON)와 타입 일관성**을 보장하기 위해
    
    별도의 구조화 단계가 필요함
    
- 4B 규모의 경량 모델로, 구조화 단계에서 **추론 비용과 지연을 최소화**할 수 있음

**기대 효과**

- 메뉴/수량/단가/총액을 구조화된 JSON 형태로 안정적으로 추출
- 새로운 영수증 포맷 추가 시 규칙 수정 없이 대응 가능
- 정산 로직에서 바로 활용 가능한 데이터 생성

---

## 5. OCR Service 서빙 및 비동기 처리 인프라

**프레임워크 / 인프라**

- FastAPI (OCR Service)
- Redis Queue + Worker
- Docker 기반 분리 배포

**선택 이유**

- OCR/LLM 추론은 연산 비용이 크고 처리 시간이 김
- 요청 폭주 시 Backend와 분리된 구조가 필요
- Queue 기반 처리로 동시 요청을 제어하고 안정성 확보

**기대 효과**

- Backend API와 AI 추론 로직 간 결합도 감소
- 워커 수 조절을 통한 처리량 제어
- AI 서버 과부하 및 장애 전파 방지

## 의사코드

## 1) Backend: OCR Job 생성(비동기화)

```
POST /api/v2/receipt/ocr
  1) 이미지 업로드 → Object Storage에 저장 → image_url 생성
  2) DB 업데이트 (meeting_settlements)
     - id = settlement_id
     - receipt_image_url = image_url
     - settlement_status = "PENDING" (또는 "OCR_PENDING")
     - created_at (이미 있다면 생략)
  3) request_id 생성 (추적/중복 방지용)
  4) Redis Queue에 OCR Job enqueue
     - { settlement_id, user_id, image_url, request_id }
  5) 즉시 응답(비동기 접수 확인)
     - { settlement_id, request_id, status: "PENDING" }

```

### 2) Worker: 큐 소비 → OCR Service 호출 → 결과 저장

```
WORKER ocr_pipeline(job)
  input: { settlement_id, user_id, image_url, request_id }

  1) image_file = storage.download(image_url)

  2) ocr_resp = HTTP POST /api/v2/receipts/ocr   (AI/OCR Service)
     headers:
       X-Internal-Token: INTERNAL_SHARED_SECRET
     form-data:
       user_id = job.user_id
       request_id = job.request_id
       image = image_file

  3) validate ocr_resp schema
     - request_id/user_id 일치 확인
     - result.items, total_amount, paid_amount 존재 확인

  4) DB 저장
     - meeting_settlement_items: (settlement_id FK, name, unit_price, quantity, amount)
     - meeting_settlements 업데이트:
         (id = settlement_id)
         total_amount = ocr_resp.total_amount
         discount_amount = ocr_resp.discount_amount (없으면 NULL/0)
         settlement_status = "DONE"
         (필요 시 paid_amount 컬럼이 없으니 별도 meta 테이블/필드로 저장)

  5) 상태 업데이트(실패 시)
     - meeting_settlements.settlement_status = "FAILED"
     - meeting_settlements.error_message = "...(컬럼 있으면)" 또는 별도 failure_log 테이블에 저장

```

## 멀티스텝 구조 도입 배경 및 기대 효과

### 1) 서비스 요구사항과의 관련성

본 서비스의 영수증 OCR 기능은 단순한 이미지 변환이 아니라,

**정산 도메인의 핵심 데이터(금액·항목)를 생성하는 비용이 큰 처리 과정**이다.

OCR 처리에는 GPU 자원 사용, 모델 추론 지연, 결과 파싱 실패 가능성이 존재하며,

동시에 다수의 요청이 발생할 경우 **백엔드 API의 응답성과 안정성을 직접적으로 저해**할 수 있다.

또한 서비스 특성상:

- OCR 결과는 **즉시 응답이 필수적이지 않으며**
- 사용자 입장에서는 “처리 중 → 완료/실패” 상태 확인이 가능하면 충분하다.

이러한 요구사항으로 인해,

OCR 처리를 동기 API가 아닌 **비동기 멀티스텝 파이프라인**으로 분리하는 것이 적합하다고 판단했다.

---

### 2) 멀티스텝 구조 도입으로 기대되는 이점

### (1) Backend 안정성 및 사용자 경험 개선

- OCR 처리 단계를 큐 기반 비동기로 분리함으로써,
    - API 요청은 빠르게 종료되고
    - 장시간 실행되는 OCR 작업이 Backend 요청 스레드를 점유하지 않는다.
- 이를 통해 요청 폭주 상황에서도 **서비스 전체 응답성을 안정적으로 유지**할 수 있다.

### (2) 장애 격리 및 실패 처리 용이성

- OCR 처리 실패가 발생하더라도 Backend 및 다른 기능에 영향이 전파되지 않는다.
- Worker 레벨에서 재시도, 실패 상태 전환, 에러 로그 기록이 가능하여
    
    **운영 관점에서 원인 분석과 복구가 용이한 구조**를 확보했다.
    

### (3) 데이터 무결성 확보

- OCR 결과를 DB에 저장하기 전에 Worker 단계에서 스키마 검증과 매칭 검증을 수행함으로써,
    
    잘못된 결과가 정산 데이터로 저장되는 것을 방지했다.
    
- 이는 정산·회계 데이터의 신뢰성을 유지하는 데 중요한 역할을 한다.

### (4) 확장성과 유연성

- OCR Worker를 독립 컴포넌트로 분리함으로써,
    - OCR 모델 교체
    - GPU 인스턴스 확장
    - 배치 처리/캐시 도입
        
        등의 변경이 Backend 수정 없이 가능하다.
        
- 향후 영수증 유형 추가, 재처리 정책 변경 등 요구사항에도 유연하게 대응할 수 있다.