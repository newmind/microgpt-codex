---
step_id: "05"
title: "train4: multi-head + layer loop로 GPT 형태 완성"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#progression"
  - "https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a"
estimated_time_min: 90
prerequisites:
  - "Step 04 완료"
  - "반복문 기반 레이어 스택 읽기"
keywords:
  - "multi-head attention"
  - "transformer block"
  - "depth vs width"
  - "state_dict"
---

# Step 05

## 이번 단계 목표
- single-head에서 multi-head로 확장될 때 얻는 이점을 이해한다.
- `n_layer` 반복으로 Transformer 블록이 쌓이는 구조를 추적한다.

## 원저자 설명(번역)
- `train4.py`는 `train3.py` 대비 multi-head와 layer loop가 추가된다.
- 이 단계에서 구조적으로는 최종 GPT와 거의 동일하고, 남은 차이는 optimizer(SGD vs Adam) 정도다.

## 쉽게 이해하기(비유)
- 헤드는 "여러 명의 다른 시각을 가진 독자"다.
- 어떤 헤드는 접두/접미 패턴을, 다른 헤드는 모음-자음 흐름을 더 잘 잡을 수 있다.
- 레이어를 쌓는 것은 "1차 읽기 -> 2차 읽기"처럼 표현을 점점 정제하는 과정이다.

## 코드 따라가기
1. `n_head`, `head_dim` 계산을 확인한다.
2. head별 `q_h, k_h, v_h` 슬라이싱을 본다.
3. 각 head 출력을 이어붙인 후 `attn_wo`로 다시 섞는다.
4. `for li in range(n_layer)`에서 attention+MLP 블록이 반복되는 구조를 확인한다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-05
cp sources/microgpt/originals/train4.py practice/microgpt/step-05/train4.py
cd practice/microgpt/step-05
python3 train4.py
```

### 미니 실험
- `n_head=1,4,8`로 바꿔 loss 하강 속도와 샘플 다양성을 비교한다.
- `n_layer=1,2` 비교로 표현력과 속도의 트레이드오프를 본다.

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
flowchart TD
    A[Input stream] --> B[Block 1: MHA + MLP]
    B --> C[Block 2: MHA + MLP]
    C --> D[... up to n_layer]
    D --> E[lm_head logits]

    subgraph MHA[Multi-head Attention]
      H1[Head 1]
      H2[Head 2]
      H3[Head ...]
      HC[Concatenate + WO]
      H1 --> HC
      H2 --> HC
      H3 --> HC
    end
```

## 체크포인트
1. 개념: multi-head가 single-head보다 일반적으로 유리한 이유는?
2. 코드: head 출력을 concat한 뒤 다시 선형변환(`attn_wo`)하는 이유는?
3. 실험: `n_layer`를 늘렸을 때 어떤 비용(시간/메모리)이 증가하는가?

## 자주 막히는 지점
- `n_embd % n_head == 0` 제약을 놓쳐 shape 오류 발생.
- 레이어가 늘면 항상 품질이 좋아진다고 단정하는 실수.

## 검색 키워드
- `multi-head attention intuition`
- `transformer depth width tradeoff`
- `residual stream transformer`
