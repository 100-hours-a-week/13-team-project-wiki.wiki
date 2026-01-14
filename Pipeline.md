# 파이프라인
## 음식점 추천
```mermaid
flowchart TB

%% ================= OFFLINE =================
subgraph OFFLINE["Offline: 데이터 준비 & 학습"]
  direction TB

  subgraph DATA["식당 데이터 정규화"]
    NP["Naver Place Crawler"] --> RNORM["Restaurant Normalizer"]
    RNORM --> RDB["Restaurant DB"]
  end

  subgraph MEET["모임 종료 로그"]
    BE["Backend"] --> LOGS["Meetup Logs"]
  end

  subgraph REVIEW["리뷰 구조화 파이프라인"]
    LOGS --> GATE["Cost Gate"]
    GATE --> RULE["Rule Tagger"]
    GATE --> LLM["LLM Tagger"]
    RULE --> SREV["Structured Reviews"]
    LLM --> SREV
  end

  subgraph PROFILE["식당 리뷰 프로필"]
    SREV --> AGG["Aggregator and Smoothing"]
    AGG --> RPROF["Restaurant Profile Store"]
  end

  subgraph VECTOR["유사 모임 VectorDB"]
    LOGS --> ENC["Meetup Context Encoder"]
    ENC --> VDB["VectorDB"]
    LOGS --> VDB
  end

  subgraph TRAIN["Ranker 학습"]
    LOGS --> DS["Training Dataset Builder"]
    RDB --> DS
    RPROF --> DS
    VDB --> DS
    DS --> LGBM["LightGBM Ranker Train"]
    LGBM --> MODEL["Model Registry"]
  end
end

%% ================= ONLINE =================
subgraph ONLINE["Online: 추천 Serving"]
  direction TB

  API["Recommendation API"] --> ORCH["Recommendation Orchestrator"]

  subgraph CAND["Candidate Generation"]
    ORCH --> GEO["Geo Filter"]
    RDB --> GEO
    GEO --> CAT["Top Categories"]
    CAT --> SAMPLE["Distance Sampling"]
    SAMPLE --> CAP["Franchise Cap and Dedup"]
    CAP --> C300["Candidates 300"]
  end

  subgraph SIM["Similar Meetup Prior"]
    ORCH --> KNN["VectorDB KNN Search"]
    VDB --> KNN
    KNN --> PRIOR["Prior Builder"]
    PRIOR --> MIX["Combine with User Preference"]
  end

  subgraph FEAT["Feature Builder"]
    C300 --> FGEN["Feature Generator"]
    RDB --> FGEN
    RPROF --> FGEN
    MIX --> FGEN
    PRIOR --> FGEN
    FGEN --> C50["Top 50"]
  end

  subgraph RANK["Ranking"]
    C50 --> INF["LightGBM Ranker Inference"]
    MODEL --> INF
    INF --> RES["Final Ranked Restaurants"]
  end

  ORCH --> RES
  RES --> API
end

%% ================= FEEDBACK =================
RES --> BE
```


## 챗봇
### 1. AI 추론 흐름도
Langchain 기반으로 사용자 질문에 문서 기반으로 신뢰도 높은 응답을 제공합니다.
```mermaid
flowchart LR
    A[사용자 질문 입력] --> B[인증 및 요청ID 부여<br/>대화 히스토리 로드]
    B --> C[질문 전처리<br/>상대 날짜/필터 정규화]
    C --> D[질문 벡터화<br/>Embedding 생성]
    D --> E[Vector DB 검색<br/>topK + 메타데이터 필터]
    E --> F{Rerank 필요?}
    F -- 예 --> G[Reranker로 재정렬<br/>상위 문서만 유지]
    F -- 아니오 --> H[검색 문서 그대로 사용]
    G --> I[restaurant_id 추출]
    H --> I
    I --> J[RDB 보강 조회<br/>최신 메뉴/운영정보]
    J --> K[컨텍스트 구성<br/>스니펫 + 규칙 + 출처]
    K --> L[프롬프트 템플릿 생성]
    L --> M[LLM 응답 생성<br/>근거 기반 답변]
    M --> N[Output 파싱/검증<br/>JSON 스키마 정형화]
    N --> O[답변 + citations 생성]
    O --> P[실시간 응답 전송]
    P --> Q[대화 히스토리 저장]
```

### 2. 사용된 도구나 외부 리소스
본 서비스는 사용자 질문에 대한 문서 기반 응답을 생성합니다.
모델의 성능과 비용 등을 고려해 아래와 같이 선택하였습니다.

<br>


| 분류 | 도구 | 
|------------------|------|
| 문서 검색기  | `EnsembleRetriever`(`BM25Retriever` + `VectorRetriever`) |
| LLM | `Qwen/Qwen3-8B-AWQ` |  
| 임베딩 모델 | `BAAI/bge-m3` |  
| 벡터DB | Qdrant |  
| 문서 포맷 | Markdown 섹션을 chunk 문서 | 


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




## OCR

