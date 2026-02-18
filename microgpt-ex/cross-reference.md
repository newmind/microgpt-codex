# 교차 참조표: microgpt-codex vs jmicrogpt

두 프로젝트에서 같은 개념이 어디에 있는지 빠르게 찾기 위한 참조표.

---

## 개념별 매핑

| 개념 | codex 문서 | codex 코드 | jmicrogpt 문서 | jmicrogpt 실습 |
|------|-----------|-----------|---------------|---------------|
| 전체 조감도 | `step-00-map.md` | `microgpt.py` | `01_what_is_llm.md` | — |
| 데이터 & 토큰 | `step-01` 서두 | `train0.py` L1-20 | `02_data_and_tokens.md` | — |
| Bigram 카운팅 | `step-01-train0-bigram.md` | `train0.py` | — | — |
| 임베딩 (wte, wpe) | `step-02` | `train1.py` | `03_embeddings.md` | — |
| MLP + SGD | `step-02-train1-mlp-sgd.md` | `train1.py` | — | — |
| Autograd / Value | `step-03-train2-autograd.md` | `train2.py` | `04_autograd.md` | `exercises/01_value_class.py` |
| Softmax | `step-04` | `train3.py` | `05_attention.md` | `exercises/02_softmax_attention.py` |
| Single-Head Attention | `step-04-train3-attention.md` | `train3.py` | `05_attention.md` | `exercises/02_softmax_attention.py` |
| RMSNorm | `step-04` | `train3.py` | `06_transformer_block.md` | — |
| 잔차연결 (Residual) | `step-04` | `train3.py` | `06_transformer_block.md` | — |
| Multi-Head Attention | `step-05-train4-full-gpt.md` | `train4.py` | `05_attention.md` | `exercises/02_softmax_attention.py` |
| MLP 블록 (FC1→ReLU→FC2) | `step-05` | `train4.py` | `06_transformer_block.md` | — |
| 레이어 반복 (n_layer) | `step-05` | `train4.py` | `06_transformer_block.md` | — |
| Adam 옵티마이저 | `step-06-train5-adam.md` | `train5.py` | `07_training.md` | — |
| 학습 루프 | `step-06` | `train5.py` | `07_training.md` | — |
| Cross-entropy loss | `step-06` | `train5.py` | `07_training.md` | — |
| 추론 / 생성 | `step-07-microgpt-to-chatgpt.md` | `microgpt.py` | `08_inference.md` | `exercises/03_run_microgpt.py` |
| Temperature | `step-07` | `microgpt.py` | `08_inference.md` | `exercises/03_run_microgpt.py` |
| 용어집 / 키워드 | `glossary-keywords.md` | — | — | — |

---

## 코드 진화 단계 매핑

| 단계 | codex 코드 | 추가된 것 | 대응하는 jmicrogpt 개념 문서 |
|------|-----------|----------|---------------------------|
| 0 | `train0.py` | bigram 카운팅 (신경망 없음) | `01`, `02` |
| 1 | `train1.py` | MLP + 수동 기울기 + SGD | `03` (임베딩) |
| 2 | `train2.py` | Autograd (Value 클래스) | `04` (자동미분) |
| 3 | `train3.py` | 위치 임베딩 + Single-Head Attention + RMSNorm + 잔차 | `05` (어텐션) |
| 4 | `train4.py` | Multi-Head + n_layer 루프 | `06` (트랜스포머 블록) |
| 5 | `train5.py` | Adam 옵티마이저 = microgpt.py | `07` (학습), `08` (추론) |

---

## 실습 과제 매핑

| jmicrogpt 실습 | 핵심 구현 내용 | 관련 codex 코드 | 풀이 |
|---------------|--------------|----------------|------|
| `exercises/01_value_class.py` | Value 클래스 (add, mul, pow, log, exp, relu, backward) | `train2.py`의 Value 클래스 | `solutions/01_value_class_sol.py` |
| `exercises/02_softmax_attention.py` | softmax, dot_product, single/causal/multi-head attention | `train3.py`, `train4.py`의 attention 함수 | `solutions/02_softmax_attention_sol.py` |
| `exercises/03_run_microgpt.py` | 전체 microGPT 실행, temperature 실험 | `train5.py` = `microgpt.py` | — (실행 중심) |

---

## 막힐 때 참조 경로

| 상황 | 먼저 볼 자료 | 다음으로 볼 자료 |
|------|------------|----------------|
| 개념이 안 잡힘 | jmicrogpt 문서 (개념 설명 상세) | codex 문서 (비유, 체크포인트) |
| 코드가 이해 안 됨 | codex 단계 문서 (코드 따라가기 섹션) | 이전 단계 코드와 diff 비교 |
| 수식이 어려움 | jmicrogpt `04_autograd.md` (수식 풀이) | Karpathy [micrograd 영상](https://www.youtube.com/watch?v=VMj-3S1tku0) |
| 실습에서 막힘 | jmicrogpt `solutions/` 폴더 | codex의 해당 단계 원본 코드 |
| 용어가 낯섦 | codex `glossary-keywords.md` | 해당 키워드로 웹 검색 |
| 전체 흐름을 잃음 | codex `step-00-map.md` | jmicrogpt `01_what_is_llm.md` |

---

## 프로젝트 경로 요약

```
microgpt-codex (코드 진화 중심)
  문서:  docs/microgpt/step-00 ~ step-07, glossary-keywords.md
  소스:  sources/microgpt/originals/train0~train5.py, microgpt.py
  실습:  practice/microgpt/step-XX/ (직접 생성하여 사용)

jmicrogpt (개념 + 실습 중심)
  경로:  /Users/jgkim/src/tests/nanogpt/jmicrogpt/
  문서:  docs/01~08_*.md
  소스:  microgpt.py (한국어 주석 포함)
  실습:  exercises/01~03, solutions/
```
