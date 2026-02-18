---
step_id: "02"
title: "train1: MLP + SGD, 수동 gradient의 감각"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#progression"
  - "https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a"
estimated_time_min: 90
prerequisites:
  - "Step 01 완료"
  - "함수 입력을 조금 바꾸면 출력이 변한다는 직관"
keywords:
  - "finite difference"
  - "analytic gradient"
  - "cross entropy"
  - "sgd"
---

# Step 02

## 이번 단계 목표
- 카운팅 모델을 미분 가능한 신경망(MLP)으로 바꾸는 이유를 이해한다.
- 수치미분과 해석미분이 같은 방향을 가리킨다는 감각을 얻는다.

## 원저자 설명(번역)
- `train1.py`는 `train0.py`의 카운팅 대신 MLP를 사용한다.
- 학습은 "오차를 줄이는 방향으로 파라미터를 조금씩 이동"시키는 SGD로 진행한다.
- gradient는 두 방식(수치/해석)으로 계산해 일치성을 확인할 수 있다.

## 쉽게 이해하기(비유)
- 등산 비유:
  - loss는 고도
  - gradient는 가장 가파르게 내려가는 화살표
  - SGD는 작은 보폭으로 그 방향으로 내려가는 행동

## 코드 따라가기
1. `token_id -> embedding -> hidden -> logits -> softmax` 경로를 본다.
2. 정답 다음 토큰의 확률이 높아지도록 cross-entropy loss를 계산한다.
3. gradient를 구해 파라미터를 `p = p - lr * grad`로 업데이트한다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-02
cp sources/microgpt/originals/train1.py practice/microgpt/step-02/train1.py
cd practice/microgpt/step-02
python3 train1.py
```

### Expected Output
```text
num docs: ...
vocab size: ...
num params: ...
step    1 / ... | loss ...
...
```

## Mermaid 그림
```mermaid
flowchart LR
    A[token_id] --> B[Embedding lookup]
    B --> C[Hidden layer]
    C --> D[Logits]
    D --> E[Softmax]
    E --> F[Cross-entropy loss]
    F --> G[Gradient]
    G --> H[SGD update]
```

## 체크포인트
1. 개념: 카운팅 대비 MLP가 갖는 표현력 이점은 무엇인가?
2. 코드: `logits -> softmax -> loss` 연결에서 정답 토큰은 어디에 쓰이는가?
3. 실험: `learning_rate`를 10배 키우면 loss 곡선이 어떻게 변하나?

## 자주 막히는 지점
- 수치미분은 느리지만 검증용으로 중요하다는 점을 놓치기 쉽다.
- loss가 순간적으로 올라가는 구간을 버그로 오해할 수 있다(학습은 노이즈가 있다).

## 검색 키워드
- `finite difference gradient check`
- `cross entropy from logits`
- `sgd optimization intuition`
