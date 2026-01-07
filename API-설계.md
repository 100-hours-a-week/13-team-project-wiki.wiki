# 음식점 추천 기능
## 엔드포인트 목록 & 기능 설명
#### 1. `POST /api/v1/recommendations`
- 모임 정보(선호/비선호 집계, 시작시간, 인원, 장소, 스와이프갯수)를 입력받아 스와이프 카드용 식당 랭킹(top_n) 반환
#### 2. `POST /api/v2/meetings`
- 모임 정보(선호/비선호 집계, 시작시간, 인원, 장소, 스와이프갯수)를 입력받아 스와이프 카드용 식당 랭킹(top_n) 반환
- 유사 모임 벡터 적용 → 모임생성 + 추천 반환
- 입력 : 모임 정보
- 출력 : meeting_id, 추천 결과 리스트, 랭킹, 점수


## 입출력 형식 명세서
#### 2.1. `POST /api/v1/recommendations`
**(1) Request JSON Schema**
```json
{
  "user_id": "number (>=1)",
  "request_id": "string",

  "meeting": {
    "start_time": "string (ISO8601, timezone 포함)",
    "headcount": "number (>=1)"
  },

  "location": {
    "lat": "number (-90~90)",
    "lng": "number (-180~180)",
    "radius_m": "number (100~20000)"
  },

  "swipe": {
    "card_limit": "number (1~15)"
  },

  "preferences": {
    "like": {
      "한식": "number (>=0)",
      "중식": "number (>=0)",
      "...": "..."
    },
    "dislike": {
      "한식": "number (>=0)",
      "중식": "number (>=0)",
      "...": "..."
    }
  }
}

`````
**(2) Request Example**
```json
{
  "user_id": 123,
  "request_id": "req_20260106_0302",
  "meeting": {
    "start_time": "2026-01-10T19:00:00+09:00",
    "headcount": 6
  },
  "location": {
    "lat": 37.4979,
    "lng": 127.0276,
    "radius_m": 2000
  },
  "swipe": {
    "card_limit": 10
  },
  "preferences": {
    "like": {
      "한식": 1,
      "중식": 3,
      "일식": 2,
      "양식": 0,
      "아시안": 1,
      "고기": 3,
      "해산물": 0,
      "치킨": 1,
      "분식": 0
    },
    "dislike": {
      "한식": 0,
      "중식": 0,
      "일식": 0,
      "양식": 2,
      "아시안": 0,
      "고기": 0,
      "해산물": 3,
      "치킨": 0,
      "분식": 1
    }
  }
}
```
**(3) Response JSON Schema** 

```json
{
  "request_id": "string",
  "user_id": "number",
  "top_n": "number",
  "restaurants": [
    {
      "rank": "number (>=1)",
      "store_id": "string",
      "distance_m": "number (>=0)",
      "final_score": "number (0.0~1.0)"
    }
  ],
  "created_at": "string (ISO8601, timezone 포함)"
}
```
**(4) Response Example** 
```json
{
  "request_id": "req_20260106_0302",
  "user_id": 123,
  "top_n": 10,
  "restaurants": [
    { "rank": 1, "store_id": "s_000001", "distance_m": 320, "final_score": 0.93 },
    { "rank": 2, "store_id": "s_000002", "distance_m": 340, "final_score": 0.91 }
  ],
  "created_at": "2026-01-10T19:00:00+09:00"
}
```
**에러코드**

HTTP | code | 의미
-- | -- | --
400 | INVALID_REQUEST | 요청 형식 오류
400 | INVALID_LOCATION | 위치 정보 오류
422 | UNPROCESSABLE_PREFERENCES | 선호 조건 의미 오류
404/200 | NO_RESTAURANTS_FOUND | 후보 없음
500 | RECOMMENDATION_FAILED | 추천 로직 실패
503 | DATABASE_UNAVAILABLE | DB 장애


<!-- notionvc: a981b5bf-0119-4059-b374-6b2dbb3b1a3f -->


<br>
#### 2.2 **`POST /api/v2/meetings` (세션 생성 + 추천)**

**(1) Request JSON Schema**

```json
{
  "user_id": "number (>=1)",
  "request_id": "string",

  "meeting": {
    "start_time": "string (ISO8601, timezone 포함)",
    "headcount": "number (>=1)"
  },

  "location": {
    "lat": "number (-90~90)",
    "lng": "number (-180~180)",
    "radius_m": "number (100~20000)"
  },

  "swipe": {
    "card_limit": "number (1~15)"
  },

  "preferences": {
    "like": {
      "한식": "number (>=0)",
      "중식": "number (>=0)",
      "...": "..."
    },
    "dislike": {
      "한식": "number (>=0)",
      "중식": "number (>=0)",
      "...": "..."
    }
  }
}

```

**(2) Request Example**

```json
{
  "user_id": 123,
  "request_id": "req_20260106_0302",
  "meeting": {
    "start_time": "2026-01-10T19:00:00+09:00",
    "headcount": 6
  },
  "location": {
    "lat": 37.4979,
    "lng": 127.0276,
    "radius_m": 2000
  },
  "swipe": {
    "card_limit": 10
  },
  "preferences": {
    "like": { "한식": 1, "중식": 3, "일식": 2, "양식": 0, "아시안": 1, "고기": 3, "해산물": 0, "치킨": 1, "분식": 0 },
    "dislike": { "한식": 0, "중식": 0, "일식": 0, "양식": 2, "아시안": 0, "고기": 0, "해산물": 3, "치킨": 0, "분식": 1 }
  }
}
```

**(3) Response JSON Schema** 

```json
{
  "request_id": "string",
  "user_id": "number",
  "top_n": "number",
  "restaurants": [
    {
      "rank": "number (>=1)",
      "store_id": "string",
      "distance_m": "number (>=0)",
      "final_score": "number (0.0~1.0)"
    }
  ],
  "created_at": "string (ISO8601, timezone 포함)"
}
```

**(4) Response Example**

```json
{
  "request_id": "req_20260106_0302",
  "user_id": 123,
  "top_n": 10,
  "restaurants": [
    { "rank": 1, "store_id": "s_000001", "distance_m": 320, "final_score": 0.93 },
    { "rank": 2, "store_id": "s_000002", "distance_m": 340, "final_score": 0.91 }
  ],
  "created_at": "2026-01-10T19:00:00+09:00"
}
```

**에러코드**

HTTP | code | 의미
-- | -- | --
400 | INVALID_REQUEST | 형식/필수값 오류
400 | INVALID_LOCATION | 위치 오류
422 | CANDIDATE_FILTER_TOO_STRICT | 후보 생성 불가(필터 과함)
409 | DUPLICATE_REQUEST | request_id 중복
500 | POOL_BUILD_FAILED | 후보풀 생성 실패
503 | DATABASE_UNAVAILABLE | RDB 장애
503/200 | VECTOR_DB_UNAVAILABLE | (옵션) 유사모임 검색 장애


<!-- notionvc: 1c87928b-e11c-4e10-900f-8fa4f544622b -->

## 서비스 전체 구조에서의 API의 역할 & 연동 관계
"맛침반" 서비스에서 호출하는 추천 게이트웨이 역할
<br>
### 역할

1.  **V1**
- 클라이언트 입력(모임 정보) → 추천 결과(식당 ID, 랭킹, 점수) 반환
- 추천 결과
    - 프론트가 카드 UI로 보여준다
1. **V2**
    
    모임 단위로 모임정보와 최종 선택한 식당이 축적됨
    
    **(1) Serving : 실시간 추천**
    
    - 사용자 요청 → 후보 조회(RDB) → 스코어링 → 랭킹 반환
    - 유사 모임 반영
        - vector DB에서 meeting_vector 유사 검색
        - 유사 모임의 최종 선택 식당들의 특징 추출해 가중치 보정
    
    **(2) Learning/Memory : 모임 임베딩 저장**
    
    - 최종 선택 확점 시점에
        - meeting features(모임 조건 + 최종 선택 식당 특징) 구성
        - embedding → meeting_vector 생성
        - Vector DB에 meeting_id키로 저장
    
    **(3) RDB와 Vector DB의 역할 분리**
    
    - **RDB**: “사실(ground truth) 저장”
        - meeting 테이블(요청/조건)
        - final choice
        - restaurants 정형 속성(카테고리/좌표/영업시간/리뷰수 등)
    - **Vector DB**: “경향/유사성 검색”
        - meeting_vector
        - 유사 meeting을 빠르게 찾고 추천에 반영

### 연동 관계

- RDB : place_id/store_id, 좌표, 카테고리, 영업시간, 메뉴, 리뷰 수, 편의시설 등
- Vector DB : 리뷰/AI브리핑/LLM 태그 임베딩 → V2에서 “비슷한 식당/취향” 검색에 활용
- LLM : 리뷰 태그 정규화, 식당 카테고리 정규화

<br><br>
# RAG 챗봇