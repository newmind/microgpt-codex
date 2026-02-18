# microGPT 원본 코드 스냅샷

이 디렉터리는 실습 안정성을 위해 원본 코드를 프로젝트 내부에 고정해 둔 스냅샷입니다.
학습자는 이 파일을 직접 수정하지 않고, `practice/microgpt/`로 복사해서 실습합니다.

## 포함 파일
- `microgpt.py` (최종 단일 파일)
- `train0.py` ~ `train5.py` (progression 단계별 파일)

## 출처
- 원문: https://karpathy.github.io/2026/02/12/microgpt/
- 최종 코드 gist: https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95
- 단계별 gist: https://gist.github.com/karpathy/561ac2de12a47cc06a23691e1be9543a

## 고정 리비전 매핑
- `train0.py`: `9ac26e42deebd3373e51a418c33a84dac23fba2f`
- `train1.py`: `ec80fc13fa1023c739ef60c9b145feb567771fc3`
- `train2.py`: `6fbff742bfd2d9bea38c07c668c1f706f1bfaa53`
- `train3.py`: `7532d658f53db95252ea3846d7c05c71768b15e9`
- `train4.py`: `677f60ea5b2b5026d8ecffa26ff16c0a239cf2b6`
- `train5.py`: `7d9f00faeaef1eebf8dfa8df162f86b9dafdff40`
- `microgpt.py`: raw hash `14fb038816c7aae0bb9342c2dbf1a51dd134a5ff`

## 사용 원칙
1. 원본은 읽기 전용으로 취급한다.
2. 실습은 `practice/microgpt/step-XX/`에 복사해서 진행한다.
3. 단계 간 비교는 `diff`로 확인한다.
