# Automated Enrichment Analysis with GraphRAG: Efficient Multi-Database ORA Extraction and Biological Interpretation

- 저자: Guangcan Li, Shuyuan Zheng, Jiayao Liu, Shigeto Seno, Makoto Onizuka (오니즈카 교수가 마지막 저자. Jiayao Liu는 중국의과대학 부속 제1병원 소속, 나머지 넷은 오사카대 정보과학연구과)
- 게재: arXiv:2610.30710v1 [cs.IR], 2026-10-22 등록. arXiv 코멘트에 "Accepted to the 2026 IEEE International Conference on Bioinformatics and Biomedicine (IEEE BIBM 2026)"라고 적혀 있다. 프로시딩 수록 여부(DOI, 쪽수)는 확인하지 못했다.
- 링크: https://arxiv.org/abs/2610.30710
- 코드: https://github.com/ggnb367/GBOR-RAG (라이선스 표기 없음. GitHub API의 license 값이 비어 있고 LICENSE 파일도 없다)
- **읽은 범위: 전문.** arXiv PDF v1(7쪽: 1~6절, 감사의 글, 참고문헌 28건)을 PyMuPDF로 텍스트 추출해 읽었다. 부록은 없다.
  표 I~VI의 수치는 추출 텍스트로 읽었고, 2·5·6쪽을 PNG로 렌더링해 그림 1~3과 표 II~V, 식 (6)을 눈으로 대조했다(식 (6)은 텍스트 추출에서 분수선이 빠져 그림 1의 표기로 확인했다).
  그림 2(a)(b)의 막대·꺾은선 값은 축 눈금 수준으로만 읽었고, 그림 3의 노드 이름은 해상도 때문에 읽지 못했다.
  논문이 "실험 세부는 GitHub 저장소에 있다"고 한 부분은 저장소의 README.md, DATA.md, requirements.txt, 파일 목록, 그리고 스크립트 6개(`GraphRAG/graphrag_ora.py`, `GraphRAG/pcst_retrieval.py`, `ORA_analysis.py`, `experiment1/faithfulness_*.py`, `experiment1/integration_content_judge.py`, `experiment2/interp_quality_judge.py`)와 판정 프롬프트 1개를 열어 확인했다. 저장소는 실행하지 않았고 데이터도 내려받지 않았다.

## 용어 (처음 나오는 생물정보학 용어)

- enrichment analysis(농축 분석): 실험에서 뽑힌 유전자 목록에 어떤 기능·경로·질병에 속한 유전자가 우연보다 많이 들어 있는지 따지는 분석의 총칭.
- ORA(over-representation analysis, 과대표현 분석): 농축 분석의 한 방식. 미리 정의된 유전자 집합(term)이 유의한 유전자 목록 안에 우연 수준보다 많이 겹치는지를 초기하분포 단측 검정으로 본다(식 1).
- term / gene-set database: term은 DB가 정의한 유전자 집합 하나(경로, 생물학적 과정 등)이고, GO·KEGG·Reactome 등이 그런 집합을 모아 둔 DB다.
- differentially expressed genes(발현 차이 유전자): 두 조건 사이에서 발현량이 유의하게 달라진 유전자. 이 논문은 log fold change 부호로 상향(S+)·하향(S−)을 나눠 ORA를 따로 돌린다(식 2).
- GEO: 공개 유전자 발현 데이터 저장소. GSE 번호가 실험 하나를 가리킨다.

## 요약

기존 ORA는 DB마다 따로 순위표를 내놓기 때문에 DB 사이에서 어떤 term들이 같은 유전자를 통해 이어지는지가 드러나지 않고, LLM이 쓴 해석의 각 주장이 근거에 실제로 있는지를 확인하는 평가도 드물다는 데서 출발한다(1절).
7개 유전자 집합 DB를 term–gene 이분 그래프 하나로 묶고(term 33,199개, 유전자 20,604개, 엣지 1,100,511개, 표 I), 그 그래프 위에서 ORA를 계산한 뒤, DB별 상위 term에 "상금"을 주고 엣지에 비용을 매겨 prize-collecting Steiner tree(PCST)로 작은 연결 서브그래프를 뽑아 LLM에 근거로 준다(4절). 이것이 GBOR-RAG다.
PubMed 문헌 노드를 더한 변형(advanced)도 제안한다(4.F절).
보고한 결과는 네 가지다: 기존 ORA와의 일치(평균 Pearson 0.997)와 질의 시간 중앙값 37배 단축(표 II, 그림 2), 서브그래프 평균 36.8노드와 통합 점수(표 IV), 주장 단위 충실도 0.90(표 V), 문헌 층 추가 시 해석 품질 4.17 → 4.75(표 VI).

## 1. 무엇이 기여로 인정되는가

- 논문이 내세우는 기여 네 가지(1절 끝): (1) term–gene 지식 그래프 위의 ORA 구현(정확도 유지 + 속도), (2) DB 간 통합을 "작고 연결된 서브그래프 검색"으로 정식화, (3) 주장 단위 충실도(claim-level faithfulness) 지표, (4) PubMed 문헌 층 확장.
- 기여의 성격은 **기존 부품을 한 응용 영역에 맞춰 조립한 시스템 + 그 시스템을 재는 평가 지표**다. 통계 검정은 기존 초기하 검정 그대로이고(4.C절: "reuse the hypergeometric test of Eq. (1)"), 검색은 G-Retriever [15]의 PCST 관점을 가져와 `pcst_fast` 솔버로 푼다(2.B절, 4.D절). 새로 정한 것은 상금 설계다: term 상금은 −log10 p를 상한 c_max로 자르고 정규화한 값(식 4), 유의 유전자는 작은 고정 상금 π0, 엣지는 균일 비용 c0(식 5), PMID 노드는 NPMI(식 6).
- DB 간 균형을 전역 p값 순위가 아니라 "DB별 상위 k개 후보"로 맞춘다는 설계 논리가 방법의 근거로 제시된다(4.B절 "Why direct merging fails", 4.D절).
- 충실도 지표는 생성문을 원자적 주장으로 쪼개고(FActScore [28] 방식) 독립 LLM 판정자가 "그 시스템에 주어진 근거에 의해 함의되는가"를 0/1로 매긴 비율이다(식 7). 논문은 이 지표가 생물학적 정확성이 아니라 근거와의 일관성을 잰다고 명시한다(5.C절).
- 이론적 보증은 주장하지 않는다. 속도 주장은 있다(중앙값 37배, 최대 48배).

## 2. 실험 절의 구조

- **유형: 구성요소별 평가 네 묶음.** 5절이 A~D로 나뉘고, 묶음마다 Purpose / Settings / (Judge reliability) / Result 소제목을 둔다.
  - A. 그래프 ORA의 정확도·효율 → 표 II, 그림 2
  - B. DB 간 통합의 질 → 표 IV(구조 지표 + LLM 판정 점수), 표 III 위쪽(판정자 보정)
  - C. 주장 단위 충실도 → 표 V
  - D. 문헌 층 추가의 효과(naive 대 advanced) → 표 VI, 그림 3(정성 예시 1건), 표 III 아래쪽
- **데이터**: 질의는 GEO2KEGG [19]의 실제 질의 42개(5절 공통 설정). 알츠하이머병 질의 GSE1297을 예시로 쓴다. 지식 그래프는 표 I의 7개 DB(Open Targets 25.03, DisGeNET, GO BP, Reactome, WikiPathways, KEGG, MSigDB Hallmark)이고, advanced는 NCBI 유전자–문헌 표에서 만든 PMID 노드 799,126개·엣지 1,991,461개를 더한다(표 I 아래).
- **비교 대상**
  - A: GSEABenchmarkeR [19]의 기존 ORA. 정확도 비교는 42개 중 "참조가 있는" 8개 질의에서만 한다(5.A절).
  - B: top-k pooling(DB별 상위 term을 그냥 모음)과 Enrichr-KG [8]. 둘 다 같은 ORA 점수·같은 후보 term에서 만든다.
  - C: 기존 해석 시스템 GeneAgent [13], MAPA [9]. 각 시스템이 자기 근거로 해석 1건을 만든다.
  - D: naive 대 advanced GBOR-RAG(생성기와 프롬프트는 같고 근거만 다름).
- **사용한 LLM**: 해석 생성은 DeepSeek-V4-Pro(API 모델명 `deepseek-v4-pro`, temperature 0.2), 판정은 GPT-5-mini(`gpt-5-mini-2025-08-07`, temperature 0)(5절 공통 설정). 논문은 DeepSeek-V4-Pro를 "open-weight"라고 쓰지만 호출은 API로 한다.
- **평가를 무엇으로 했는가**
  - A: 정답 대조. 기존 ORA 결과와 Pearson·Spearman(−log10 p), 상위 10개 Jaccard, 명목 p<0.05 집합의 F1(표 II). 시간은 그래프를 한 번 만든 뒤의 질의당 시간.
  - B: 구조 지표(노드 수, 연결 성분 수, 단일 성분 비율)는 계산값, 내용 점수(관련성·통합·가교·전체, 1~5점)는 **LLM 판정자**(표 IV).
  - C: **LLM 판정자**가 주장을 쪼개고 지지 여부를 매긴다(식 7, 표 V). 사람이 매긴 충실도 값은 없다.
  - D: **LLM 판정자**가 여섯 차원을 1~5점으로 매긴다. 텍스트당 판정 3회(표 VI 캡션).
  - 사람 평가는 판정자 보정용 소표본에만 있다: B는 질의 3개의 서브그래프 18개를 훈련된 주석자 2명이, D는 질의 6개의 해석 12건을 주석자 3명이 블라인드로 채점했다(5.B, 5.D절, 표 III). 사람–LLM 순위 상관은 서브그래프 0.53, 해석 0.69다.
  - 생물학적으로 옳은지에 대한 정답 세트는 없다. 논문도 점수를 "같은 루브릭 아래의 비교 근거"로만 쓴다고 적는다(5절 공통 설정).
- **반복·편차**: 표 II·IV·V·VI는 모두 질의(또는 극) 평균이고 표준편차·신뢰구간은 없다. 방법 간 차이는 질의 단위 양측 paired Wilcoxon 부호순위 검정으로 본다(5절 공통 설정; p값은 5.B, 5.C, 5.D절 본문). 생성을 여러 번 반복했다는 기술은 없다.
- **하이퍼파라미터**: 검색 설정은 전 실험에서 한 벌로 고정이다: DB당 후보 k=20, c_max=20, π0=0.2, c0=0.45(5절 공통 설정). 이 값을 어떻게 정했는지와 값을 바꿨을 때의 결과는 없다.
- **없는 것**: 상금·비용 파라미터 민감도, 구성요소 제거 실험(구조 단서인 hub·bridging 유전자 표기의 효과 등), 생성 LLM을 바꾼 결과, 생성 반복에 따른 변동, 사람이 직접 매긴 충실도, 생물학적 정확성 평가.

## 3. 재현하려면 실제로 손이 가는 작업

- **코드**: 공개. 파이프라인(`ORA_analysis.py` → `GraphRAG/pcst_retrieval.py` → `GraphRAG/graphrag_ora.py`)과 실험 스크립트(`experiment1/`, `experiment2/`), 생성·판정 프롬프트가 들어 있다. Python 3.10 이상, 의존성은 pandas, numpy, scipy, networkx, matplotlib, requests, pcst_fast, tiktoken, pyarrow이고 버전 고정은 없다(README, requirements.txt). GPU를 쓰는 부분은 없다.
- **이미 제공되는 것**: 질의 1개(GSE1297)에 대한 전 단계 산출물(`example_GSE1297/`: 입력 유전자 목록, DB별 ORA 순위표, naive·advanced 서브그래프 JSON, 근거 텍스트와 생성된 해석, 세 방법의 서브그래프 근거, 그림). 판정 프롬프트 4종(`experiment1/prompts/`).
- **제공되지 않는 것**(DATA.md, .gitignore)
  - 지식 그래프 본체. 수백 MB라 싣지 않았고 공개 원천에서 빌드 스크립트로 다시 만들라고 한다. Open Targets(parquet)와 Enrichr GMT(Reactome, MSigDB Hallmark)는 형식이 적혀 있으나, GO BP·KEGG·WikiPathways·DisGeNET 네 DB와 유전자 노드는 "node/edge CSV"를 `data/` 아래에 두라고만 돼 있고 그 CSV를 어디서 받는지는 DATA.md에 없다.
  - 문헌 층 입력(`bio_knowledge_data/pmid_gene.tsv`, NCBI gene2pubmed의 사람 부분집합). 직접 받아 가공해야 한다.
  - 질의 42개 중 41개의 입력(유의 유전자 목록과 배경 유전자). GEO2KEGG에서 limma로 발현 차이 분석을 해서 만들어야 한다(2.A절). 이 전처리 스크립트는 저장소 파일 목록에 없다.
  - 비교 대상의 출력. 기존 ORA 참조값, GeneAgent·MAPA의 출력은 "각자의 도구로 만들며 여기 포함하지 않는다"고 적혀 있다. `experiment1/accuracy_evaluate.py`의 오류 메시지가 가리키는 `rq1_traditional_ora.R`과, 시간 비교가 읽는 `traditional_benchmark.csv`는 저장소에 없다.
  - 실험 결과 파일과 사람 채점표(`experiment1/results_*/`, `experiment2/results/`는 .gitignore 대상). 표 II~VI의 질의별 원 수치는 저장소에 없다.
- **유료 API**: 필요하다. README가 생성에 `DEEPSEEK_API_KEY`, 판정에 `OPENAI_API_KEY`를 요구하고, 코드는 두 회사의 chat-completion HTTP 엔드포인트만 호출한다(`GraphRAG/graphrag_ora.py`). 로컬 모델로 돌리는 경로는 코드에 없다. 표 III~VI를 다시 얻으려면 42개 질의에 대해 생성과 판정(D는 텍스트당 3회)을 호출해야 한다. 총 호출 비용은 논문에 없다.
- **논문과 코드가 다른 곳**: 코드의 생성 기본 모델은 `deepseek-chat`이고 논문이 적은 `deepseek-v4-pro`가 아니다. 판정 기본 모델은 `gpt-5-mini`로 날짜 접미사가 없다. 논문 설정대로 하려면 `--model`을 직접 지정해야 한다.
- **시드**: `pcst_fast` 호출은 무작위 요소 없이 고정 인자("strong" 가지치기, 루트 없음, 군집 1개)로 부른다. LLM 호출에는 시드 인자가 없고 temperature 0.2라서 같은 입력에도 생성문이 달라질 수 있다.
- **유료 API 없이 다시 얻을 수 있는 범위**(추정): 그래프 ORA 수치와 시간(표 II, 그림 2의 graph 쪽), 서브그래프 구조 지표(표 IV 왼쪽 절반)는 지식 그래프와 질의 입력만 있으면 계산된다. 다만 표 II의 비교 상대와 그림 2의 기존 ORA 시간은 R 쪽 산출물이 있어야 한다. GSE1297 한 건은 저장소의 `2_graph_ora/`, `3_subgraph/` 산출물과 대조할 수 있다.
- **계산 자원**: 논문에 실행 환경 기재가 없다. 질의당 0.4초(5.A절)라는 수치가 어떤 기계에서 나온 것인지 알 수 없다.

## 4. 재현하고 나면 손에 남는 기술

- 여러 유전자 집합 DB(GMT, parquet, CSV)를 식별자(Entrez ID)로 맞춰 하나의 이분 그래프로 만드는 데이터 통합 작업.
- 초기하 검정 기반 ORA를 그래프 이웃 집합 위에서 직접 구현하고, 기존 도구 결과와 상관·상위 겹침·F1로 대조하는 검증 절차.
- 노드 상금과 엣지 비용을 설계해 PCST로 근거 서브그래프를 뽑는 그래프 검색(`pcst_fast` 사용법, 상한·정규화로 상금 척도를 맞추는 법).
- 서브그래프를 텍스트 근거로 선형화하고(term–유전자 목록, hub·bridging 유전자 표기) LLM 프롬프트에 넣는 GraphRAG 생성 단계.
- LLM-as-a-judge 평가 설계: 주장 분해형 충실도 지표, 루브릭 점수, 소표본 사람 채점과의 순위 상관으로 판정자를 보정하는 절차, 질의 단위 paired Wilcoxon 검정.
- NPMI로 문헌 노드의 특이성을 점수화하는 법.

## 5. 한계와 미해결 문제

### 논문이 직접 밝힌 것

- 평가가 소표본 사람 채점으로 보정한 LLM 판정자에 의존한다. 더 큰 전문가 평가는 향후 과제다(6절).
- 충실도는 주어진 근거와의 일관성이지 생물학적 정확성이 아니다(5.C절, 6절).
- LLM 판정 점수는 같은 루브릭 아래의 비교 근거이지 절대적 척도가 아니다(5절 공통 설정). 서브그래프 평가에서 사람–LLM 상관은 0.53으로 "moderate"이고, 그래서 판정자를 집계 비교에만 쓴다고 적는다(5.B절).
- 강한 압축 아래에서 관련성 점수는 top-k pooling과 같고 Enrichr-KG보다 낮다(5.B절, 표 IV: 3.89 대 4.09). 전체 유용성은 Enrichr-KG와 유의하게 다르지 않다(p = 0.08).
- DisGeNET과 Open Targets에서 기존 ORA와의 상위 term 겹침이 낮다(Jaccard@10 0.343, F1 0.709~0.727). 논문은 두 구현의 라이브러리 버전과 배경 유전자 집합 차이 때문이라고 설명한다(5.A절).
- MAPA의 충실도 0.29는 모듈 군집 단계가 적용되는 질의 부분집합에서만 잰 값이다(5.C절).

### 읽으면서 보인 것

- 표 V에서 GBOR-RAG는 보고서당 주장 수가 9.39개로 GeneAgent(19.90), MAPA(20.52)의 절반 이하다. 지지된 주장의 개수는 GeneAgent가 13.88개로 GBOR-RAG의 8.15개보다 많다. 충실도는 비율이라 주장을 적게 쓰는 시스템에 유리할 수 있는데, 주장 수를 맞춘 비교는 없다.
- 충실도는 각 시스템이 "자기 생성기에 준 근거"를 기준으로 잰다(5.C절). 근거의 형식과 크기가 시스템마다 다르므로(0.80K~32.33K 토큰) 판정자가 주장을 근거에서 찾는 난이도도 다를 수 있다. 이 차이를 통제한 분석은 없다.
- GeneAgent와 MAPA가 어떤 LLM으로 생성했는지 본문에 없다. "생성기들과 다른 계열의 판정자"라는 문장만 있다(5.C절). 세 시스템의 생성 LLM이 같지 않다면 표 V의 차이에는 검색 방식의 차이와 생성 모델의 차이가 섞인다(추측).
- MAPA가 평가된 질의가 몇 개인지 적혀 있지 않다. "shared queries"에서 검정했다고만 한다.
- 표 IV의 가교(bridging) 점수는 Enrichr-KG가 4.62로 GBOR-RAG의 4.43보다 높다. 본문의 "GBOR-RAG best balances compactness and integration"은 노드 수(36.8 대 470.9)와 묶어서 한 서술이다.
- 표 IV·VI의 내용 점수는 전부 LLM 판정이다. 판정자 보정 표본은 서브그래프 18개(질의 3개), 해석 12건(질의 6개)이고, 표 III의 차원별 상관(0.45~0.85)에는 신뢰구간이 없다. 해석 평가의 "Overall" 차원은 주석자 간 상관이 0.45로 사람–LLM 상관(0.74)보다 낮다.
- 표 VI에서 Clarity는 4.98 → 5.00, advanced의 Evidence anchoring은 4.98로 5점 척도의 상단에 붙어 있다. 이 차원들에서는 방법 간 차이를 더 볼 여지가 없다.
- naive와 advanced는 근거의 양이 다르다. 저장소 예시(GSE1297)의 근거 파일은 naive 3,353바이트, advanced 6,917바이트다. 표 VI의 향상 가운데 "문헌이라서"의 몫과 "근거가 길어져서"의 몫은 분리돼 있지 않다. advanced의 충실도(식 7)는 보고되지 않았다.
- 검색 파라미터(k=20, c_max=20, π0=0.2, c0=0.45)가 한 벌뿐이고, 고른 근거와 민감도가 없다. 평균 36.8노드라는 크기는 이 값들에 따라 달라질 것으로 보인다(추측).
- 정확도 비교(표 II)는 42개 질의 중 8개에서만 했다. 나머지 34개에 참조가 없는 이유는 본문에 없다.
- 속도 비교(그림 2)는 "그래프를 한 번 만든 뒤"의 질의 시간이고 그래프 구축 시간은 포함하지 않는다. 기존 ORA 쪽 시간을 어떤 구현·어떤 기계로 쟀는지 본문에 없다. 저장소로 보면 기존 ORA 쪽은 R 스크립트 산출물을 읽게 돼 있어, 구현 언어가 다른 두 프로그램의 비교일 가능성이 있다(추측. R 스크립트 자체는 저장소에 없어 확인하지 못했다).
- 생성은 temperature 0.2로 한 번씩 한 것으로 읽힌다. 같은 근거에서 생성문이 달라질 때 표 V·VI가 얼마나 흔들리는지는 알 수 없다.
- 질의가 모두 GEO2KEGG의 마이크로어레이 질병 데이터다. RNA-seq나 다른 종에서의 결과는 없다. PubMed 층은 사람 유전자로 한정했다(4.F절).
- 저장소 예시의 naive 해석 첫 단락을 보면 GO term 네 개가 유전자 ATP7A 하나만으로 이어져 있고 생성문이 이를 그대로 서술한다. 겹친 유전자가 하나뿐인 term이 서브그래프에 들어오는 경우를 걸러내는 장치는 본문에서 찾지 못했다(코드 `ORA_analysis.py`의 `compute_ora`에는 유전자 집합 크기 상한 500만 있고 겹친 유전자 수의 하한은 없다. 검색 단계 `pcst_retrieval.py`의 상금 계산과 그래프 구성 부분에도 그런 조건은 없었다).
- 7쪽 분량이고 독립된 한계 절은 없다. 한계 서술은 결론의 마지막 문장 하나와 5절 곳곳의 단서 문장이다.
