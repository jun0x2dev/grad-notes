# grad-notes

대학원 수업을 들으며 정리한 내용을 기록합니다.

수업 내용을 정리하고, 주차마다 짧은 회고를 남깁니다.

## 목차

### 2026년 2학기

#### [금융보안 법규 및 정책](./2026-2/financial-security-law)

- [2주차: 금융회사는 어떻게 돈을 벌고, 돈은 어떻게 오가는가](./2026-2/financial-security-law/02-financial-system-and-payment-settlement.md)
- [3주차: 무엇이 전자금융거래인가](./2026-2/financial-security-law/03-what-is-electronic-financial-transaction.md)
- [5주차: 사고가 나면 누가 물어주는가](./2026-2/financial-security-law/05-parties-rights-and-liability.md)
- [6주차: 쪽문이 뚫렸다, AI 해킹과 금융회사의 안전성 의무](./2026-2/financial-security-law/06-safety-obligations-ciso-and-hacking-response.md)
- [7주차: 라이선스 이후, 감독과 외주 위탁과 IT 경영실태평가](./2026-2/financial-security-law/07-supervision-outsourcing-and-it-evaluation.md)
- [10주차: 전자금융거래법의 안전성 확보 의무와 망분리](./2026-2/financial-security-law/10-electronic-finance-act-and-network-separation.md)
- [11주차: 망분리는 예외 절차를 거쳐 풀리다가, AI 때문에 전면 해제로 가고 있다](./2026-2/financial-security-law/11-network-separation-exceptions-deregulation-and-cloud.md)
- [12주차: 클라우드에 업무를 맡겨도 책임은 금융회사에 남는다](./2026-2/financial-security-law/12-network-separation-recap-and-cloud-regulation.md)
- [13주차: 클라우드는 이용 형태에 따라 보고가 갈리고, 개인정보는 동의와 수집 목적이 기준이 된다](./2026-2/financial-security-law/13-cloud-usage-reporting-and-personal-information-protection-act.md)
- [14주차: 개인정보는 누구의 이익으로 넘어가느냐에 따라 제공과 위탁이 갈리고, 유출되면 신고와 책임이 한꺼번에 따라온다](./2026-2/financial-security-law/14-personal-information-consignment-breach-and-liability.md)

#### [머신러닝1](./2026-2/machine-learning-1)

- [1주차: 데이터는 어떤 모양이고, 학습과 예측은 무엇인가](./2026-2/machine-learning-1/01-data-types-and-learning.md)
- [2주차: x와 y의 모양에 따라 모형이 달라지고, 목적 함수를 최소화한다](./2026-2/machine-learning-1/02-models-datasets-and-objective-function.md)
- [3주차: 너무 잘 맞추면 안 된다, 과적합과 편향-분산 그리고 규제](./2026-2/machine-learning-1/03-overfitting-bias-variance-and-regularization.md)
- [5주차: 미분해서 0이 안 되면 조금씩 내려간다, 최적화와 경사 하강법](./2026-2/machine-learning-1/05-optimization-gradient-descent-and-statistics.md)
- [6주차: 회귀 분석은 조건부 평균을 추정하는 것이다](./2026-2/machine-learning-1/06-regression-least-squares-and-gradient-descent.md)
- [7주차: 신경망은 회귀식을 여러 번 꼬아 놓은 것이다](./2026-2/machine-learning-1/07-neural-network-terms-and-activation-functions.md)
- [11주차: CNN은 모든 노드를 잇는 대신 작은 커널 하나를 옮겨 가며 재사용한다](./2026-2/machine-learning-1/11-deep-learning-background-and-convolution.md)
- [12주차: 채널마다 커널을 곱해 더하고, 풀링으로 줄이고, 마지막에 완전 연결로 분류한다](./2026-2/machine-learning-1/12-multichannel-convolution-pooling-and-cnn-architectures.md)
- [13주차: 진짜와 가짜를 가리는 분별기와 분별기를 속이는 생성기가 번갈아 학습하며 데이터의 분포를 닮아 간다](./2026-2/machine-learning-1/13-gan-adversarial-training-and-minimax-objective.md)
- [14주차: 분별기를 몇 번 올리고 생성기를 한 번 내리는 과정을 되풀이하며, 생성기의 손실은 학습이 잘 되도록 식을 바꾼다](./2026-2/machine-learning-1/14-gan-training-algorithm-and-pytorch-example.md)

#### [자연언어처리](./2026-2/nlp)

- [2주차: 단어의 의미는 주변 단어가 정한다, 원 핫에서 Word2Vec까지](./2026-2/nlp/02-word-vectors-and-word2vec.md)
- [3주차: 역전파는 연쇄 법칙을 재사용하는 계산 순서다](./2026-2/nlp/03-backpropagation-and-computation-graph.md)
- [5주차: RNN이 먼 단어를 잊는 이유와, 게이트와 지름길로 해결한 방법들](./2026-2/nlp/05-vanishing-gradient-lstm-and-residual-connection.md)
- [6주차: 인코더의 마지막 벡터 하나에 다 담지 말고, 필요할 때 직접 보러 간다](./2026-2/nlp/06-seq2seq-machine-translation-and-attention.md)
- [10주차: 순환을 걷어내고 셀프 어텐션만 남기면 세 가지 구멍이 생긴다](./2026-2/nlp/10-self-attention-and-transformer-decoder.md)
- [13주차: 다음 단어를 맞히던 언어 모델이 지시를 따르고 사람이 선호하는 답을 내도록 추가 학습한다](./2026-2/nlp/13-post-training-instruction-tuning-and-rlhf.md)
- [14주차: 보상 모델의 점수만 쫓으면 모델이 망가져서, 보상 모델 없이 선호 쌍으로 직접 학습하는 DPO가 나왔다](./2026-2/nlp/14-reward-hacking-dpo-and-preference-data.md)

### 2026년 1학기

#### [소셜미디어데이터분석](./2026-1/social-media-analytics)

- [3주차: 그래프를 어떻게 돌아다니고, 가장 짧은 길은 어떻게 찾는가](./2026-1/social-media-analytics/03-graph-types-and-graph-algorithms.md)
- [4주차: 최대 플로우를 구하고, 누가 중요한 노드인지 재기 시작하다](./2026-1/social-media-analytics/04-max-flow-matching-and-centrality.md)
- [6주차: 연결해 주는 노드와 빨리 닿는 노드, 그리고 친구 관계의 패턴](./2026-1/social-media-analytics/06-betweenness-closeness-and-linking-patterns.md)
- [7주차: 두 노드가 얼마나 닮았는가, 그리고 소셜 네트워크를 가짜로 만들어 보기](./2026-1/social-media-analytics/07-node-similarity-and-random-graphs.md)
- [9주차: 랜덤 그래프로는 부족해서 스몰 월드와 선호적 연결이 나왔다](./2026-1/social-media-analytics/09-network-models-and-data-mining-intro.md)
- [11주차: 분류 기법 세 가지와, 친구가 샀으면 나도 살 확률이 높다](./2026-1/social-media-analytics/11-classification-and-relational-neighbor.md)
- [12주차: 정답이 없는 학습은 어떻게 묶고, 어떻게 평가하는가](./2026-1/social-media-analytics/12-evaluation-and-clustering.md)
- [13주차: 커뮤니티란 무엇이고, 클릭에서 출발해 어디까지 느슨하게 볼 것인가](./2026-1/social-media-analytics/13-community-analysis-and-member-based-detection.md)
- [14주차: 그래프를 어디서 자르면 커뮤니티가 되는가, 컷과 스펙트럴 클러스터링](./2026-1/social-media-analytics/14-group-based-detection-and-spectral-clustering.md)
- [15주차: 모듈성, 계층적 분할, 그리고 커뮤니티를 어떻게 평가하는가](./2026-1/social-media-analytics/15-modularity-hierarchical-and-community-evaluation.md)

#### [소프트웨어공학](./2026-1/software-engineering)

- [1주차: AI가 코드를 써 주는 시대에 소프트웨어 공학은 무엇이 남는가](./2026-1/software-engineering/01-why-software-engineering-in-the-ai-era.md)
- [3주차: 계획하고, 통제하고, 요구사항을 다루고, 품질과 형상을 관리하는 프로세스](./2026-1/software-engineering/03-project-management-requirements-and-quality-processes.md)
- [4주차: 바이브 코딩에서 스펙 주도 개발로, 컨텍스트를 어떻게 관리할 것인가](./2026-1/software-engineering/04-vibe-coding-spec-driven-and-context-engineering.md)
- [6주차: 요구사항은 수집이 아니라 도출이고, 분석은 모델로 한다](./2026-1/software-engineering/06-requirements-quality-model-and-analysis-modeling.md)
- [7주차: 요구사항을 마무리하고, WBS로 쪼개서 일정과 진척을 관리한다](./2026-1/software-engineering/07-requirements-quality-wbs-estimation-and-schedule.md)
- [9주차: 계획대로 하는 개발에서 변화를 맞이하는 개발로, 애자일의 갈래](./2026-1/software-engineering/09-agile-xp-scrum-lean-and-kanban.md)
- [11주차: 개발과 운영 사이의 벽을 없애고, 배포를 별일 아니게 만드는 것](./2026-1/software-engineering/11-devops-continuous-delivery-and-observability.md)
- [12주차: 플랫폼 엔지니어링과 SRE, 그리고 테스트를 어떻게 정의하고 설계하는가](./2026-1/software-engineering/12-platform-engineering-sre-and-software-testing.md)
- [13주차: 테스트 케이스를 줄이면서 결함은 더 찾는 설계 기법, 커버리지, 위험 기반 전략](./2026-1/software-engineering/13-test-design-techniques-coverage-and-test-strategy.md)
- [14주차: 각자의 프로젝트를 심사해 보니 약한 곳은 비슷했다](./2026-1/software-engineering/14-process-assessment-presentations.md)

#### [추천시스템](./2026-1/recommender-systems)

- [1주차: 추천 시스템은 왜 필요하고, 무엇으로 만드는가](./2026-1/recommender-systems/01-intro-and-feedback.md)
- [2주차: 추천이 잘됐는지는 어떻게 아는가](./2026-1/recommender-systems/02-evaluation.md)
- [3주차: 순위까지 평가하고, 비슷한 사용자를 찾기 시작하다](./2026-1/recommender-systems/03-ranking-metrics-and-user-based-cf.md)
- [4주차: 이웃 기반 추천을 손으로 계산해 보고, 왜 느린지 알게 되다](./2026-1/recommender-systems/04-neighborhood-methods-and-clustering.md)
- [6주차: 유사도를 학습하고, 차원을 줄이고, 그래프로 보다](./2026-1/recommender-systems/06-regression-svd-and-pagerank.md)
- [7주차: 페이지 랭크의 함정을 피하고, 신경망의 기본을 다지다](./2026-1/recommender-systems/07-pagerank-issues-and-neural-networks.md)
- [9주차: 데이터를 모델에 넣는 법과 임베딩, 그리고 Word2Vec](./2026-1/recommender-systems/09-feature-encoding-and-word2vec.md)
- [10주차: 임베딩을 어디에 쓰는가, 그리고 행렬 분해로 평점을 예측하다](./2026-1/recommender-systems/10-autoencoder-and-matrix-factorization.md)

