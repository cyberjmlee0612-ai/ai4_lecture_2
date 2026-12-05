# Function Calling JSON 복습노트

## 핵심 흐름

도구 스키마 선언 → tool_calls 추출 → Python 함수 실행 → role=tool 결과 전달의 왕복을 이해한다.

## 기억할 점

명확한 JSON Schema가 인수 추출에 도움을 준다. 검증 오류는 도구 결과로 되돌려 수정 또는 재입력을 유도한다.

## 확인 질문

모델이 함수 이름을 출력한 것만으로 함수가 실행된 것인가?
