---
step_id: "03"
title: "train2: Value 기반 autograd로 수동 미분 제거"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#autograd"
  - "https://www.youtube.com/watch?v=VMj-3S1tku0"
  - "https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a"
estimated_time_min: 90
prerequisites:
  - "Step 02 완료"
  - "연산이 그래프로 연결된다는 개념"
keywords:
  - "autograd"
  - "computation graph"
  - "topological sort"
  - "backpropagation"
---

# Step 03

## 이번 단계 목표
- 수동 gradient 코드를 제거하고 자동 미분으로 바꾸는 이유를 이해한다.
- `Value` 객체가 forward/backward를 어떻게 연결하는지 설명할 수 있다.

## 원저자 설명(번역)
- `train2.py`는 `train1.py`와 같은 모델/학습 구조를 유지한다.
- 차이점은 gradient 계산: 이제 연산마다 local gradient를 기록하고 `backward()`가 체인룰을 자동 적용한다.
- 결과적으로 학습 루프는 단순화된다: `forward -> loss.backward() -> update`.

## 쉽게 이해하기(비유)
- 레고 블록 비유:
  - 각 연산 블록은 "입력으로 출력 만들기"(forward)와 "출력이 변할 때 입력이 얼마나 변하는지"(local gradient)를 안다.
  - 전체 그래프를 역순으로 지나가며 영향을 누적하면 전체 미분이 된다.

## 코드 따라가기
1. `Value.data`, `Value.grad`, `children`, `local_grads` 필드를 읽는다.
2. `__add__`, `__mul__`에서 local gradient가 어떻게 저장되는지 확인한다.
3. `backward()`의 topological order 구성과 역순 순회를 확인한다.
4. 학습 루프에서 파라미터 업데이트 후 `grad=0` 초기화를 확인한다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-03
cp sources/microgpt/originals/train2.py practice/microgpt/step-03/train2.py
cd practice/microgpt/step-03
python3 train2.py
```

### 미니 실험
`a=2, b=3`일 때 `f=(a*b+b).log()` 형태를 `Value`로 계산하고 `backward()` 결과를 출력해 본다.

### Expected Output
```text
num docs: ...
vocab size: ...
num params: ...
step    1 / ... | loss ...
...
# 미니 실험에서는 a.grad, b.grad가 0이 아닌 값으로 출력
```

## Mermaid 그림
```mermaid
graph TD
    A[a] --> C[mul]
    B[b] --> C
    B --> D[add]
    C --> D
    D --> E[log]
    E --> F[loss]
    F --> G[backward]
```

## 체크포인트
1. 개념: local gradient와 전체 gradient의 차이는 무엇인가?
2. 코드: `backward()`에서 topological order가 필요한 이유는?
3. 실험: `relu`를 지날 때 gradient가 0이 되는 경우를 만들 수 있는가?

## 자주 막히는 지점
- `grad` 누적(`+=`)을 대입(`=`)으로 오해해서 값이 사라지는 실수.
- 역전파 순서를 무시하면 일부 노드 gradient가 누락된다.

## 검색 키워드
- `autograd from scratch python`
- `topological order backprop`
- `local gradient chain rule`
