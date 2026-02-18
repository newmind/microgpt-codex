---
step_id: "00"
title: "전체 지도: microGPT가 무엇을 최소 단위로 보여주는가"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/"
  - "https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95"
estimated_time_min: 60
prerequisites:
  - "Python 3.10+"
  - "문자열/리스트/for문 이해"
keywords:
  - "next token prediction"
  - "document completion"
  - "training loop"
  - "inference loop"
---

# Step 00

## 이번 단계 목표
- microGPT의 전체 구성요소를 한 번에 본다.
- 이후 단계에서 무엇이 하나씩 추가되는지 맵을 만든다.
- "LLM은 결국 다음 토큰 예측"이라는 관점을 고정한다.

## 원저자 설명(번역)
- 저자는 microGPT를 "의존성 없는 순수 파이썬 단일 파일"로 소개한다.
- 핵심 주장: 데이터셋, 토크나이저, 오토그라드, GPT 구조, 옵티마이저, 학습 루프, 추론 루프가 있으면 알고리즘 본질은 완성된다.
- 나머지는 대부분 "속도/규모/엔지니어링 최적화"다.

## 쉽게 이해하기(비유)
- 공장 비유로 보면:
  - 데이터셋: 원자재
  - 토크나이저: 원자재 규격화
  - 모델: 가공 기계
  - 손실(loss): 불량률 지표
  - 옵티마이저: 기계 미세조정 엔지니어
  - 추론: 조정 끝난 기계로 새 제품 생산

## 코드 따라가기
1. `microgpt.py`는 크게 7 블록으로 읽는다.
2. 각 블록이 한 줄로 무엇을 하는지 적는다.
3. 아직 수식은 깊게 들어가지 말고, 데이터가 어디서 들어와 어디로 흐르는지만 확인한다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-00
cp sources/microgpt/originals/microgpt.py practice/microgpt/step-00/microgpt.py
cd practice/microgpt/step-00
python3 microgpt.py
```

### Expected Output
```text
num docs: 32033
vocab size: 27
num params: ...
step    1 / 1000 | loss ...
...
--- inference (new, hallucinated names) ---
sample  1: ...
```

## Mermaid 그림
```mermaid
flowchart LR
    A[Dataset docs] --> B[Tokenizer token ids]
    B --> C[GPT forward]
    C --> D[Loss]
    D --> E[Backward]
    E --> F[Adam update]
    F --> C
    C --> G[Inference sampling]
```

## 체크포인트
1. 개념: 왜 "다음 토큰 예측"으로 문서 생성이 가능한가?
2. 코드: `loss.backward()`가 호출되는 위치는 학습 루프의 어디인가?
3. 실험: `num_steps`를 100에서 1000으로 바꾸면 결과가 어떻게 달라질까?

## 자주 막히는 지점
- "LLM은 대화 모델"로만 생각하는 습관: 먼저 문서 완성 모델로 이해해야 한다.
- 처음부터 모든 수식을 이해하려고 함: 지금은 데이터 흐름만 잡아도 충분하다.

## 검색 키워드
- `next token prediction intuition`
- `language model as document completer`
- `gpt training loop explained`
