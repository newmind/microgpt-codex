---
step_id: "04"
title: "train3: 위치 임베딩 + single-head attention으로 문맥 보기"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#architecture"
  - "https://karpathy.github.io/2026/02/12/microgpt/#progression"
  - "https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a"
estimated_time_min: 90
prerequisites:
  - "Step 03 완료"
  - "벡터 내적의 직관(유사도 점수)"
keywords:
  - "self-attention"
  - "causal attention"
  - "rmsnorm"
  - "residual connection"
---

# Step 04

## 이번 단계 목표
- 모델이 "현재 글자만" 보던 상태에서 "이전 문맥"을 보도록 확장되는 과정을 이해한다.
- Q/K/V, 위치 임베딩, residual의 역할을 구분할 수 있다.

## 원저자 설명(번역)
- `train3.py`는 GPT 구조가 처음으로 드러나는 단계다.
- 추가 요소: 위치 임베딩, 단일 헤드 attention, rmsnorm, residual, 분리된 `lm_head`.
- 아직 multi-head/layer 확장은 없지만 구조 뼈대는 이미 GPT다.

## 쉽게 이해하기(비유)
- 회의 비유:
  - Q는 "내가 지금 궁금한 것"
  - K는 "각 과거 토큰이 갖고 있는 표지"
  - V는 "실제로 가져올 내용"
  - Q와 K를 비교해 누구 말을 얼마나 들을지(attention weight) 정한다.

## 코드 따라가기
1. `tok_emb + pos_emb`로 입력 표현을 만든다.
2. `linear`로 `q, k, v`를 계산한다.
3. `q·k`로 점수를 만들고 `softmax`로 가중치를 만든다.
4. 가중합한 `v`를 residual stream에 합친다.
5. MLP 블록을 한 번 더 거쳐 logits를 만든다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-04
cp sources/microgpt/originals/train3.py practice/microgpt/step-04/train3.py
cd practice/microgpt/step-04
python3 train3.py
```

### 미니 실험
- `block_size`를 8로 줄여 문맥 창을 작게 만든다.
- 생성 결과가 짧고 단순해지는지 관찰한다.

### Expected Output
```text
num docs: ...
vocab size: ...
num params: ...
step    1 / ... | loss ...
...
--- inference ---
sample  1: ...
```

## Mermaid 그림
```mermaid
flowchart LR
    A[Token + Pos Embedding] --> B[RMSNorm]
    B --> C[Q,K,V projection]
    C --> D[Attention weights]
    D --> E[Weighted sum of V]
    E --> F[Residual add]
    F --> G[MLP]
    G --> H[Residual add]
    H --> I[Logits]
```

## 체크포인트
1. 개념: 위치 임베딩이 없으면 어떤 정보가 사라지는가?
2. 코드: `keys`/`values` 리스트를 누적하는 이유는?
3. 실험: `block_size`를 줄였을 때 어떤 패턴 손실이 보이는가?

## 자주 막히는 지점
- attention이 "미래 토큰"까지 본다고 오해하기 쉽다(여기서는 과거/현재만 사용).
- residual을 단순 중복으로 보는 실수(정보 보존 경로가 핵심).

## 검색 키워드
- `self attention explained simply`
- `causal language model attention`
- `rmsnorm vs layernorm`
