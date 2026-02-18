# microGPT 통합 학습 가이드

> Andrej Karpathy의 [microGPT](http://karpathy.github.io/2026/02/12/microgpt/)를 **두 개의 학습 프로젝트**를 병행하여 익히는 가이드입니다.

---

## 학습 목표

- GPT의 학습/추론 루프를 코드 수준에서 설명할 수 있다.
- 빈도표(bigram) → MLP → Autograd → Attention → 전체 GPT → Adam 으로 이어지는 진화 과정을 이해한다.
- 하이퍼파라미터(`num_steps`, `n_embd`, `n_layer`, `n_head`, `temperature`)를 바꿔가며 결과 차이를 해석할 수 있다.
- "Everything else is just efficiency." — 규모만 다를 뿐, 원리는 동일하다는 것을 체감한다.

---

## 두 프로젝트의 역할

이 가이드는 서로 다른 관점의 두 프로젝트를 함께 활용한다.

### A. microgpt-codex — "코드가 어떻게 자라는지 보는" 프로젝트

| 항목 | 내용 |
|------|------|
| 경로 | `../../` (이 저장소 루트) |
| 접근법 | train0 → train1 → ... → train5 = microgpt.py 순서로 코드가 진화 |
| 문서 | `docs/microgpt/step-00` ~ `step-07` + 용어집 |
| 소스 | `sources/microgpt/originals/` (train0~train5, microgpt.py) |
| 실습 방식 | 원본을 `practice/` 폴더에 복사하여 수정·실행 |

**핵심 강점**: 각 단계에서 **정확히 무엇이 추가되었는지** diff로 확인할 수 있다.

### B. jmicrogpt — "개념을 깊이 이해하고 직접 구현하는" 프로젝트

| 항목 | 내용 |
|------|------|
| 경로 | `/Users/jgkim/src/tests/nanogpt/jmicrogpt/` |
| 접근법 | 개념 단위로 분해 (LLM이란? → 토큰 → 임베딩 → 오토그라드 → 어텐션 → 트랜스포머 → 학습 → 추론) |
| 문서 | `docs/01_what_is_llm.md` ~ `08_inference.md` |
| 소스 | `microgpt.py` 단일 파일 (한국어 주석 포함) |
| 실습 | `exercises/` 폴더에 과제 + `exercises/solutions/`에 풀이 |

**핵심 강점**: Value 클래스, softmax/attention 등을 **직접 빈칸 채우기로 구현**하면서 익힌다.

---

## 추천 학습 흐름

하나의 주제를 배울 때 아래 순서를 반복한다:

```
1. 읽기       — codex 단계 문서로 전체 흐름 파악
2. 코드 실행  — codex의 trainX.py를 practice/에 복사하여 실행
3. 개념 복습  — jmicrogpt 문서로 해당 개념을 깊이 이해
4. 직접 구현  — jmicrogpt exercises로 핵심 로직을 직접 작성
5. 체크포인트 — 두 프로젝트의 체크포인트를 스스로 확인
```

---

## 2주 학습 일정

### 1주차: 기초 (bigram ~ autograd)

| Day | 주제 | codex 문서 | codex 코드 | jmicrogpt 문서 | jmicrogpt 실습 |
|-----|------|-----------|-----------|---------------|---------------|
| 1 | 전체 조감도 | step-00 | microgpt.py 실행 | 01_what_is_llm | — |
| 2 | 데이터 & 토큰 | step-01 서두 | — | 02_data_and_tokens | — |
| 3 | Bigram 모델 | step-01 | train0.py | — | — |
| 4 | MLP + SGD | step-02 | train1.py | 03_embeddings | — |
| 5 | Autograd | step-03 | train2.py | 04_autograd | exercise 01 |

상세: [week1-foundations.md](week1-foundations.md)

### 2주차: 트랜스포머 (attention ~ inference)

| Day | 주제 | codex 문서 | codex 코드 | jmicrogpt 문서 | jmicrogpt 실습 |
|-----|------|-----------|-----------|---------------|---------------|
| 6 | Attention | step-04 | train3.py | 05_attention | exercise 02 |
| 7 | Full GPT | step-05 | train4.py | 06_transformer_block | — |
| 8 | Adam 옵티마이저 | step-06 | train5.py | 07_training | — |
| 9 | 추론 & 실험 | step-07 | microgpt.py | 08_inference | exercise 03 |
| 10 | 종합 복습 | — | 전체 재실행 | — | 자유 실험 |

상세: [week2-transformer.md](week2-transformer.md)

---

## 환경 설정

```bash
# Python 3.10+ 필요. 외부 패키지 불필요.
python3 --version

# codex 프로젝트 실습 준비
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-00
cp sources/microgpt/originals/microgpt.py practice/microgpt/step-00/
python3 practice/microgpt/step-00/microgpt.py
```

실행하면 `input.txt`(32,000개 이름 데이터)가 자동 다운로드되고, 1000 스텝 학습 후 새 이름을 생성한다.

---

## 학습 팁

- **코드를 먼저 실행**하고, 출력을 본 뒤에 문서를 읽으면 이해가 빠르다.
- 두 프로젝트의 **같은 개념을 다른 시각**으로 설명하므로, 한쪽에서 막히면 다른 쪽을 참조한다.
- 막힐 때는 codex의 `glossary-keywords.md`에 있는 검색 키워드로 공식 자료를 찾는다.
- 하이퍼파라미터를 바꿔보는 실험은 학습 효과가 크다. `num_steps`, `n_embd`, `temperature` 등을 조절해본다.

---

## 참고 자료

- [Karpathy microGPT 블로그](http://karpathy.github.io/2026/02/12/microgpt/)
- [microGPT 소스 (Gist)](https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95)
- [단계별 리비전 (build_microgpt)](https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a)
- [micrograd 영상 (2.5시간)](https://www.youtube.com/watch?v=VMj-3S1tku0) — Value 클래스/Autograd 상세 설명

---

## 이 가이드의 파일 구조

```
microgpt-ex/
├── README.md               ← 지금 보고 있는 파일
├── week1-foundations.md     ← 1주차 상세 가이드
├── week2-transformer.md    ← 2주차 상세 가이드
└── cross-reference.md      ← 두 프로젝트 교차 참조표
```
