## 문제
이야기하다보면 관련없는 문서들이 튀어나온다.
질문: 기본 설정값이 alpha.md 랑 xxxxxxxx같은데 기본값은 안보였으면 좋겠어. 뜬금없이 alpha.md랑 xxxxxxxxx라고 하니까 욕하는거같아
문서: DP 

<img width="572" height="192" alt="image" src="https://github.com/user-attachments/assets/f7c114cf-b807-482a-b224-d3867efa900d" />
기본값, xxxxxxxx 같은 노이즈 단어들이 벡터 DB에 임베딩될 때 DP 알고리즘 내용이랑 엉뚱하게 유사하게 잡혔다.

## 분석
질문 자체를 바로 벡터 DB에 매칭하려고하기 때문에 핵심 단어가 아닌 무작위 단어가 매칭이 되었다.
Query Rewrite를 통해 질문에서 핵심 키워드를 뽑아 벡터 DB에 질문하는 방식으로 고쳐본다.
수정한다면, 아예 관련 문서가 안보이거나 기본값 유지 트러블 슈팅 문서가 뜨면 좋겠다.

## 고민할 점
- LLM 호출이 한번 더 늘어나기 때문에 지연 시간이 길어진다. -> 앞에 deterministic하게 전처리하는 과정을 거치고, 긴 쿼리의 경우에만 query rewrite를 한다.
- 노이즈를 줄이지 완전한 해결 방법은 아닌것 같다. 계속 평가해야할듯. 
