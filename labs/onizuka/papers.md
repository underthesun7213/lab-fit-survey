# 오니즈카 연구실 (오사카대 鬼塚真 / Makoto Onizuka) — 대표 논문 후보

확인 경로: 연구실 공식 업적 페이지(https://www-bigdata.ist.osaka-u.ac.jp/ja/publications/)와
연구 테마 페이지(https://www-bigdata.ist.osaka-u.ac.jp/ja/research/1/ "グラフ深層学習")에서 서지를 확인했고,
arXiv·NeurIPS proceedings·GitHub에서 전문과 코드 공개 여부를 확인했다. (DBLP는 접근 차단으로 확인하지 못함.)

**2026-12-25 재선정.** 재검색(이 파일 끝의 "2026-12-25 재검색" 절)에서 교수가 마지막 저자인 GraphRAG 프리프린트를 찾았고, 2024–2026년 논문의 다수가 LLM·에이전트와 DB 시스템이라는 것을 확인했다. 사용자가 읽을 2편과 재현 대상을 다시 고르라고 해서 아래 3편으로 바꿨다.
1차 선정(2026-12-19)의 후보 설명은 "1차 선정 (2026-12-19)" 절로 옮겼다. 재현 계획은 `repro/PLAN.md`에 있다.

## 후보 3편 (2026-12-25 재선정)

### 1. [읽음] Automated Enrichment Analysis with GraphRAG: Efficient Multi-Database ORA Extraction and Biological Interpretation
- 저자: Guangcan Li, Shuyuan Zheng, Jiayao Liu, Shigeto Seno, Makoto Onizuka
- 연도·게재지: 2026, arXiv 프리프린트(arXiv:2610.30710, 2026-10-22). arXiv 코멘트에 IEEE BIBM 2026 채택이라고 적혀 있다. 프로시딩 수록(DOI, 쪽수)은 확인하지 못했다.
- 링크: https://arxiv.org/abs/2610.30710
- 코드: https://github.com/ggnb367/GBOR-RAG (라이선스 표기 없음)
- 노트: `notes/gbor-rag-graphrag-enrichment.md` (전문을 읽음)
- 왜 대표적인가: 오니즈카 교수가 마지막 저자인 논문 가운데 찾은 유일한 GraphRAG 논문이고, 2024–2026년 논문 분포에서 가장 많은 LLM 계열과 연구실의 기존 축인 그래프가 만나는 자리에 있다.
- 고른 이유: 1차 선정 3편이 모두 그래프 쪽이라 빠져 있던 "그래프 + LLM" 유형을 한 편 넣기 위해서다. 7쪽이고 코드와 예시 산출물이 공개돼 있다.

### 2. [읽음, 재현 대상] Graph Neural Network leveraging Higher-order Class Label Connectivity for Heterophilous Graphs
- 저자: Takuto Takahashi, Itsuki Nakayama, Takahiro Mitani, Ryosuke Kikuchi, Yuya Sasaki, Makoto Onizuka
- 연도·게재지: 2025, ECML PKDD 2025 (pp. 474–491)
- 링크: DOI https://doi.org/10.1007/978-3-032-05981-9_28 / arXiv https://arxiv.org/abs/2606.07475 (전문 HTML: https://arxiv.org/html/2606.07475, arXiv 등록일은 2026-06-05)
- 코드: https://github.com/TakahashiTakutooo/GNN_LCC (라이선스 표기 없음)
- 노트: `notes/lcc-heterophily-label-walk.md` (1차 선정 때 전문을 읽음. 노트는 그대로 두고 3절만 2026-12-25에 저장소 확인 내용으로 갱신)
- 왜 대표적인가: 2024–2026년 오니즈카 교수 저자 논문 가운데 국제학회 풀 페이퍼 GNN으로는 유일하고, 교수가 마지막 저자이며 연구실 학생이 1저자인 방법 제안형 논문이다.
- 고른 이유: 그래프 학습 축의 가장 최근 풀 페이퍼다. 코드가 공개돼 있고 데이터가 모두 공개 벤치마크이며 표 6에 최적 하이퍼파라미터가 있어, 논문 수치와 숫자 대 숫자로 대조하는 재현 대상으로 삼았다.

### 3. [대안] Adaptive Layer Selection for Layer-Wise Token Pruning in LLM Inference
- 저자: Rei Taniguchi, Yuyang Dong, Makoto Onizuka, Chuan Xiao (오니즈카 교수는 세 번째 저자. arXiv 메타데이터로 확인)
- 연도·게재지: 2026, ACL 2026 Findings (arXiv 코멘트와 코드 저장소 README에 "ACL 2026 Findings"라고 적혀 있다. 쪽수 pp. 967–986은 재검색 때 적은 값이고 이번에 ACL Anthology에서 다시 확인하지는 않았다)
- 링크: arXiv https://arxiv.org/abs/2601.07667 (v2, 최초 등록 2026-01-12)
- 코드: https://github.com/TANIGUCHIREI/ASL (저장소가 있고 README·평가 스크립트가 들어 있는 것을 확인. 라이선스 표기 없음. README의 환경은 CUDA 12.2, Python 3.9, torch 2.1.0, transformers 4.45.0)
- 왜 대표적인가: 연구실 사이트의 연구 주제 "大規模言語モデル最適化"에 해당하고 1저자가 연구실 학생이다. 1·2번이 다루지 않는 "LLM 추론 효율화" 유형이다.
- 대안으로 남긴 이유: 본문은 읽지 않았다(arXiv 초록·서지·저자와 코드 저장소 존재만 확인). 초록 기준으로, 층별 토큰 가지치기에서 토큰을 고르는 층을 어텐션 점수 순위의 분산으로 적응적으로 정하는 학습 불필요 방법(ASL)이고, InfiniteBench·RULER·NIAH로 평가한다.

## 1차 선정 (2026-12-19)

재선정 전의 후보 3편이다. 설명은 1차 선정 때 쓴 그대로 둔다. 표시([읽음], [대안])와 설명 안의 "1번", "2번"도 1차 선정 기준이다.
- NeurIPS 2022 논문의 노트 `notes/beyond-benchmark-gnn-empirical.md`는 **읽을 2편 밖의 추가 노트**로 남긴다(파일은 그대로 둔다). 1차 선정에서는 이 논문이 재현 대상이었다.
- ECML PKDD 2025 논문은 재선정에서도 남아 위 2번이 됐다.
- GuP는 1차 선정의 대안이었고 본문은 읽지 않았다.

### 1차-1. [읽음] Beyond Real-world Benchmark Datasets: An Empirical Study of Node Classification with GNNs
- 저자: Seiji Maekawa, Koki Noda, Yuya Sasaki, Makoto Onizuka
- 연도·학회: 2022, NeurIPS 2022 Datasets and Benchmarks Track
- 링크: https://arxiv.org/abs/2206.09144 (전문 HTML: https://arxiv.org/html/2206.09144) /
  proceedings: https://proceedings.neurips.cc/paper_files/paper/2022/hash/24d6d158531508115e628188e2697f76-Abstract.html
- 코드: https://github.com/seijimaekawa/empirical-study-of-GNNs (MIT)
- 왜 대표적인가: 연구실 테마 페이지가 "그래프 생성기와 벤치마크"를 세 축 중 하나로 내세우는데, 그 축의 중심 논문이고(합성 그래프 생성기 GenCAT으로 GNN 16종의 강약점을 특성별로 분해), 이후 연구실 논문(아래 2번)이 이 논문을 인용해 문제의식을 이어받는다.
- 고른 이유: 새 방법 제안이 아니라 "기존 방법이 어떤 조건에서 무너지는지"를 통제 실험으로 보는 논문이라 실험 설계를 읽을 거리가 가장 많고, 코드·생성 데이터·최적 하이퍼파라미터·원 결과 CSV가 공개돼 있다.

### 1차-2. [읽음] Graph Neural Network leveraging Higher-order Class Label Connectivity for Heterophilous Graphs
- 저자: Takuto Takahashi, Itsuki Nakayama, Takahiro Mitani, Ryosuke Kikuchi, Yuya Sasaki, Makoto Onizuka
- 연도·학회: 2025, ECML PKDD 2025 (pp. 474–491)
- 링크: DOI https://doi.org/10.1007/978-3-032-05981-9_28 / arXiv https://arxiv.org/abs/2606.07475 (전문 HTML: https://arxiv.org/html/2606.07475, arXiv 등록일은 2026-06-05)
- 코드: https://github.com/TakahashiTakutooo/GNN_LCC (라이선스 표기 없음)
- 왜 대표적인가: 연구실이 내세우는 "헤테로필리 GNN" 축의 가장 최근 국제학회 논문이고, 현재 재학생 세대가 1저자인 방법 제안형 논문이라 지금 연구실에서 석사생이 내는 논문의 형태를 보여 준다.
- 고른 이유: 1번(벤치마크·실증형)과 성격이 다른 "방법 제안 + 정확도 표" 유형이라 두 편을 함께 보면 연구실 논문의 두 가지 형태를 모두 확인할 수 있고, arXiv에 전문이 있으며 데이터가 모두 공개 벤치마크다.

### 1차-3. [대안] GuP: Fast Subgraph Matching by Guard-based Pruning
- 저자: Junya Arai, Yasuhiro Fujiwara, Makoto Onizuka
- 연도·학회: 2023, Proceedings of the ACM on Management of Data (PACMMOD) Vol. 1, No. 2 — SIGMOD 2023
- 링크: DOI https://doi.org/10.1145/3589312 / arXiv https://arxiv.org/abs/2306.06557
- 코드: https://github.com/araij/gup (Rust 구현이라고 검색 결과에 표시됨. 저장소 내용은 직접 열어 보지 않음)
- 왜 대표적인가: 연구실의 그래프 DB·알고리즘 쪽(서브그래프 매칭 고속화)을 대표하는 SIGMOD 논문으로, 1·2번이 다루지 않는 "속도가 기여인 DB 논문" 유형이다.
- 대안으로 남긴 이유: 본문은 읽지 않았다(서지와 arXiv 초록 수준만 확인). 그래프 학습 축 두 편을 먼저 읽기로 했다.

## 후보에서 뺀 것 / 찾지 못한 것

(1차 선정 시점의 기록이다. GraphRAG 항목은 재검색에서 논문을 찾아 위 재선정 1번이 됐다.)

- **GraphRAG**: 오니즈카 교수가 저자인 GraphRAG 국제학회·저널 논문은 공식 업적 페이지에서 **못 찾음**. 검색에서 DEIM 2025(국내 포럼) 발표 "A survey on GraphRAG: Methods, Challenges and Future Directions" (Guangcan Li, Makoto Onizuka, https://pub.confit.atlas.jp/ja/event/deim2025/presentation/6D-03)만 나왔고, 전문은 확인하지 못했다.
- **GNN→MLP 증류**: 연구실 테마 페이지에 "NAAM: Node-Aware Attention Mechanism for Distilling GNNs-to-MLP (Student Abstract)" (Itsuki Nakayama, Makoto Onizuka, AAAI 2025, pp. 29433–29435)가 있다. 2~3쪽짜리 Student Abstract라 읽기 노트 대상에서 뺐다. 검색 결과에 같은 저자의 저널 논문(KACE)이 보였으나 서지를 직접 확인하지 못했다.
- **그래프 DB 쿼리 최적화**: 공식 업적 페이지에 "Language-aware Indexing for Conjunctive Path Queries" (Yuya Sasaki, George Fletcher, Makoto Onizuka, ICDE 2022)가 있다. 전문 공개 여부는 확인하지 않았다.
- 같은 그래프 학습 축의 다른 논문(공식 페이지에서 서지만 확인): "GNN Transformation Framework for Improving Efficiency and Scalability" (ECML PKDD 2022), "GenCAT" (Information Systems 115, 2023), "Adaptive Node Embedding Propagation for Semi-supervised Classification" (ECML PKDD 2021).

## 2026-12-25 재검색 — GraphRAG와 최근 방향

1차 조사에서 못 찾은 GraphRAG 논문과 2024–2026년 논문 목록을 다시 찾았다. 아래는 재검색 시점에 서지·초록·연구실 페이지만 확인해 적은 것이다. 이 재검색 결과를 보고 같은 날 읽을 2편과 재현 대상을 다시 골랐다(맨 위 "후보 3편"). 그 뒤 GraphRAG 논문은 전문을 읽어 노트를 썼고, 나머지 논문의 본문은 읽지 않았다.

- 접근한 출처: 연구실 업적 페이지 https://www-bigdata.ist.osaka-u.ac.jp/ja/publications/ 와 연구 주제 페이지(/ja/research/, /research/1/~/3/), 멤버 페이지, OpenAlex API, arXiv API, Semantic Scholar API, Crossref API.
- 접근하지 못한 출처: DBLP(봇 확인 페이지), researchmap API(403), DEIM 2025 발표 페이지(403), Google Scholar(시도하지 않음).

### GraphRAG

- 찾음: Automated Enrichment Analysis with GraphRAG: Efficient Multi-Database ORA Extraction and Biological Interpretation — Guangcan Li, Shuyuan Zheng, Jiayao Liu, Shigeto Seno, Makoto Onizuka(마지막 저자); arXiv:2610.30710 (2026-10-22); arXiv 코멘트에 IEEE BIBM 2026 채택이라고 적혀 있다; https://arxiv.org/abs/2610.30710 ; 코드 https://github.com/ggnb367/GBOR-RAG (라이선스 표기 없음). 7쪽. 여러 유전자 집합 DB를 지식 그래프로 묶고 그래프에서 근거 서브그래프를 찾아 LLM이 생물학적 해석을 쓰게 하는 생물정보학 응용이다. arXiv 메타데이터(제목·저자·코멘트)는 직접 확인했다. 재선정 후 전문을 읽었다(`notes/gbor-rag-graphrag-enrichment.md`).
- 1차 조사에서 못 찾은 이유: 연구실 업적 페이지에 실려 있지 않다.
- 확인하지 못한 것: BIBM 2026 프로시딩 수록 여부(DOI, 쪽수). 저장소는 재선정 후 확인했다: 지식 그래프 본체와 42개 질의 중 41개의 입력은 들어 있지 않고, 질의 1개(GSE1297)의 단계별 산출물만 있다.
- 연구실 사이트의 연구 주제 페이지에는 GraphRAG·RAG라는 말이 없다. 사이트 전체에서 "GraphRAG"는 멤버 페이지의 인턴 자기소개 한 곳에만 나온다.
- 오니즈카 교수가 저자인 다른 GraphRAG·RAG 논문은 찾지 못했다. GraphCompliance(arXiv:2510.26309)는 arXiv 코멘트에 교수가 v1에 기여했다고 적혀 있으나 현재 저자 목록에는 없다.

### GNN→MLP 증류

- 여전히 AAAI 2025 Student Abstract(NAAM, pp. 29433–29435, 3쪽) 한 편뿐이다. 풀 페이퍼는 OpenAlex, arXiv, Crossref에서 찾지 못했다.

### 2024–2026년 오니즈카 교수 저자 논문의 분포

- 확인된 30편을 제목·게재지만 보고 나누면 LLM·에이전트 13편, DB 시스템·데이터 관리 12편, GNN 2편, 프라이버시·연합학습·생성모델 3편이다. DBLP를 보지 못해 워크숍·데모 논문은 빠졌을 수 있다.
- LLM 계열은 대부분 다른 교원(肖川, 鄭舒元)이 마지막·교신 위치이고 오니즈카 교수는 중간 저자다. 교수가 마지막 저자인 것은 GNN 2편, DOLAP 워크숍 2편, 위 GraphRAG 논문, Flow-Join++ 등이다.
- 연구실 사이트의 현재 연구 주제는 グラフ深層学習, グラフデータベース管理システム, 大規模言語モデル最適化, スマート・エージェント, 検証可能なデータエコシステム, 分散クエリ処理最適化, データ統合システム이다.
- 그래프 심층학습 페이지에 과연비 기반연구(A) 25H01117 "大規模グラフを対象とした深層学習と検索の高性能化に関する研究"(2025-04~2030-03)이 적혀 있다.

### 1차 선정과 비교해 보이는 것

- 1차 선정의 후보 3편이 모두 그래프 쪽이라, 2024–2026년 논문의 다수(LLM·에이전트, DB 시스템)는 후보에 없다.
- 1차 선정에서 읽은 2편 중 ECML PKDD 2025 논문은 2024–2026년 오니즈카 교수 저자 논문 가운데 국제학회 풀 페이퍼 GNN으로는 유일하다. NeurIPS 2022 논문은 1저자가 졸업했다.
- 1차 선정의 대안인 GuP(SIGMOD 2023)의 주제 서브그래프 매칭은 연구실 사이트가 "過去の研究テーマ"로 분류하고 있다.

### 1차 검토에서 빠진 최근 논문

- 위 GraphRAG 논문(arXiv:2610.30710). → 재선정 1번.
- Adaptive Layer Selection for Layer-Wise Token Pruning in LLM Inference — ACL 2026 Findings, pp. 967–986; 코드 https://github.com/TANIGUCHIREI/ASL — 연구 주제 "大規模言語モデル最適化"에 해당하고 1저자가 연구실 학생이다. → 재선정 3번(대안). arXiv:2601.07667. 같은 주제의 일본어 저널판(日本データベース学会和文論文誌 Vol. 24-J, 2026)이 있다.
- Large Language Models as Urban Residents (LLMob) — NeurIPS 2024; 코드 https://github.com/Wangjw6/LLMob — 연구 주제 "スマート・エージェント" 페이지의 관련 논문.
- Ultraverse: An Efficient What-if Analysis Framework… — PACMMOD 3(1), 2025 — 최근 DB 시스템 논문. 코드 공개 여부는 확인하지 않았다.
