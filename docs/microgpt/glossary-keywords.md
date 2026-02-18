# microGPT 용어집 + 검색 키워드

아래 용어는 본 문서 전반에서 반복 등장하는 핵심 개념입니다.

## 1) Next Token Prediction
- 뜻: 현재까지의 토큰을 보고 다음 토큰 확률분포를 예측하는 문제.
- 검색 키워드: `next token prediction intuition`, `autoregressive language model`

## 2) Document Completion
- 뜻: 프롬프트를 시작으로 문서를 이어 쓰는 방식으로 모델을 이해하는 관점.
- 검색 키워드: `language model document completion`

## 3) Bigram
- 뜻: 바로 이전 토큰 하나만 보고 다음 토큰을 예측하는 가장 단순한 모델.
- 검색 키워드: `bigram language model character`

## 4) Cross Entropy Loss
- 뜻: 정답 토큰 확률을 높이도록 학습시키는 대표 손실함수.
- 검색 키워드: `cross entropy logits softmax`

## 5) SGD
- 뜻: gradient 방향으로 파라미터를 조금씩 이동시키는 기본 최적화.
- 검색 키워드: `stochastic gradient descent intuition`

## 6) Autograd
- 뜻: 연산 그래프를 따라 미분을 자동 계산하는 메커니즘.
- 검색 키워드: `autograd from scratch`, `backprop computation graph`

## 7) Attention (Q/K/V)
- 뜻: 현재 토큰이 과거 토큰 정보를 가중합해 가져오는 메커니즘.
- 검색 키워드: `qkv attention explained`

## 8) RMSNorm
- 뜻: 입력 스케일을 안정화해 학습을 돕는 정규화 기법.
- 검색 키워드: `rmsnorm vs layernorm`

## 9) Residual Connection
- 뜻: 블록 입력을 출력에 더해 정보 보존/학습 안정성을 높이는 연결.
- 검색 키워드: `residual connection transformer`

## 10) Multi-Head Attention
- 뜻: 여러 attention head가 서로 다른 패턴을 병렬로 본다.
- 검색 키워드: `multi head attention intuition`

## 11) Adam
- 뜻: 모멘텀 + 적응 학습률을 결합한 실전형 optimizer.
- 검색 키워드: `adam optimizer bias correction`

## 12) Temperature
- 뜻: 샘플링 시 분포의 뾰족함을 조절하는 파라미터.
- 검색 키워드: `temperature sampling language model`

## 13) BPE Tokenizer
- 뜻: 자주 같이 나오는 문자열 조각을 토큰으로 묶는 서브워드 토크나이저.
- 검색 키워드: `byte pair encoding tutorial`

## 14) KV Cache
- 뜻: 추론 시 과거 K/V를 재사용해 속도를 높이는 캐시.
- 검색 키워드: `kv cache transformer inference`

## 15) SFT / RLHF
- 뜻: 사전학습 모델을 대화형 모델로 맞추는 후속 학습 단계.
- 검색 키워드: `supervised fine tuning llm`, `rlhf pipeline`
