---
step_id: "01"
title: "train0: 카운팅으로 배우는 bigram 언어모델"
source:
  - "https://karpathy.github.io/2026/02/12/microgpt/#progression"
  - "https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a"
estimated_time_min: 75
prerequisites:
  - "Step 00 완료"
  - "확률의 직관(빈도 높은 것이 더 자주 나온다)"
keywords:
  - "bigram language model"
  - "maximum likelihood counting"
  - "frequency table"
---

# Step 01

## 이번 단계 목표
- 신경망 없이도 "다음 글자 생성"이 가능함을 확인한다.
- bigram 카운트 테이블이 사실상 가장 단순한 언어모델임을 이해한다.

## 원저자 설명(번역)
- `train0.py`는 GPT 학습 구조를 유지하되, 모델 박스를 "카운팅"으로 바꾼 버전이다.
- 핵심: 현재 토큰이 주어졌을 때 다음 토큰 분포를 빈도로 직접 계산한다.
- 즉, 미분/역전파 없이 닫힌형 해(카운팅)로 학습이 끝난다.

## 쉽게 이해하기(비유)
- 입력 글자를 "상황 카드"라고 보면, bigram은 카드별로 다음 카드가 얼마나 자주 붙었는지 통계를 적어둔 메모다.
- 예: `a` 뒤에 `n`이 자주 나오면, 샘플링 때 `n`이 잘 뽑힌다.

## 코드 따라가기
1. 데이터셋을 문자 단위 토큰으로 바꾼다.
2. `(현재 토큰, 다음 토큰)` 쌍을 세서 2차원 카운트 테이블을 만든다.
3. 행 단위 정규화로 확률 분포를 만든다.
4. 생성 시 현재 토큰 행에서 확률 샘플링한다.

## 실습
### 따라하기
```bash
cd /Users/jgkim/src/tests/gpt/microgpt-codex
mkdir -p practice/microgpt/step-01
cp sources/microgpt/originals/train0.py practice/microgpt/step-01/train0.py
cd practice/microgpt/step-01
python3 train0.py
```

### Expected Output
```text
num docs: ...
vocab size: ...
step ... | loss ...   # 또는 카운팅 기반 지표
--- inference ---
sample  1: ...
```

## Mermaid 그림
```mermaid
flowchart TD
    A[Current token t] --> B[Count table row for t]
    B --> C[Normalize to probabilities]
    C --> D[Sample next token]
    D --> A
```

## 체크포인트
1. 개념: bigram이 보는 문맥 길이는 몇인가?
2. 코드: 카운트 테이블의 행/열이 각각 의미하는 것은?
3. 실험: 데이터셋을 더 작게 줄이면 생성 품질은 어떻게 변하나?

## 자주 막히는 지점
- 확률 정규화 누락: 카운트 그대로 샘플링하면 왜곡된다.
- BOS 토큰 역할 혼동: 시작/종료 경계 표시를 담당한다.

## 검색 키워드
- `bigram model character level`
- `maximum likelihood estimate language model`
- `categorical sampling from counts`
