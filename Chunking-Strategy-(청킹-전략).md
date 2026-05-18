## 청킹 전략

전략 | 방법 | 특징
-- | -- | --
Fixed-size | 글자수/토큰수로 분할 | 단순하지만 문맥 단절 위험
Semantic | 문단/섹션 기준 분할 | 문맥은 보존되나 구현 복잡
Sliding window | 오버랩 포함 분할 | 경계 문맥 보완

### 선택: Semantic + Sliding Window

- Obsidian Note : Semantic
헤더 구조를 이용한다.
```
# GraphRAG
## 개념 설명    ← 청크 1
## 구현 방법    ← 청크 2
## 코드 예시    ← 청크 3
```

- 짧은 Claude Code 프롬프트 : Sliding Window
오버랩(20%)하여 자르거나 길이 필터를 적용하여 짧은 프롬프트의 경우 제외하여 저장한다.
