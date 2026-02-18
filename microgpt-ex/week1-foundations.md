# 1주차: 기초 (bigram ~ autograd)

---

## Day 1 — 전체 조감도

**목표**: microGPT의 전체 구성요소를 한 번에 보고, 데이터 흐름을 파악한다.

### 학습 순서

1. **codex `step-00-map.md` 읽기**
   - microGPT의 7개 블록(데이터, 토크나이저, 오토그라드, 모델, 옵티마이저, 학습, 추론)을 확인한다.
   - 공장 비유: 데이터=원자재, 모델=가공기계, 손실=불량률, 옵티마이저=미세조정 엔지니어

2. **microgpt.py 실행**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-00
   cp sources/microgpt/originals/microgpt.py practice/microgpt/step-00/
   cd practice/microgpt/step-00
   python3 microgpt.py
   ```
   - loss가 ~3.3에서 ~2.37로 내려가는 것을 확인한다.
   - 생성된 이름 20개를 살펴본다.

3. **jmicrogpt `01_what_is_llm.md` 읽기**
   - "LLM은 다음 토큰을 예측하는 기계"라는 핵심을 고정한다.
   - microGPT vs GPT-4 비교표를 확인한다 (원리는 동일, 규모만 다름).

### 체크포인트

- [ ] "다음 토큰 예측"으로 문서 생성이 어떻게 가능한지 설명할 수 있는가?
- [ ] `loss.backward()`가 학습 루프의 어디에서 호출되는지 찾았는가?
- [ ] `num_steps`를 100으로 바꿔봤을 때 loss 차이를 확인했는가?

---

## Day 2 — 데이터와 토크나이저

**목표**: 텍스트가 숫자(토큰 ID)로 변환되는 과정을 이해한다.

### 학습 순서

1. **jmicrogpt `02_data_and_tokens.md` 읽기**
   - 문자 단위 토크나이저: a-z 각각이 토큰 ID 0~25
   - BOS(Beginning of Sequence) 토큰의 역할: 문서 시작/끝 경계
   - vocab_size = 27 (26글자 + BOS)

2. **codex `step-01-train0-bigram.md` 서두 읽기**
   - 데이터셋 로딩, 셔플, 토큰화 부분만 먼저 확인한다.

3. **코드에서 직접 확인**
   ```python
   # microgpt.py 또는 train0.py의 토크나이저 부분을 열어서 확인
   uchars = sorted(set(''.join(docs)))
   print(uchars)          # ['a', 'b', ..., 'z']
   print(len(uchars))     # 26
   BOS = len(uchars)      # 26
   vocab_size = len(uchars) + 1  # 27
   ```

### 체크포인트

- [ ] "emma"를 토큰 시퀀스로 변환하면 어떻게 되는가? (힌트: `[BOS, e, m, m, a, BOS]`)
- [ ] BOS 토큰이 없으면 어떤 문제가 생기는가?
- [ ] 프로덕션 토크나이저(BPE)와 문자 토크나이저의 차이를 한 문장으로 설명할 수 있는가?

---

## Day 3 — Bigram 모델

**목표**: 신경망 없이도 "다음 글자 예측"이 가능함을 확인한다.

### 학습 순서

1. **codex `step-01-train0-bigram.md` 전체 읽기**
   - bigram = 현재 토큰이 주어졌을 때 다음 토큰의 빈도를 세는 것
   - 미분/역전파 없이 닫힌형 해(카운팅)로 학습이 끝난다.

2. **train0.py 실행**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-01
   cp sources/microgpt/originals/train0.py practice/microgpt/step-01/
   cd practice/microgpt/step-01
   python3 train0.py
   ```

3. **코드 분석**
   - 카운트 테이블의 행/열 의미를 확인한다.
   - 행 정규화 → 확률 분포 변환 과정을 따라간다.
   - 생성(sampling) 부분: 현재 토큰 행에서 확률적으로 다음 토큰을 뽑는다.

4. **실험**
   - 데이터를 10개 이름으로 줄여보면 생성 품질이 어떻게 변하는가?
   - Laplace smoothing(+1)을 제거하면 어떤 문제가 생기는가?

### 체크포인트

- [ ] bigram이 보는 문맥 길이는 몇인가? (답: 1)
- [ ] 카운트 테이블 크기(행 x 열)는?
- [ ] bigram의 한계를 한 문장으로 설명할 수 있는가?

---

## Day 4 — MLP + SGD (수동 기울기)

**목표**: 카운트 테이블을 신경망(MLP)으로 대체하고, 기울기 하강법(SGD)으로 학습하는 방식을 이해한다.

### 학습 순서

1. **codex `step-02-train1-mlp-sgd.md` 읽기**
   - train0 → train1 diff: 카운트 테이블 대신 가중치 행렬(W)이 등장
   - 수동 기울기 계산 (수치 미분 + 해석적 미분)
   - SGD: `p.data -= lr * p.grad`

2. **jmicrogpt `03_embeddings.md` 읽기**
   - 토큰 ID → 벡터 변환의 의미
   - wte(토큰 임베딩)과 wpe(위치 임베딩)의 역할

3. **train1.py 실행**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-02
   cp sources/microgpt/originals/train1.py practice/microgpt/step-02/
   cd practice/microgpt/step-02
   python3 train1.py
   ```

4. **train0.py와 비교**
   - 두 파일을 나란히 열어서 차이를 확인한다.
   - 학습 속도와 생성 품질 차이를 비교한다.

### 체크포인트

- [ ] 수치 미분과 해석적 미분의 차이를 설명할 수 있는가?
- [ ] SGD 한 줄 코드(`p.data -= lr * p.grad`)의 의미를 설명할 수 있는가?
- [ ] 임베딩이 왜 필요한지 (원핫 인코딩의 한계) 설명할 수 있는가?

---

## Day 5 — Autograd (자동 미분)

**목표**: Value 클래스를 통해 자동 미분이 어떻게 동작하는지 이해하고, 직접 구현한다.

### 학습 순서

1. **codex `step-03-train2-autograd.md` 읽기**
   - train1 → train2 diff: 수동 기울기 코드가 사라지고 `loss.backward()` 한 줄로 대체
   - Value 클래스: 값(data)과 기울기(grad)를 동시에 관리
   - 연산 그래프 → 위상 정렬 → 역순 순회 → 연쇄 법칙 적용

2. **jmicrogpt `04_autograd.md` 읽기**
   - 지역 미분(local gradient) 테이블: +, ×, pow, log, exp, relu
   - `z = x * y + b` 예제로 역전파 전체 과정을 손으로 따라간다.
   - `+=` (누적)이 필요한 이유: 그래프가 분기할 때 여러 경로의 기울기를 합산

3. **train2.py 실행 및 비교**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-03
   cp sources/microgpt/originals/train2.py practice/microgpt/step-03/
   cd practice/microgpt/step-03
   python3 train2.py
   ```
   - train1.py와 출력을 비교한다 (동일한 결과, 다른 구현).

4. **jmicrogpt exercise 01 풀기** (핵심 실습)
   ```bash
   cd /Users/jgkim/src/tests/nanogpt/jmicrogpt/exercises
   python3 01_value_class.py  # TODO 부분을 채워서 실행
   ```
   - `__add__`, `__mul__`, `__pow__`, `log`, `exp`, `relu` 구현
   - `backward()` 메서드 구현
   - 테스트 함수(test_add, test_mul, test_chain_rule, test_loss) 통과 확인
   - 막히면 `solutions/01_value_class_sol.py` 참조

5. **검증 실험**
   ```python
   # 수치 미분으로 autograd 결과 검증
   a = Value(2.0)
   b = Value(3.0)
   c = a * b
   L = c + a
   L.backward()
   print(a.grad)   # 4.0 (dL/da = b + 1 = 3 + 1)
   print(b.grad)   # 2.0 (dL/db = a = 2)
   ```

### 체크포인트

- [ ] Value 클래스의 `_children`과 `_local_grads`의 역할을 설명할 수 있는가?
- [ ] `backward()`에서 왜 위상 정렬(topological sort)이 필요한가?
- [ ] exercise 01의 모든 테스트를 통과했는가?
- [ ] PyTorch의 `loss.backward()`와 microgpt의 `loss.backward()`가 알고리즘적으로 동일한 이유를 설명할 수 있는가?

---

## 1주차 마무리

1주차를 마치면 다음을 달성해야 한다:

- bigram(카운팅) → MLP(신경망) → autograd(자동 미분)으로 이어지는 진화를 설명할 수 있다.
- Value 클래스를 직접 구현하여 역전파가 동작하는 것을 확인했다.
- train0, train1, train2의 차이를 코드 수준에서 이해한다.

**다음**: [week2-transformer.md](week2-transformer.md) — Attention, 전체 GPT, Adam, 추론
