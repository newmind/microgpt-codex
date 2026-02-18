# microGPT 단계별 학습 가이드

이 문서는 Andrej Karpathy의 microGPT 글/소스를 기준으로, **수학 부담을 낮추고 코드 중심으로** LLM의 핵심을 익히기 위한 2주 학습 코스입니다.

## 학습 목표
- GPT 학습/추론의 핵심 루프를 코드로 설명할 수 있다.
- `train0 -> train5`의 증가분을 이해하고, 왜 마지막이 `microgpt.py`인지 연결할 수 있다.
- 하이퍼파라미터(`num_steps`, `n_embd`, `n_layer`, `n_head`, `temperature`)를 바꾸며 결과 차이를 해석할 수 있다.

## 기준 소스
- 원문: <https://karpathy.github.io/2026/02/12/microgpt/>
- 최종 코드: <https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95>
- 단계별 리비전: <https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a>
- 웹 버전 코드: <https://karpathy.ai/microgpt.html>

## 환경
- Python 3.10+ (CPU only)
- 표준 라이브러리만 사용
- 권장 시간: 하루 60~90분, 총 2주

## 실습 파일 운영 방식
- 원본 코드 보관: `../../sources/microgpt/originals/`
- 실습 작업 디렉터리: `../../practice/microgpt/step-XX/`
- 원칙: 원본 파일은 수정하지 않고, 단계별로 복사본을 만들어 실습한다.
- 원본 리비전 정보: `../../sources/microgpt/originals/README.md`

## 2주 로드맵
1. 1주차: `./step-00-map.md` ~ `./step-03-train2-autograd.md`
2. 2주차: `./step-04-train3-attention.md` ~ `./step-07-microgpt-to-chatgpt.md`

## 단계 문서 규격
모든 단계 문서는 아래 고정 섹션을 사용합니다.
- 이번 단계 목표
- 원저자 설명(번역)
- 쉽게 이해하기(비유)
- 코드 따라가기
- 실습
- Mermaid 그림
- 체크포인트
- 자주 막히는 지점

또한 각 단계는 `Expected Output` 블록을 포함합니다.

## Step Index
- Step 00: `./step-00-map.md`
- Step 01 (`train0`): `./step-01-train0-bigram.md`
- Step 02 (`train1`): `./step-02-train1-mlp-sgd.md`
- Step 03 (`train2`): `./step-03-train2-autograd.md`
- Step 04 (`train3`): `./step-04-train3-attention.md`
- Step 05 (`train4`): `./step-05-train4-full-gpt.md`
- Step 06 (`train5`): `./step-06-train5-adam.md`
- Step 07 (real stuff/FAQ): `./step-07-microgpt-to-chatgpt.md`
- 용어집/검색 키워드: `./glossary-keywords.md`

## 시작 전에 권장
1. 먼저 Step 00을 읽고 전체 그림을 잡는다.
2. 각 단계 실습은 코드 복붙보다 "직접 수정 후 재실행" 중심으로 한다.
3. 막히면 용어집의 "검색 키워드"로 공식 자료를 우선 탐색한다.
