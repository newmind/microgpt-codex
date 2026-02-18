# 2주차: 트랜스포머 (attention ~ inference)

---

## Day 6 — Attention (어텐션 메커니즘)

**목표**: 토큰이 과거 토큰의 정보를 "참조"하는 Self-Attention을 이해하고 직접 구현한다.

### 학습 순서

1. **codex `step-04-train3-attention.md` 읽기**
   - train2 → train3 diff: 단순 MLP에 Position Embedding + Single-Head Attention + RMSNorm + 잔차연결 추가
   - Attention의 핵심: Q(질의), K(키), V(값)
     - Q = "내가 찾는 것", K = "내가 가진 것", V = "선택되면 제공할 것"
   - KV 캐시: 이전 위치의 K, V를 저장하여 재사용
   - 문맥(context)이 생기면서 bigram을 넘어선다.

2. **jmicrogpt `05_attention.md` 읽기**
   - 스케일드 닷 프로덕트 어텐션 수식: `softmax(QK^T / sqrt(d_k)) V`
   - 어텐션 가중치의 의미: 어느 과거 토큰에 얼마나 주의를 기울이는가
   - head_dim = n_embd / n_head

3. **train3.py 실행**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-04
   cp sources/microgpt/originals/train3.py practice/microgpt/step-04/
   cd practice/microgpt/step-04
   python3 train3.py
   ```
   - train2.py와 loss 수렴 속도, 생성 품질을 비교한다.

4. **jmicrogpt exercise 02 풀기** (핵심 실습)
   ```bash
   cd /Users/jgkim/src/tests/nanogpt/jmicrogpt/exercises
   python3 02_softmax_attention.py  # TODO 부분을 채워서 실행
   ```
   - `softmax_naive()`, `softmax_stable()` 구현
   - `dot_product()` 구현
   - `single_head_attention()` 구현
   - `causal_attention()` 구현 (미래 토큰을 보지 못하게 마스킹)
   - `multi_head_attention()` 구현
   - 막히면 `solutions/02_softmax_attention_sol.py` 참조

### 체크포인트

- [ ] Q, K, V 각각의 역할을 자기 말로 설명할 수 있는가?
- [ ] softmax에서 max를 빼는 이유(수치 안정성)를 설명할 수 있는가?
- [ ] RMSNorm이 하는 일(벡터 크기 정규화)을 설명할 수 있는가?
- [ ] 잔차연결(residual connection)이 왜 필요한가?
- [ ] exercise 02의 모든 구현을 완료했는가?

---

## Day 7 — Full GPT 아키텍처

**목표**: Multi-Head Attention + 다중 레이어로 전체 GPT 구조를 완성한다.

### 학습 순서

1. **codex `step-05-train4-full-gpt.md` 읽기**
   - train3 → train4 diff: single-head → multi-head, n_layer 루프 추가
   - Multi-Head Attention:
     - 각 헤드가 서로 다른 패턴을 학습 (예: 한 헤드는 모음 패턴, 다른 헤드는 자음 연속 패턴)
     - 헤드 출력을 concat하고 `attn_wo`로 합산
   - 레이어 반복: Attention(통신) → MLP(계산)의 반복

2. **jmicrogpt `06_transformer_block.md` 읽기**
   - 트랜스포머 블록 구조: RMSNorm → Attention → 잔차 → RMSNorm → MLP → 잔차
   - MLP의 역할: 위치별 독립 계산 (attention은 통신, MLP는 사고)
   - 확장 비율: MLP 내부는 n_embd의 4배로 확장 후 다시 축소

3. **train4.py 실행**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-05
   cp sources/microgpt/originals/train4.py practice/microgpt/step-05/
   cd practice/microgpt/step-05
   python3 train4.py
   ```

4. **실험**
   - `n_head`를 1, 2, 4로 바꿔보며 loss 차이를 관찰한다.
   - `n_layer`를 1, 2로 바꿔보며 학습 속도 차이를 확인한다.
   - 파라미터 수(`len(params)`) 변화를 출력해본다.

### 체크포인트

- [ ] Multi-Head가 Single-Head보다 나은 이유를 설명할 수 있는가?
- [ ] n_head=4, n_embd=16일 때 head_dim은? (답: 4)
- [ ] Attention과 MLP의 역할 차이를 한 문장으로 설명할 수 있는가?
- [ ] `n_layer`를 늘리면 파라미터 수가 어떻게 변하는가?

---

## Day 8 — Adam 옵티마이저

**목표**: SGD에서 Adam으로 바뀌면서 학습이 어떻게 개선되는지 이해한다.

### 학습 순서

1. **codex `step-06-train5-adam.md` 읽기**
   - train4 → train5 diff: SGD를 Adam으로 교체
   - Adam의 두 가지 버퍼:
     - `m`: 기울기의 이동 평균 (모멘텀, 굴러가는 공처럼)
     - `v`: 기울기 제곱의 이동 평균 (파라미터별 학습률 적응)
   - bias correction: `m_hat`, `v_hat` — 초기 0 상태 보정
   - 학습률 감쇠: `lr_t = lr * (1 - step / num_steps)`

2. **jmicrogpt `07_training.md` 읽기**
   - 전체 학습 루프: 토큰화 → forward → loss → backward → update
   - cross-entropy loss의 의미: 모델이 정답에 얼마나 놀라는가
   - Adam 수식과 직관적 이해

3. **train5.py 실행 및 비교**
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex
   mkdir -p practice/microgpt/step-06
   cp sources/microgpt/originals/train5.py practice/microgpt/step-06/
   cd practice/microgpt/step-06
   python3 train5.py
   ```
   - train4.py(SGD)와 train5.py(Adam)의 loss 수렴 속도를 비교한다.

4. **실험**
   - `learning_rate`를 0.001, 0.01, 0.1로 바꿔보며 학습 안정성을 관찰한다.
   - `num_steps`를 2000으로 늘려보며 loss가 더 내려가는지 확인한다.
   - `beta1`, `beta2`를 극단값(0.1, 0.999)으로 바꿔보고 변화를 관찰한다.

### 체크포인트

- [ ] Adam이 SGD보다 나은 두 가지 이유(모멘텀, 적응적 학습률)를 설명할 수 있는가?
- [ ] bias correction이 왜 필요한가? (초기 m, v가 0이면 어떤 문제?)
- [ ] train5.py = microgpt.py 임을 확인했는가?

---

## Day 9 — 추론(Inference) & 실험

**목표**: 학습된 모델로 텍스트를 생성하는 과정을 이해하고, 다양한 실험을 수행한다.

### 학습 순서

1. **codex `step-07-microgpt-to-chatgpt.md` 읽기**
   - microGPT → 실제 GPT로의 확장 경로
   - 데이터, 토크나이저, 아키텍처, 학습, 후처리(SFT/RL), 추론 각각의 스케일업

2. **jmicrogpt `08_inference.md` 읽기**
   - 자기회귀(autoregressive) 생성: BOS → 토큰 생성 → 다시 입력 → 반복
   - temperature의 역할:
     - 0에 가까움 → greedy (가장 높은 확률만 선택)
     - 1.0 → 학습된 분포 그대로 샘플링
     - 1.0 초과 → 더 다양하고 예측 불가능한 생성

3. **jmicrogpt exercise 03 풀기**
   ```bash
   cd /Users/jgkim/src/tests/nanogpt/jmicrogpt/exercises
   python3 03_run_microgpt.py         # 기본 실행
   python3 03_run_microgpt.py fast    # 빠른 모드 (100 스텝)
   python3 03_run_microgpt.py temp    # temperature 실험
   ```
   - temperature 0.3, 0.5, 0.8, 1.0, 1.5에서 생성 결과를 비교한다.

4. **자유 실험** (microgpt.py를 직접 수정)
   ```bash
   cd /Users/jgkim/src/tests/gpt/microgpt-codex/practice/microgpt/step-00
   # microgpt.py를 편집하며 실험
   ```

   시도해볼 실험:
   - `n_embd`를 32로 늘려보기 → 파라미터 수와 loss 변화 확인
   - `n_layer`를 2로 늘려보기
   - `num_steps`를 3000으로 늘려보기
   - 다른 데이터셋 사용: 도시 이름, 포켓몬 이름 등의 텍스트 파일로 교체

### 체크포인트

- [ ] temperature가 0.1일 때와 2.0일 때 생성 결과의 차이를 체감했는가?
- [ ] 자기회귀 생성 루프의 종료 조건은 무엇인가? (BOS 토큰 또는 block_size)
- [ ] "환각(hallucination)"이 microGPT와 ChatGPT에서 동일한 메커니즘인 이유를 설명할 수 있는가?

---

## Day 10 — 종합 복습 & 확장

**목표**: 전체 과정을 되짚고, 다음 학습 방향을 설정한다.

### 종합 복습

1. **train0 ~ train5 순서대로 재실행**
   - 각 단계에서 추가된 것이 무엇이었는지 한 줄로 정리한다:

   | 파일 | 추가된 것 |
   |------|----------|
   | train0.py | bigram 카운팅 (신경망 없음) |
   | train1.py | MLP + 수동 기울기 + SGD |
   | train2.py | Autograd (Value 클래스) |
   | train3.py | 위치 임베딩 + Single-Head Attention + RMSNorm + 잔차연결 |
   | train4.py | Multi-Head Attention + 레이어 루프 |
   | train5.py | Adam 옵티마이저 = microgpt.py |

2. **codex `glossary-keywords.md` 훑어보기**
   - 모르는 용어가 있으면 해당 검색 키워드로 추가 학습한다.

3. **jmicrogpt exercises 풀이 확인**
   - 직접 구현한 코드와 `solutions/` 폴더의 풀이를 비교한다.
   - 차이점이 있다면 어느 쪽이 더 나은지 분석한다.

### 확장 실험 아이디어

- **데이터셋 교체**: 한국어 이름, 영단어 목록, 짧은 시(poem) 등
- **모델 크기 키우기**: n_embd=32, n_head=8, n_layer=2로 확장
- **PyTorch 포팅**: microgpt.py의 Value를 `torch.tensor`로 대체해보기
- **시각화**: loss 곡선 그리기 (matplotlib), attention weight 시각화
- **비교 논문 읽기**: "Attention Is All You Need" 원문과 microgpt 대조

### 최종 체크포인트

- [ ] "LLM은 다음 토큰 예측기" — 이 한 줄을 코드 수준에서 뒷받침할 수 있는가?
- [ ] train0에서 train5까지의 진화를 5분 안에 설명할 수 있는가?
- [ ] 하이퍼파라미터를 바꿔 실험해보았고, 결과 차이를 해석할 수 있는가?
- [ ] "Everything else is just efficiency"가 의미하는 바를 이해했는가?

---

## 2주차 마무리

2주간의 학습을 마치면:

- GPT의 전체 알고리즘을 200줄 코드로 설명할 수 있다.
- 카운팅 → 신경망 → 자동미분 → 어텐션 → 트랜스포머 → Adam의 진화 과정을 이해한다.
- 직접 Value 클래스와 Attention을 구현해 본 경험이 있다.
- microGPT와 ChatGPT가 규모만 다르고 원리는 동일하다는 것을 체감했다.

**추천 다음 단계**: Karpathy의 [nanoGPT](https://github.com/karpathy/nanoGPT)로 PyTorch + GPU 기반 학습으로 확장
