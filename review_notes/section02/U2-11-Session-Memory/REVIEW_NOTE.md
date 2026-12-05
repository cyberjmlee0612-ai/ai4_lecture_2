# 세션 메모리 복습노트

## 핵심 흐름

PostgreSQL에 원문을 보존하고 PostgresChatMessageHistory로 세션별 기록을 읽는다. 모델에는 과거 요약과 최근 메시지만 넣는다.

## 기억할 점

사용자 ID와 세션 ID를 함께 사용한다. LangGraph Checkpointer는 thread_id별 상태를 저장한다.

## 확인 질문

모델 입력을 줄여도 DB 원문을 보존해야 하는 이유는?
