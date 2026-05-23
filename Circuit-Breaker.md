<img width="800" height="380" alt="image" src="https://github.com/user-attachments/assets/49dd847c-2d98-490f-b309-eb1bea51d15c" />

- CLOSED: 정상 상태. 실패해도 카운터만 올라간다.
- OPEN: 3번 실패 후 60초 동안 기다린다.
- HALF_OPEN: OPEN에서 60초 지난 후 한번 더 시도하는 상태. 실패시 OPEN, 성공시 CLOSED로 전이된다.

### 기타
- api 호출 실패시 slm으로 라우팅되며, 요청 총 실패 횟수가 3번 초과일 경우 llm api를 호출하지 않고 바로 slm을 호출한다.
- 비용 문제로 SaaS LLM 대신 sLM으로 전부 교체할 수도 있다.