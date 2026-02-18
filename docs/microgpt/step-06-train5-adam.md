---
step_id: "06"
title: "train5: Adam으로 최종 microGPT 학습 루프 완성"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#training-loop"
  - "https://karpathy.github.io/2026/02/12/microgpt/#progression"
  - "https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a"
estimated_time_min: 90
prerequisites:
  - "Step 05 완료"
  - "기본 SGD 동작 이해"
keywords:
  - "adam optimizer"
  - "momentum"
  - "adaptive learning rate"
  - "learning rate decay"
---

# Step 06

## 이번 단계 목표
- SGD와 Adam의 실전 차이를 loss 곡선으로 체감한다.
- `train5.py`가 왜 최종 `microgpt.py`와 사실상 동일한지 확인한다.

## 원저자 설명(번역)
- `train5.py`는 구조적으로 `train4.py`와 동일하고 optimizer만 Adam으로 바뀐다.
- Adam은 파라미터별로 gradient의 평균/제곱평균을 추적해 더 안정적인 업데이트를 만든다.
- 이 단계가 progression의 마지막 조각이다.

## 쉽게 이해하기(비유)
- SGD는 "항상 같은 보폭"으로 내려가는 느낌.
- Adam은 "최근 경사 방향/진동을 기억"해서 파라미터마다 보폭을 다르게 조절한다.
- 울퉁불퉁한 지형에서 덜 흔들리고 내려가기 쉽다.

## 코드 따라가기
1. `m`, `v` 버퍼(1차/2차 모멘트)를 초기화한다.
2. 매 step에서 `m_hat`, `v_hat` bias correction을 계산한다.
3. `p.data -= lr * m_hat / (sqrt(v_hat) + eps)` 업데이트를 확인한다.
4. 선형 learning rate decay(`lr_t`)가 언제 어떻게 줄어드는지 본다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-06
cp sources/microgpt/originals/train5.py practice/microgpt/step-06/train5.py
cd practice/microgpt/step-06
python3 train5.py
```

### 미니 실험
- 같은 초기 seed로 `train4.py(SGD)`와 `train5.py(Adam)`의 초반 200 step loss를 비교한다.
- `beta1`, `beta2`를 바꿔 흔들림/수렴속도 변화를 본다.

### Expected Output
```text
num docs: ...
vocab size: ...
num params: ...
step    1 / 1000 | loss ...
...
--- inference (new, hallucinated names) ---
sample  1: ...
```

## Mermaid 그림
```mermaid
flowchart LR
    G[grad_t] --> M[m_t = beta1*m + (1-beta1)*g]
    G --> V[v_t = beta2*v + (1-beta2)*g^2]
    M --> MH[m_hat]
    V --> VH[v_hat]
    MH --> U[param update]
    VH --> U
    U --> P[new parameter]
```

## 체크포인트
1. 개념: Adam이 "파라미터별 다른 학습률"처럼 동작하는 이유는?
2. 코드: `eps`는 왜 필요한가?
3. 실험: `beta2`를 낮추면 학습 안정성은 어떻게 바뀌는가?

## 자주 막히는 지점
- bias correction을 생략하면 초반 학습이 비정상적으로 흔들릴 수 있다.
- SGD와 Adam 비교 시 seed/step/hparam을 고정하지 않아 결론이 흐려진다.

## 검색 키워드
- `adam optimizer intuition`
- `bias correction adam`
- `learning rate decay language model`
