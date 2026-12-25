# 토리우미 연구실 (도쿄대, 鳥海不二夫 / Fujio Toriumi) — 대표 논문 후보

- 조사일: 2026-12-19 (1차), 2026-12-25 (재검색·재선정)
- **2026-12-25 재선정**: 1차 선정은 arXiv에 올라온 논문만 대상으로 해서 3편이 모두 2026년 프리프린트 또는 채택 표시 단계였다. 연구실 업적 목록을 찾아 심사를 거쳐 출판된 논문을 확인한 뒤(이 문서 끝의 "2026-12-25 재검색" 절), 읽을 2편과 대안 1편을 심사 출판 논문으로 다시 골랐다. 재현 대상도 바뀌었다(`repro/PLAN.md`).
- 확인 방법(1차): arXiv API에서 저자명 "Fujio Toriumi"로 검색해 2021–2026년 등록분 목록을 받고, 각 논문의 저자·소속·코멘트(채택 학회)를 arXiv 메타데이터와 PDF 첫 쪽에서 확인했다.
- 확인 방법(재선정): 연구실 사이트 業績一覧·researchmap·OpenAlex·Semantic Scholar의 목록에서 고르고, 읽을 2편은 Europe PMC의 전문 XML과 PMC의 그림 파일로 읽었다. 대안 1편은 Europe PMC에서 초록과 Data Availability만 확인했다.
- 1차 조사에서 확인하지 못한 것: 연구실 공식 업적 페이지(1차에는 찾지 못함, 재검색에서 찾음), DBLP(봇 차단으로 접근 실패), Google Scholar(시도하지 않음).

## 후보 1 — [읽음] 우크라이나 침공기의 다언어 친러시아 오정보 분석

- 제목: A multilingual analysis of pro Russian misinformation on Twitter during the Russian invasion of Ukraine
- 저자: Cameron Lai, Fujio Toriumi, Mitsuo Yoshida
- 연도 / 게재지: 2024 / Scientific Reports 14, 10155
- 링크: https://doi.org/10.1038/s41598-024-60653-y (전문: https://pmc.ncbi.nlm.nih.gov/articles/PMC11065866/)
- 왜 대표적인가: 업적 목록에서 건수가 가장 많은 축(허위정보 SNS 실증 분석)에 속하고, 리트윗 네트워크로 사용자 입장을 추정한 뒤 텍스트를 분석하는 이 연구실의 파이프라인이 한 편에 들어 있다. 2023년 이후 논문 중 피인용이 가장 많다(OpenAlex 기준 29, 2026-12-25).
- 고른 이유: 실증 SNS 분석 축에서 심사를 거쳐 출판됐고 전문이 공개돼 있다.
- 노트: `notes/pro-russian-misinformation-multilingual.md`

## 후보 2 — [읽음, 재현 대상] 부호 있는 다수결 의견 모델에서 분극을 합의로 유도

- 제목: Steering polarization toward consensus in signed majority-vote opinion models
- 저자: Masaki Chujyo, Shu Liu, Fujio Toriumi
- 연도 / 게재지: 2025 / Scientific Reports 15, 39882
- 링크: https://doi.org/10.1038/s41598-025-23601-y (전문: https://pmc.ncbi.nlm.nih.gov/articles/PMC12615829/)
- 왜 대표적인가: 업적 목록의 두 번째 축(에이전트 기반·의견 동역학 시뮬레이션)과 세 번째 축(네트워크 과학)에 걸쳐 있고, 저자 세 명이 모두 이 연구실 소속이다.
- 고른 이유: 수리·시뮬레이션 모델 축에서 심사를 거쳐 출판됐고, 실제 네트워크 데이터가 모두 공개 SNAP 저장소라 공개 자료만으로 수치를 다시 얻어 볼 수 있다. 코드는 공개돼 있지 않다.
- 노트: `notes/signed-majority-vote-steering.md` / 재현 계획: `repro/PLAN.md`

## 후보 3 — [대안] 오정보 정정이 사회적 혼란에 미치는 영향

- 제목: Impact of correcting misinformation on social disruption
- 저자: Ryusuke Iizuka, Fujio Toriumi, Mao Nishiguchi, Masanori Takano, Mitsuo Yoshida
- 연도 / 게재지: 2022 / PLoS ONE 17(4): e0265734
- 링크: https://doi.org/10.1371/journal.pone.0265734 (PMC8979435)
- 왜 대표적인가: 2020년 화장지 품절 오정보와 그 정정 정보의 확산을 분석하고 구매 행동에 미친 영향을 모델로 추정한 논문으로, 정정 정보의 효과라는 이 연구실의 반복 주제를 다룬다. 2021년 이후 논문 중 피인용이 가장 많다(OpenAlex 기준 30).
- 대안으로 둔 이유: 트윗 ID는 첨부돼 있지만 판매 지수 데이터는 NOWCAST사에서 구매한 것이라 공개할 수 없다고 Data Availability에 적혀 있어, 모델 부분의 수치를 공개 자료로 다시 얻을 수 없다. 이 논문은 초록과 Data Availability만 확인했고 본문은 읽지 않았다(Europe PMC의 PMC8979435 레코드와 전문 XML의 서지·Data Availability 항목으로 확인).

## 1차 선정 (2026-12-19, arXiv 한정)

아래 3편은 arXiv에 올라온 것 중에서 고른 1차 선정이다. 세 편 모두 토리우미 교수가 마지막 저자이며, 1저자 또는 공저자의 소속·메일(torilab.net, 도쿄대 システム創成)이 PDF 첫 쪽에 적혀 있다. 재선정으로 "읽을 2편"에서는 빠졌고, 이미 쓴 노트는 아래 "읽을 2편 밖의 추가 노트"에 정리했다.

### 1차 후보 1 — 백신 "셰딩" 오정보의 리포스트 네트워크 분석 (1차에서 읽음)

- 제목: Asymmetric Decline Rather Than Backfire: A Repost-Network Analysis of Japanese Vaccine-Shedding Misinformation on X
- 저자: Akinobu Seki, Erina Murata, Masaki Chujyo, Fujio Toriumi
- 연도 / 발표처: 2026 / WI-IAT 2026 채택 (arXiv 코멘트 기준. 학회 프로시딩 DOI는 확인하지 못함)
- 링크: https://arxiv.org/abs/2610.40677 (HTML 전문: https://arxiv.org/html/2610.40677v1)
- 왜 대표적인가: X 데이터 → 리포스트 네트워크 → 클러스터링 → 정정 정보 전후 비교라는, 이 연구실의 "SNS 데이터 + 정보 건전성" 실증 분석의 전형적인 파이프라인이 한 편에 다 들어 있다.
- 고른 이유: 연구실이 2019년(Uchida et al.)부터 써 온 리포스트 클러스터링 방법을 그대로 따른다고 본문에 적혀 있어(III-C), 연구실 표준 방법을 읽는 데 가장 직접적이다.

### 1차 후보 2 — 어텐션 이코노미의 진화 게임 모델 (1차에서 읽음, 1차 재현 대상)

- 제목: An attention economy model of co-evolution between content quality and audience selectivity
- 저자: Masaki Chujyo, Isamu Okada, Hitoshi Yamamoto, Dongwoo Lim, Fujio Toriumi
- 연도 / 발표처: 2026 / arXiv 프리프린트 (physics.soc-ph). 심사를 거친 게재처는 확인하지 못함
- 링크: https://arxiv.org/abs/2602.06437 (HTML 전문: https://arxiv.org/html/2602.06437v1)
- 왜 대표적인가: 연구실이 내세우는 "정보적 건강(Informational Health)" 주제를 데이터 분석이 아니라 수리 모델(2집단 레플리케이터 동역학)로 다루는 축을 보여 준다. 본문이 토리우미·야마모토의 Informational Health 논문(arXiv:2407.14634)을 인용하며 그 연장선임을 밝힌다.
- 고른 이유: 수식·파라미터가 본문과 부록에 전부 공개돼 있어 데이터 없이도 수치 결과를 다시 만들어 볼 수 있는 유일한 후보였다(1차 기준).

### 1차 후보 3 — 뉴스 열람 로그의 다양성 분석 (1차 대안)

- 제목: Repeated Contact with Peripheral News Domains: Semantic Diversity and Persistent Interest Formation
- 저자: Shun Hamaguchi, Masaki Chujyo, Tetsuya Nozawa, Ryoma Komiyama, Shintaro Kimura, Fujio Toriumi
- 연도 / 발표처: 2026 / ABCSS2026 @ IEEE BigData 2026 채택 (arXiv 코멘트 기준)
- 링크: https://arxiv.org/abs/2612.16038
- 왜 대표적인가: 아사히신문 디지털의 열람 로그(23,674명, 2024-04~2025-03)를 써서 뉴스 소비의 의미적 다양성을 매칭 비교로 분석한, 연구실의 "추천·뉴스 다양성" 축과 기업 공동연구 형태를 보여 준다.
- 대안으로 둔 이유: 데이터가 신문사 내부 로그라 재현 가능성이 가장 낮다. 이 논문은 초록과 첫 쪽(저자·소속)만 확인했고 본문은 읽지 않았다.

### 1차에서 후보에 넣지 않은 것 (참고)

같은 검색에서 확인됐지만 3편에 넣지 않은 최근 논문. 모두 토리우미 교수가 마지막 저자다.

- Impact of seed node position on network robustness under localized attacks (Chujyo, Liu, Toriumi; PLoS One 21(9): e0358769, 2026; arXiv:2602.06436) — 순수 네트워크 과학(국소 공격 강건성 지표 LAVI). 합성·실제 네트워크 실험이라 재현 여지는 커 보이나(초록만 확인), 연구실 소개의 중심 주제(SNS 데이터·정보 건전성·추천)에서 벗어나 있어 제외했다.
- Temporal Shifts and Causal Interactions of Emotions in Social and Mass Media: A Case Study of the "Reiwa Rice Riot" in Japan (Murata, Chujyo, Toriumi; Scientific Reports, DOI 10.1038/s41598-026-60953-5; arXiv:2602.14091) — 게재판 제목은 "Temporal shifts and relationships of emotions…"로 arXiv판과 다르다(2026-12-25 확인) — 초록만 확인.
- From Detection to Characterization: A Large-Scale Study of Ragebait on Japanese X (Qi 외; WI-IAT 2026 채택; arXiv:2609.02262) — 초록만 확인.
- Informational Health — Toward the Reduction of Risks in the Information Space (Toriumi, Yamamoto; arXiv:2407.14634, 2024) — 8쪽짜리 개념 제안 논문(arXiv 코멘트 기준). 실험 절이 없을 것으로 보여 읽기 노트의 다섯 기준에 맞지 않아 제외. 본문은 읽지 않았다.

## 읽을 2편 밖의 추가 노트

재선정한 "읽을 2편"에 속하지 않는 노트 4개다. 파일은 지우지 않고 그대로 두었다.

1차 선정에서 읽은 2편(이 세션이 작성):

- `notes/vaccine-shedding-repost-network.md` — 1차 후보 1 (Seki 외, WI-IAT 2026 채택, arXiv:2610.40677).
- `notes/attention-economy-coevolution.md` — 1차 후보 2 (Chujyo 외, arXiv:2602.06437). 이 논문에 대한 이전 재현 계획은 `repro/PLAN.md`의 git 이력에 있다.

같은 과제를 받은 다른 세션이 이 연구실에서 다른 2편을 골라 전문을 읽고 남긴 노트. 2026-12-25에 두 노트를 arXiv PDF 본문과 대조했다(LAVI 고친 곳 0건, ragebait 2건. 각 노트 머리에 적음):

- `notes/lavi-localized-attack.md` — Impact of seed node position on network robustness under localized attacks (PLoS One 2026, arXiv:2602.06436). 노트 기준으로 코드가 공개돼 있다(Zenodo doi:10.5281/zenodo.21884803).
- `notes/ragebait-japanese-x.md` — From Detection to Characterization: A Large-Scale Study of Ragebait on Japanese X (WI-IAT 2026 채택, arXiv:2609.02262).

위 "1차에서 후보에 넣지 않은 것"에서 두 논문을 "초록만 확인"이라고 적은 것은 이 세션의 1차 조사 기준이다.

## 2026-12-25 재검색 — 공식 업적 목록 기준

1차 조사에서 못 찾은 업적 목록을 다시 찾았다. 이 절의 목록은 제목·게재지·서지 정보만 확인한 것이다. 이 재검색 결과를 바탕으로 같은 날 읽을 2편과 재현 대상을 다시 골랐고(맨 위 "후보 1/2/3"), 그중 Lai 외 2024와 Chujyo 외 2025는 전문을 읽었으며 Iizuka 외 2022는 초록과 Data Availability만 확인했다. 그 밖의 논문은 본문을 읽지 않았다.

- 접근한 출처: 연구실 사이트 業績一覧 https://www.torilab.net/publications (`www` 없는 주소는 열리지 않는다. 국제학회·국내학회 목록은 2024-01 / 2023-06 이후 갱신이 없다), researchmap https://researchmap.jp/tori/published_papers (2021년 이후 논문 76건), OpenAlex API(2021년 이후 90건, 데이터셋·정정·해설 포함), Semantic Scholar API(86건).
- 접근하지 못한 출처: DBLP·ICWSM 사이트(봇 확인 페이지), Google Scholar(CAPTCHA), nature.com·link.springer.com(503), 도쿄대 연구자 DB(주소를 찾지 못함).
- 게재지 분포(OpenAlex 90건을 제목·게재지만 보고 손으로 나눈 대략치): 심사 저널 약 37건(Scientific Reports 6, Journal of Computational Social Science 6, PLoS ONE 5, Applied Network Science 5, 人工知能学会論文誌 4 등), 국제학회·워크숍 약 28건(Complex Networks 6, WWW Companion 4, WI-IAT 4, IEEE BigData 3, ICWSM 본회의 1 등), 프리프린트 전용 12건(그중 6건이 2026년).
- 주제 분포(같은 기준): 허위정보·음모론·분극 등 SNS 실증 분석 약 30건, 에이전트 기반·게임이론·의견 동역학 시뮬레이션 약 14건(그중 약 8건은 와세다 스가와라 연구실과의 공저), 네트워크 과학(구조적 임베딩·역할 발견·강건성) 약 13건, 人狼知能·LLM 약 8건, 모빌리티·기업 데이터 약 6건, 뉴스 추천·열람 다양성 약 4건.

### 1차 선정과 비교해 보이는 것

아래에서 "1차 후보 1·2·3"은 "1차 선정" 절의 3편을 가리킨다.

- 주제는 목록의 주류와 맞는다: 1차 후보 1은 건수가 가장 많은 허위정보 실증 분석, 1차 후보 2는 모델 축, 1차 후보 3은 뉴스 다양성 축이다.
- 시기와 출판 단계는 치우쳐 있다: 1차 후보 3편이 모두 2026년, 모두 Chujyo 공저이고, 심사를 거쳐 출판된 논문이 없다(1차 후보 1·3은 arXiv 코멘트의 "채택"이 유일한 근거, 1차 후보 2는 프리프린트). 재선정은 이 점을 고치기 위한 것이다.
- 네트워크 임베딩 방법 계열(Liu 외, Applied Network Science 연속 게재)은 1차 후보에도, 재선정한 3편에도 없다.
- 1차 후보 2는 Research Square에도 프리프린트가 있다(doi:10.21203/rs.3.rs-10434749/v1, 2026-07-28, 심사 전 표시). 투고 저널은 확인하지 못했다.
- 추가 노트의 LAVI 논문은 PLoS ONE 게재가 arXiv journal_ref·OpenAlex·PLOS 페이지·researchmap에서 일치하고, PLOS 페이지에서 Zenodo(doi:10.5281/zenodo.21884803)의 데이터·코드 공개를 확인했다.

### arXiv 한정 때문에 1차 검토에서 빠진 논문 (심사를 거쳐 출판됨)

피인용 수는 OpenAlex 기준(2026-12-25)이다. 재선정에서 고른 것은 줄 끝에 표시했다.

- A multilingual analysis of pro Russian misinformation on Twitter during the Russian invasion of Ukraine — Lai, Toriumi, Yoshida; Scientific Reports 14, 10155 (2024); https://doi.org/10.1038/s41598-024-60653-y — 2023년 이후 논문 중 피인용 최다(29). 전문 공개(PMC). Data availability는 데이터를 요청 시 제공하고 트윗 ID 목록을 보충자료로 첨부한다고 적는다(보충자료 파일 자체는 확인하지 못함). 코드 공개 문구는 없다. → **재선정 후보 1 [읽음]**
- Impact of correcting misinformation on social disruption — Iizuka, Toriumi, Nishiguchi, Takano, Yoshida; PLoS ONE 17(4) e0265734 (2022); https://doi.org/10.1371/journal.pone.0265734 — 기간 내 피인용 최다(30). 1차 후보 1과 같은 정정 정보 효과 주제의 앞선 논문. 전문 공개. 트윗 ID 첨부, 판매 지수 데이터는 비공개. → **재선정 후보 3 [대안]**
- Anti-vaccine rabbit hole leads to political representation: the case of Twitter in Japan — Toriumi, Sakaki, Kobayashi, Yoshida; Journal of Computational Social Science (2024); https://doi.org/10.1007/s42001-023-00241-8 — 기간 내 토리우미 교수가 1저자인 실증 논문(피인용 16). 데이터 공개 문구는 확인하지 못했다(Springer 503).
- Pathways to Conspiracy Theorizing on YouTube in Japan — Ota, Chujyo, Toriumi; ICWSM 2025 (Proc. AAAI ICWSM vol. 19); https://doi.org/10.1609/icwsm.v19i1.35965 — 계산사회과학 학회 본 프로시딩. 본문, 쪽수, 데이터·코드 공개 여부는 확인하지 못했다(사이트 차단).
- Steering polarization toward consensus in signed majority-vote opinion models — Chujyo, Liu, Toriumi; Scientific Reports 15, 39882 (2025); https://doi.org/10.1038/s41598-025-23601-y — 1차 후보 2와 같은 모델 축이면서 심사를 통과했고, 데이터가 공개 SNAP 저장소다. 전문 공개(PMC). 코드 공개 문구는 없다. → **재선정 후보 2 [읽음, 재현 대상]**
- 참고: Japanese conservative messages propagate to moderate users better than their liberal counterparts on Twitter — Yoshida, Sakaki, Kobayashi, Toriumi; Scientific Reports 11, 19224 (2021); https://doi.org/10.1038/s41598-021-98349-2 — Zenodo에 트윗 데이터셋(doi:10.5281/zenodo.5552534)이 공개돼 있다(OpenAlex 레코드로만 확인).

### 여전히 확인하지 못한 것

- WI-IAT 2026과 ABCSS/IEEE BigData 2026 프로시딩의 실제 수록 여부(DOI).
- DBLP와 Google Scholar의 목록.
- 2024년 이후 국제학회 발표와 2023-07 이후 국내 학회 발표 전체(연구실 사이트가 갱신되지 않아 researchmap에 있는 일부만 봤다).
- OpenAlex와 researchmap에 함께 올라 있는 의료영상 논문 2건(Sci Rep 2022, Ann. Transl. Med. 2021)이 본인 논문인지 동명이인의 것인지.
- (재선정 관련) Chujyo 외 2025의 Supplementary Information(그림 S1~S12)과 Lai 외 2024의 보충자료(트윗 ID 목록) 파일. nature.com이 503이고 PMC의 파일 주소는 봇 확인 페이지로 막혀 받지 못했다.
