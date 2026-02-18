---
step_id: "07"
title: "microGPT에서 ChatGPT까지: 본질은 같고 규모가 다르다"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#real-stuff"
  - "https://karpathy.github.io/2026/02/12/microgpt/#faq"
estimated_time_min: 75
prerequisites:
  - "Step 00~06 완료"
  - "기본적인 LLM 용어 familiarity"
keywords:
  - "bpe tokenizer"
  - "flashattention"
  - "kv cache"
  - "sft"
  - "rlhf"
  - "speculative decoding"
---

# Step 07

## 이번 단계 목표
- microGPT와 ChatGPT의 공통 핵심/차이를 명확히 구분한다.
- "알고리즘 본질"과 "대규모 엔지니어링"을 분리해 설명할 수 있다.
- 데이터셋 교체 실습으로 모델의 일반성을 확인한다.

## 원저자 설명(번역)
- 저자 요지: microGPT는 GPT 학습/추론의 알고리즘 핵심을 모두 담는다.
- 실서비스 LLM은 같은 골격 위에 데이터 규모, 토크나이저(BPE), 텐서/GPU, 대형 아키텍처 변형, 분산학습, 서빙 최적화가 추가된다.
- 챗봇화는 사전학습 뒤 SFT/RL 같은 후속 단계로 이루어진다.
- 즉 "원리"는 같고 "스케일 운영"이 다르다.

## 쉽게 이해하기(비유)
- microGPT가 소형 엔진 프로토타입이라면, ChatGPT는 같은 엔진 원리를 항공기 급으로 확장한 시스템이다.
- 엔진 사이클은 같지만 냉각/연료/제어/안전장치가 대규모로 붙는다.

## 코드 따라가기
1. microGPT 코드에서 본질 루프를 다시 찾는다: `forward -> loss -> backward -> update`, `next token sample`.
2. Real stuff 섹션의 항목(Data/Tokenizer/Autograd/Architecture/Training/Inference/Post-training)을 하나씩 매핑한다.
3. "어떤 항목이 원리 변경이고 어떤 항목이 최적화인지"를 구분해 적는다.

## 실습
### 따라하기
- `input.txt`를 이름 데이터 대신 도시/단어 목록으로 교체한다.
- 같은 스크립트(`train5.py` 또는 `microgpt.py`)를 실행해 생성 결과 도메인이 바뀌는지 확인한다.

```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-07
cp sources/microgpt/originals/train5.py practice/microgpt/step-07/train5.py
cd practice/microgpt/step-07
cat > input.txt <<'TXT'
seoul
tokyo
london
paris
berlin
rome
oslo
madrid
lisbon
helsinki
TXT
python3 train5.py
```

### Expected Output
```text
num docs: 10
vocab size: ...
step ... | loss ...
--- inference ---
sample  1: ...   # 도시명 스타일 문자열
```

## Mermaid 그림
```mermaid
flowchart TB
    A[microGPT core algorithm] --> B[Scale up data/tokenizer]
    B --> C[Tensor + GPU kernels]
    C --> D[Large transformer variants]
    D --> E[Massive training systems]
    E --> F[Post-training SFT/RL]
    F --> G[Serving stack: KV cache, quantization, batching]
```

## 체크포인트
1. 개념: ChatGPT와 microGPT의 "변하지 않는 공통 루프"는 무엇인가?
2. 코드: dataset만 교체했을 때도 코드 본체를 거의 안 바꾸는 이유는?
3. 실험: `temperature`를 0.2와 1.0으로 바꾸면 출력 성향이 어떻게 달라지는가?

## 자주 막히는 지점
- 규모 문제를 원리 문제로 착각(예: 느림 = 알고리즘이 다름).
- "환각"을 버그로만 보고 확률 샘플링 본질을 놓침.

## 검색 키워드
- `BPE tokenizer explained`
- `FlashAttention overview`
- `KV cache decoding`
- `supervised fine tuning llm`
- `rlhf basic pipeline`
- `speculative decoding llm`
