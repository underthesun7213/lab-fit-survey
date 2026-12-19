# 슈도 연구실 (교토대, 首藤一幸 / Kazuyuki Shudo) — 대표 논문 후보

- 확인일: 2026-12-19
- 연구실 페이지: http://www.shudo-lab.org/ (교토대 학술정보미디어센터 社会情報解析基盤研究部門 大規模データ活用基盤研究分野로 표기됨)
- 논문 목록 출처: 교수 개인 페이지의 업적 목록 https://www.shudo.net/publications/
- DBLP는 접근 차단(봇 방지 페이지)으로 확인하지 못했다. 서지는 위 업적 목록, arXiv, 출판사 페이지, 저자 GitHub README로 교차 확인했다.
- 범위: 블록체인 쪽은 제외하고 네트워크 측정·추정 쪽만 봤다.

## 후보 3편

### 1. Social Graph Restoration via Random Walk Sampling  — **읽기로 고름**
- 저자: Kazuki Nakajima, Kazuyuki Shudo
- 연도/학회: 2022, Proc. 38th IEEE International Conference on Data Engineering (ICDE 2022), pp. 806–819
- 링크: arXiv https://arxiv.org/abs/2111.11966 (v2, 17쪽) / DOI https://doi.org/10.1109/ICDE53745.2022.00065 / 코드 https://github.com/kazuibasou/social-graph-restoration
- 왜 대표적인가: 랜덤워크 표본에서 지역 통계량만 추정하던 기존 흐름을 "원 그래프 자체를 복원"하는 문제로 넓힌 논문으로, 이 연구실의 랜덤워크 샘플링 계열 중 가장 상위 학회에 실렸다.
- 고른 이유: 전문(arXiv)과 저자 코드(Python/C++, MIT)가 모두 공개돼 있고, 연구실 키워드인 "랜덤워크 샘플링"과 "소셜 그래프 복원"을 한 편에서 다 볼 수 있다.

### 2. Measurement error of network clustering coefficients under randomly missing nodes  — **읽기로 고름**
- 저자: Kazuki Nakajima, Kazuyuki Shudo
- 연도/저널: 2021, Scientific Reports 11, 2815 (오픈 액세스, CC BY 4.0)
- 링크: https://doi.org/10.1038/s41598-021-82367-1 / PMC https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7876024/
- 왜 대표적인가: "데이터가 빠졌을 때 측정값이 얼마나 틀리는가"를 해석적으로 유도하고 시뮬레이션으로 검증하는, 측정 오차 계열의 대표 논문이다.
- 고른 이유: 오픈 액세스 전문이 있고, 합성 그래프와 공개 데이터셋만으로 실험이 구성돼 있어 재현 가능성이 높다. 1번(알고리즘 제안형)과 논문 유형이 달라 두 편으로 연구실의 폭을 볼 수 있다.

### 3. Estimation of Graph Features Based on Random Walks Using Neighbors' Properties  — **대안**
- 저자: Tsuyoshi Hasegawa, Shiori Hironaka, Kazuyuki Shudo (세 저자 모두 Kyoto University 소속으로 표기)
- 연도/학회: 2024, Proc. WISE 2024, LNCS 15437, pp. 456–466
- 링크: DOI https://doi.org/10.1007/978-981-96-0567-5_32 / 확장판 arXiv https://arxiv.org/abs/2409.08599
- 왜 대표적인가: 교토대 소속으로 나온 랜덤워크 추정 논문으로, API 호출 수를 비용으로 보고 인접 노드의 속성까지 활용해 추정 정확도를 높이는 방향을 보여 준다.
- 대안으로 둔 이유: 초록과 서론만 확인했다. 코드 공개 여부는 확인하지 못했다.

## 참고: 1·2번 논문의 소속 표기
1번과 2번 모두 논문상 저자 소속은 Tokyo Institute of Technology다. 3번은 Kyoto University다. 교수의 교토대 이동 시점은 연구실 페이지와 개인 페이지에서 찾지 못했다.

## 후보에 넣지 않았지만 업적 목록에서 실재를 확인한 관련 논문
(서지만 확인. 본문은 읽지 않음.)
- Kazuki Nakajima, Kazuyuki Shudo. "Random walk sampling in social networks involving private nodes." ACM TKDD, Vol. 17, Issue 4, 2022. DOI 10.1145/3561388, arXiv 2305.12314
- Mei Fukuda, Kazuki Nakajima, Kazuyuki Shudo. "Estimating the Bot Population on Twitter via Random Walk Based Sampling." IEEE Access, Vol. 10, pp. 17201–17211, 2022. DOI 10.1109/ACCESS.2022.3149887
- Kazuki Nakajima, Kazuyuki Shudo, Naoki Masuda. "Randomizing Hypergraphs Preserving Degree Correlation and Local Clustering." IEEE TNSE, Vol. 9, No. 3, pp. 1139–1153. DOI 10.1109/TNSE.2021.3133380, arXiv 2106.12162
- Rikuya Miyashita, Shiori Hironaka, Kazuyuki Shudo. "Clustering Coefficient Reflecting Pairwise Relationships within Hyperedges." Scientific Reports 15, 20729, 2025. DOI 10.1038/s41598-025-07869-8, arXiv 2410.23799
