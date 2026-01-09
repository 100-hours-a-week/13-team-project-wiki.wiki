# 음식점 추천 기능
## 아키텍처 다이어그램
### [V1]
<img width="688" height="586" alt="image" src="https://github.com/user-attachments/assets/3e3ffa21-91ed-4add-9b6f-0957f6af7d5b" />

<br><br>

1. **입력(Backend → AI Server)**
- 모임 정보(시간/인원/위치/선호/스와이프 수)를 JSON으로 전달
- 내부 API 예: `POST /api/v1/recommendations`
2. **추론(AI Server 내부)**
- Candidate Retrieval(반경/영업중) → Rule-based Scoring → Ranking/Top-N
3. **결과( AI Server → Backend )**
- `meeting_restaurants_candidates[]`(store_id, distance_m, final_score, rank)를 JSON으로 반환

<br><br>

### [V2]
<img width="742" height="378" alt="image" src="https://github.com/user-attachments/assets/5c3e39bb-a004-4722-9cc4-02c0faf024b9" />


<br><br>

1. **입력 (Backend → AI Server)**
- **Finalize(최종 선택) 완료 이벤트** 발생
- Backend가 **RDB에 최종 선택을 저장** (정합성 기준 확정)
    - `meeting_id`, `final_place_id` → `meetings_final_selections`
- Backend가 **RDB에서 필요한 정보를 미리 조회/조합**
    - `meeting_id`
    - 최종 선택 식당 ID: `final_place_id`
- Backend가 RunPod(AI Server)로 전달
- 내부 API 예: (백엔드와 상의)
    - `POST /api/v2/`
- 요청 예(개념)
    - `id(meeting_id), final_place_id`

2. **처리 (AI Server 내부)**
- **Minimal validation**
    - 필수 필드 존재 여부 확인: `meeting_id`, `final_place_id`
    - 타입/형식 확인
- **RDB 조회로 feature 구성**
    - `meeting_id`로 모임 조회(시간/인원/위치/반경/고기집제외/술집제외)
    - `final_place_id`로 식당 조회(카테고리/리뷰수/좌표/편의시설)
    - 조합하여 `embedding_text(=meeting_feature)` 생성
- **External Embedding API 호출**
    - 입력: `embedding_text`
    - 출력: `embedding vector`
- **Vector DB upsert**
    - key: `meeting_id`
    - value: `vector + payload`
        - payload에는 최소한 다음 포함 권장:
            - `final_place_id`, `headcount`, `meeting_start_time`, `location{lat,lng,radius_m}`
            - (선택) `embedding_text_hash`, `schema_version`
- (운영 옵션) 장애/실패 대응
    - Embedding API 실패 시: 짧은 재시도(예: 2~3회, backoff)
    - Vector DB upsert 실패 시: dead-letter(파일/큐/테이블) 기록 후 종료
    - 요청 중복 대비: `meeting_id` 기준 **idempotent upsert** 보장
3. **결과 (AI Server → Backend)**
- 사용자에게 실시간 상태 노출이 필요 없으므로 **best-effort 응답** 권장
- 응답 형태 (백엔드와 상의)
    - `202 Accepted` : “요청 수락, 내부 처리 진행(비동기)”
    - `200 OK` : “즉시 upsert 완료(동기)”
- 포함 가능한 최소 응답 필드
    - `meeting_id`
    - `upserted: true/false`
    - `vector_db: "ok" | "failed"`
    - `created_at` (또는 `processed_at`)
