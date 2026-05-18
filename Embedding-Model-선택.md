## Embedding Model

<!-- obsidian -->
모델 | 한국어 | 코드 | 속도 | 비용
-- | -- | -- | -- | --
OpenAI text-embedding-3 | 좋음 | 보통 | 빠름 | API 유료
multilingual-e5 | 좋음 | 보통 | 로컬 가능 | 무료
BGE-M3 | 매우 좋음 | 좋음 | 로컬, 좀 느림 | 무료

### 선택: BGE-M3
- OpenAI: API 유료이므로 제외한다.
- multilingual-e5: 100개 언어 지원하는데, 그만큼 각 언어 데이터가 얇게 퍼져있어 한국어가 포함은 되는데 비중이 낮다.
- BGE-M3는 중국 BAAI에서 만들어서 **한국어를 포함한 아시아권 언어에 특히 많은 데이터**를 넣었다. 

한국어 문장 의미를 더 정확하게 벡터로 변환하는 BGE-M3를 선택한다.