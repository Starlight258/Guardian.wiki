## 문제
<img width="572" height="192" alt="image" src="https://github.com/user-attachments/assets/f7c114cf-b807-482a-b224-d3867efa900d" />

이야기하다보면 관련없는 문서들이 튀어나온다. 

기본값, xxxxxxxx 같은 노이즈 단어들이 벡터 DB에 임베딩될 때 DP 알고리즘 내용이랑 엉뚱하게 유사하게 잡혔다.

## 분석
질문 자체를 바로 벡터 DB에 매칭하려고하기 때문에 핵심 단어가 아닌 무작위 단어가 매칭이 되었다.

Query Rewrite를 통해 질문에서 핵심 키워드를 뽑아 벡터 DB에 질문하는 방식으로 고쳐본다.

수정한다면, 아예 관련 문서가 안보이거나 기본값 유지 트러블 슈팅 문서가 뜨면 좋겠다.

## 고민할 점
- LLM 호출이 한번 더 늘어나기 때문에 지연 시간이 길어진다. -> 앞에 deterministic하게 전처리하는 과정을 거치고, 긴 쿼리의 경우에만 query rewrite를 한다.
- 노이즈를 줄이지 완전한 해결 방법은 아닌것 같다. 계속 평가해야할듯. 

## 구현 1
<img width="540" height="480" alt="image" src="https://github.com/user-attachments/assets/0f54da9a-6e8c-4175-aeb7-dd8f9e61a796" />

- [커밋](https://github.com/Starlight258/Guardian/commit/48ad96c94bee7bcb468f21559cb196b9c7d13409)
- 완전한 문제 해결은 아님
- 짧은 쿼리여도 부정확한 문서가 매칭될 수 있는 문제가 여전함

## 구현 2
- min similarity threshold 추가
- 짧은 쿼리도 rewrite
- vector + keyword hybrid
- top-k 축소 + reranker -> 좋은듯? (우선 구현 1로 하다가 문제 생기면 고민)
- 쿼리 의도 분류