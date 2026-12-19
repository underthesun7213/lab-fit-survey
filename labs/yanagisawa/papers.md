# 야나기사와 연구실 — 대표 논문 후보

- 연구실: 東京大学 大学院工学系研究科 機械工学専攻 設計工学研究室 (Design Engineering Laboratory), 柳澤 秀吉 (Hideyoshi Yanagisawa) 교수
- 연구실 공식 페이지: https://www.design.t.u-tokyo.ac.jp/
- 교수 소개 페이지: https://www.design.t.u-tokyo.ac.jp/?p=80
- 논문 목록 출처: 연구실 공개 문헌 리스트 https://www.design.t.u-tokyo.ac.jp/wp-content/uploads/2025/10/YanqagisawaLab_publist.html
  (분류: 감정 역학 기초·응용 / 인터랙션·운동주체감 / 베이즈 지각·기대 효과·크로스모달 / 지속가능성·웰빙 / 감성공학 일반 등)
- 확인일: 2026-12-19. 아래 3편은 모두 위 문헌 리스트에 실려 있고, 출판사 페이지를 직접 열어 서지를 확인했다.

## 후보 3편

### 1. [읽음] Free-Energy Model of Emotion Potential: Modeling Arousal Potential as Information Content Induced by Complexity and Novelty
- 저자: Hideyoshi Yanagisawa (단독)
- 연도·게재지: 2021, Frontiers in Computational Neuroscience, 15:698252 (Hypothesis and Theory)
- 링크: https://doi.org/10.3389/fncom.2021.698252 (오픈액세스, CC BY)
- 왜 대표적인가: 이 연구실 "감정 역학" 계열의 기초 모델. 각성 포텐셜을 최소화된 자유 에너지(surprisal)로 정식화하고 정보 이득(novelty)과 불확실성(complexity)의 합으로 분해하며, 이후 논문들이 이 틀을 인용해 확장한다.
- 노트: `notes/yanagisawa2021-free-energy-emotion-potential.md`

### 2. [읽음] How predictability affects habituation to novelty
- 저자: Kazutaka Ueda, Takahiro Sekoguchi, Hideyoshi Yanagisawa (교신저자: Yanagisawa)
- 연도·게재지: 2021, PLOS ONE, 16(6): e0237278
- 링크: https://doi.org/10.1371/journal.pone.0237278 (오픈액세스, CC BY)
- 왜 대표적인가: 같은 정보 이득 모델에서 수식으로 예측(초기 불확실성 × 초기 예측 오차의 상호작용)을 끌어낸 뒤, 피험자 실험(주관 보고 + 뇌파 P300)으로 그 예측을 검정하는 "모델 → 가설 → 실험" 구조가 한 편 안에 다 들어 있다.
- 노트: `notes/ueda2021-habituation-novelty.md`

### 3. [대안] Modeling the arousal potential of epistemic emotions using Bayesian information gain: a framework for inquiry cycles driven by free energy fluctuations
- 저자: Hideyoshi Yanagisawa, Shimon Honda
- 연도·게재지: 2025, Frontiers in Psychology, 16:1438080 (Hypothesis and Theory)
- 링크: https://doi.org/10.3389/fpsyg.2025.1438080 (오픈액세스) / arXiv 판: https://arxiv.org/abs/2401.00007
- 왜 대표적인가: 가장 최근의 모델 논문. 가우스 모델에 균일 노이즈를 넣어 정보 이득이 예측 오차에 대해 역U자가 되도록 고치고, 두 종류의 정보 이득(KL divergence, Bayesian surprise)을 호기심·흥미와 연결한다.
- 열람 상태: 읽을 2편에는 넣지 않았지만 전문(서론–결론, Data availability statement, 부록 수식)을 읽고 쓴 노트가 있다: `notes/yanagisawa2025-epistemic-information-gain.md`. 사람 대상 실험은 없다. Data availability 문구는 "Publicly available datasets were analyzed in this study. This data can be found at: https://osf.io/6xcaz/" 인데, OSF 페이지가 응답하는 것만 확인했고 내용물은 확인하지 못했다. arXiv 판(2401.00007)은 열어 보지 않았다.

## 선정 이유

- 1번을 읽는 이유: 연구실 모델 계열의 출발점이라 이것을 읽어야 나머지 논문의 용어(information gain, uncertainty, free energy, prediction error, prior/sensory variance)가 통한다. 본문 전체가 오픈액세스다.
- 2번을 읽는 이유: 1번과 3번은 둘 다 피험자 실험이 없는 이론(Hypothesis and Theory) 논문이다. "수리 모델과 그 실험 검증 설계가 드러나는 것"을 우선하라는 기준에 맞추려면 실험이 들어 있는 논문이 한 편 필요했고, 2번은 본문 전체와 실험 데이터(Supporting Information의 xlsx)가 공개돼 있다.
- 3번을 대안으로 둔 이유: 최신 방향을 보여 주지만 1번과 마찬가지로 실험이 없는 이론 논문이어서, 읽을 2편을 "이론 1 + 실험 검증 1"로 구성하기 위해 뒤로 뺐다.
- 본문 접근 가능성을 선정 사유로 썼다: 세 편 모두 오픈액세스 본문이 있는 것 중에서 골랐다.

## 후보에 넣지 않았지만 존재를 확인한 것

- Yanagisawa, Wu, Ueda, Kato (2023). Free energy model of emotional valence in dual-process perceptions. Neural Networks, 157, 422–436. https://doi.org/10.1016/j.neunet.2022.10.027 (arXiv: https://arxiv.org/abs/2210.10262). arXiv v2 전문을 읽어 확인한 바로는 사람 대상 실험이 없고 가우스 모델의 해석적 분석만 있으며, 4.5절에서 fMRI 등 실험을 향후 과제로 적는다. 노트는 쓰지 않았다. 출판사판과 arXiv판의 차이는 확인하지 못했다.
