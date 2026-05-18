# Single vs Multi Agent Flow

## Single Agent
- Response 생성 → 검색된 청크 받아서 메시지 만드는 일, 별도 LLM call 불필요
- Single Agent 채택

## Multi Agent
- RAGAS 점수가 낮을 때 고려 

<img width="640" height="458" alt="image" src="https://github.com/user-attachments/assets/0e8c6b25-8dd8-4f02-b2d4-c5a5725c8e79" />

### Retrieval Agent
작업 컨텍스트에서 관련 chunk를 선별한다.
<img width="1100" height="217" alt="image" src="https://github.com/user-attachments/assets/f24cdbd0-0645-4a55-9dc7-c259251fae6d" />


### Response Agent
선별된 chunk를 바탕으로 응답 메세지를 생성한다.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/619eee8a-b572-4aa8-a043-90e26a8734c9" />
