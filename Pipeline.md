# 파이프라인
## 음식점 추천



## 챗봇
<img width="711" height="459" alt="image" src="https://github.com/user-attachments/assets/b8868af6-b4c0-4fe9-b1c0-25a406870c2f" />

<br><br>

1. Client → Backend
- 사용자가 질문을 보내면 Backend가 인증·요청ID 처리 후 AI Server(LangChain)로 전달

2. Backend → LangChain RAG Chain
- 질문, 필터, (멀티턴이면) 대화 컨텍스트를 내부 API로 넘김

3. Embeddings 생성
- LangChain이 질문을 임베딩 API에 보내 query vector를 만듦

4. Vector 검색
- query vector + 필터로 Vector DB에서 관련 식당 문서(topK)를 검색

5. Rerank
- 필요하면 검색된 문서를 재정렬해 더 정확한 근거만 님김

6. RDB 보강
- 검색된 restaurant_id로 RDB에서 최신 메뉴·운영정보 등을 조회

7. Prompt 구성
- 질문 + 검색 근거(snippet) + 규칙을 합쳐 LLM용 프롬프트를 만듦

8. LLM 생성
- LLM API가 근거 기반 답변을 생성

9. Output 파싱
- JSON 스키마 등으로 답변을 검증·정형화

10. AI Server → Backend → Client
- 답변과 citations를 Backend로 보내고(멀티턴이면 저장), 최종 응답을 사용자에게 반환

<br><br>


## OCR

