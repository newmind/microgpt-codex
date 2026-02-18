---
name: microgpt-ex 학습가이드 작성
overview: microgpt-codex(코드 진화 중심)와 jmicrogpt(개념 중심)를 병행 활용하는 통합 학습 가이드를 microgpt-ex/ 폴더에 작성한다.
todos:
  - id: create-readme
    content: microgpt-ex/README.md 작성 - 메인 통합 학습 가이드
    status: completed
  - id: create-week1
    content: microgpt-ex/week1-foundations.md 작성 - 1주차 상세 가이드
    status: completed
  - id: create-week2
    content: microgpt-ex/week2-transformer.md 작성 - 2주차 상세 가이드
    status: completed
  - id: create-crossref
    content: microgpt-ex/cross-reference.md 작성 - 교차 참조표
    status: completed
isProject: false
---

# microgpt-ex 통합 학습 가이드 작성 계획

## 배경: 두 프로젝트의 특성

### microgpt-codex (`/Users/jgkim/src/tests/gpt/microgpt-codex/`)

- **접근법**: 코드 진화 (train0 → train1 → ... → train5 = microgpt.py)
- **강점**: 각 단계에서 정확히 무엇이 추가되었는지 diff로 확인 가능
- **문서**: step-00 ~ step-07 (원저자 번역 + 비유 + 실습 + 체크포인트)
- **소스**: originals/ 폴더에 train0~train5 + microgpt.py 7개 파일

### jmicrogpt (`/Users/jgkim/src/tests/nanogpt/jmicrogpt/`)

- **접근법**: 개념별 분해 (LLM이란? → 토큰 → 임베딩 → 오토그라드 → 어텐션 → 트랜스포머 → 학습 → 추론)
- **강점**: exercises/ 폴더에 직접 구현할 실습 과제 + 풀이 제공
- **문서**: 01~08 개념 문서 8개
- **소스**: microgpt.py 단일 파일 (한국어 주석 포함)

## 생성할 파일 구조

```
microgpt-ex/
├── README.md              -- 통합 학습 가이드 (메인)
├── week1-foundations.md   -- 1주차: 기초 (bigram ~ autograd)
├── week2-transformer.md   -- 2주차: 트랜스포머 (attention ~ inference)
└── cross-reference.md     -- 두 프로젝트 교차 참조표
```

## 각 파일의 내용

### 1. `README.md` (메인 가이드)

- 학습 목표
- 두 프로젝트의 역할 정의
  - microgpt-codex = "코드가 어떻게 자라는지 보는" 프로젝트
  - jmicrogpt = "개념을 깊이 이해하고 직접 구현하는" 프로젝트
- 추천 학습 흐름: 읽기(codex 문서) → 코드 실행(codex) → 개념 복습(jmicrogpt 문서) → 실습(jmicrogpt exercises)
- 2주 학습 일정표
- 환경 설정 (Python 3.10+, 의존성 없음)
- 두 프로젝트 경로 안내

### 2. `week1-foundations.md`

- Day 1: 전체 조감도 (codex step-00 + jmicrogpt 01)
- Day 2: 데이터 & 토크나이저 (jmicrogpt 02)
- Day 3: Bigram 모델 (codex step-01 train0)
- Day 4: MLP + SGD (codex step-02 train1 + jmicrogpt 03 임베딩)
- Day 5: Autograd (codex step-03 train2 + jmicrogpt 04 + exercise 01)

### 3. `week2-transformer.md`

- Day 6: Attention (codex step-04 train3 + jmicrogpt 05 + exercise 02)
- Day 7: Full GPT (codex step-05 train4 + jmicrogpt 06)
- Day 8: Adam optimizer (codex step-06 train5 + jmicrogpt 07)
- Day 9: 추론 & 실험 (codex step-07 + jmicrogpt 08 + exercise 03)
- Day 10: 종합 복습 & 확장 실험

### 4. `cross-reference.md`

- 두 프로젝트의 단계별 매핑 테이블
- 개념 → 코드 파일 → 문서 → 실습 매핑
- 어디서 막히면 어느 자료를 참조할지 안내

