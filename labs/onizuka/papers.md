# 오니즈카 연구실 (오사카대 鬼塚真 / Makoto Onizuka) — 대표 논문 후보

확인 경로: 연구실 공식 업적 페이지(https://www-bigdata.ist.osaka-u.ac.jp/ja/publications/)와
연구 테마 페이지(https://www-bigdata.ist.osaka-u.ac.jp/ja/research/1/ "グラフ深層学習")에서 서지를 확인했고,
arXiv·NeurIPS proceedings·GitHub에서 전문과 코드 공개 여부를 확인했다. (DBLP는 접근 차단으로 확인하지 못함.)

## 후보 3편

### 1. [읽음] Beyond Real-world Benchmark Datasets: An Empirical Study of Node Classification with GNNs
- 저자: Seiji Maekawa, Koki Noda, Yuya Sasaki, Makoto Onizuka
- 연도·학회: 2022, NeurIPS 2022 Datasets and Benchmarks Track
- 링크: https://arxiv.org/abs/2206.09144 (전문 HTML: https://arxiv.org/html/2206.09144) /
  proceedings: https://proceedings.neurips.cc/paper_files/paper/2022/hash/24d6d158531508115e628188e2697f76-Abstract.html
- 코드: https://github.com/seijimaekawa/empirical-study-of-GNNs (MIT)
- 왜 대표적인가: 연구실 테마 페이지가 "그래프 생성기와 벤치마크"를 세 축 중 하나로 내세우는데, 그 축의 중심 논문이고(합성 그래프 생성기 GenCAT으로 GNN 16종의 강약점을 특성별로 분해), 이후 연구실 논문(아래 2번)이 이 논문을 인용해 문제의식을 이어받는다.
- 고른 이유: 새 방법 제안이 아니라 "기존 방법이 어떤 조건에서 무너지는지"를 통제 실험으로 보는 논문이라 실험 설계를 읽을 거리가 가장 많고, 코드·생성 데이터·최적 하이퍼파라미터·원 결과 CSV가 공개돼 있다.

### 2. [읽음] Graph Neural Network leveraging Higher-order Class Label Connectivity for Heterophilous Graphs
- 저자: Takuto Takahashi, Itsuki Nakayama, Takahiro Mitani, Ryosuke Kikuchi, Yuya Sasaki, Makoto Onizuka
- 연도·학회: 2025, ECML PKDD 2025 (pp. 474–491)
- 링크: DOI https://doi.org/10.1007/978-3-032-05981-9_28 / arXiv https://arxiv.org/abs/2606.07475 (전문 HTML: https://arxiv.org/html/2606.07475, arXiv 등록일은 2026-06-05)
- 코드: https://github.com/TakahashiTakutooo/GNN_LCC (라이선스 표기 없음)
- 왜 대표적인가: 연구실이 내세우는 "헤테로필리 GNN" 축의 가장 최근 국제학회 논문이고, 현재 재학생 세대가 1저자인 방법 제안형 논문이라 지금 연구실에서 석사생이 내는 논문의 형태를 보여 준다.
- 고른 이유: 1번(벤치마크·실증형)과 성격이 다른 "방법 제안 + 정확도 표" 유형이라 두 편을 함께 보면 연구실 논문의 두 가지 형태를 모두 확인할 수 있고, arXiv에 전문이 있으며 데이터가 모두 공개 벤치마크다.

### 3. [대안] GuP: Fast Subgraph Matching by Guard-based Pruning
- 저자: Junya Arai, Yasuhiro Fujiwara, Makoto Onizuka
- 연도·학회: 2023, Proceedings of the ACM on Management of Data (PACMMOD) Vol. 1, No. 2 — SIGMOD 2023
- 링크: DOI https://doi.org/10.1145/3589312 / arXiv https://arxiv.org/abs/2306.06557
- 코드: https://github.com/araij/gup (Rust 구현이라고 검색 결과에 표시됨. 저장소 내용은 직접 열어 보지 않음)
- 왜 대표적인가: 연구실의 그래프 DB·알고리즘 쪽(서브그래프 매칭 고속화)을 대표하는 SIGMOD 논문으로, 1·2번이 다루지 않는 "속도가 기여인 DB 논문" 유형이다.
- 대안으로 남긴 이유: 본문은 읽지 않았다(서지와 arXiv 초록 수준만 확인). 그래프 학습 축 두 편을 먼저 읽기로 했다.

## 후보에서 뺀 것 / 찾지 못한 것

- **GraphRAG**: 오니즈카 교수가 저자인 GraphRAG 국제학회·저널 논문은 공식 업적 페이지에서 **못 찾음**. 검색에서 DEIM 2025(국내 포럼) 발표 "A survey on GraphRAG: Methods, Challenges and Future Directions" (Guangcan Li, Makoto Onizuka, https://pub.confit.atlas.jp/ja/event/deim2025/presentation/6D-03)만 나왔고, 전문은 확인하지 못했다.
- **GNN→MLP 증류**: 연구실 테마 페이지에 "NAAM: Node-Aware Attention Mechanism for Distilling GNNs-to-MLP (Student Abstract)" (Itsuki Nakayama, Makoto Onizuka, AAAI 2025, pp. 29433–29435)가 있다. 2~3쪽짜리 Student Abstract라 읽기 노트 대상에서 뺐다. 검색 결과에 같은 저자의 저널 논문(KACE)이 보였으나 서지를 직접 확인하지 못했다.
- **그래프 DB 쿼리 최적화**: 공식 업적 페이지에 "Language-aware Indexing for Conjunctive Path Queries" (Yuya Sasaki, George Fletcher, Makoto Onizuka, ICDE 2022)가 있다. 전문 공개 여부는 확인하지 않았다.
- 같은 그래프 학습 축의 다른 논문(공식 페이지에서 서지만 확인): "GNN Transformation Framework for Improving Efficiency and Scalability" (ECML PKDD 2022), "GenCAT" (Information Systems 115, 2023), "Adaptive Node Embedding Propagation for Semi-supervised Classification" (ECML PKDD 2021).
