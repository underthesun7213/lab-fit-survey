# Graph Neural Network leveraging Higher-order Class Label Connectivity for Heterophilous Graphs

- 저자: Takuto Takahashi, Itsuki Nakayama, Takahiro Mitani, Ryosuke Kikuchi, Yuya Sasaki, Makoto Onizuka
- 학회: ECML PKDD 2025, pp. 474–491
- 링크: DOI https://doi.org/10.1007/978-3-032-05981-9_28 / arXiv https://arxiv.org/abs/2606.07475
- 코드: https://github.com/TakahashiTakutooo/GNN_LCC (라이선스 표기 없음)
- **읽은 범위: 전문.** arXiv HTML판 v1(https://arxiv.org/html/2606.07475, 2026-06-05 등록)의 1~7절과 부록 A, B를 텍스트로 읽었다.
  표 1~6의 수치는 직접 읽었다. **그림 1, 4, 5, 6은 이미지라 수치를 읽지 못했고**, 해당 부분은 본문 문장에 근거한다.
  Springer 게재판과 arXiv판의 차이는 확인하지 않았다. 논문이 언급하는 Supplementary Material은 보지 못했다.
  GitHub 저장소는 README 요약만 확인했고 코드 파일은 열어 보지 않았다.

## 요약

헤테로필리 방향 그래프에서 GCN 계열 GNN이 "클래스 라벨이 여러 홉에 걸쳐 어떻게 이어지는가(고차 클래스 라벨 연결성)"를 쓰지 못한다는 관찰에서 출발한다.
노드를 학습 라벨로 치환한 네 종류의 label walk(forward, backward, sibling, guardian)를 뽑고, word2vec skip-gram 식으로 노드별 label context embedding을 학습한 뒤,
노드 특징과 이어 붙여 MLP 분류기(LCC)를 만든다. LCC와 기존 GNN의 출력을 검증 손실의 역수로 가중 평균한다(GNN+LCC).
7개 헤테로필리 데이터셋 모두에서 최고 정확도가 GNN+LCC 중 하나에서 나왔다고 보고한다(표 3).

## 1. 무엇이 기여로 인정되는가

- 논문이 내세우는 기여 세 가지(1절): (1) 새 분류기 LCC, (2) 추가 학습 없이 임의의 GNN과 결합하는 방식, (3) SOTA 대비 정확도 향상.
- 실질적으로 기여로 통하는 것은 **"기존 방법이 쓰지 못한 신호를 짚고(그림 1의 Texas 예시), 그 신호를 쓰는 모듈을 붙였더니 벤치마크 정확도가 오른다"** 는 구조다. 이론적 보증이나 속도는 주장하지 않는다.
- 결합 방식이 "추가 학습 비용 없음"이라는 점(5절)과, 타입이 없는 그래프에도 적용된다는 점(메타패스 방법과의 차이, 2절)이 차별점으로 제시된다.
- 네 walk 유형이 상호 배타적이고 각기 다른 연결성을 잡는다는 설계 논리(표 1)가 방법의 새로움으로 서술된다. 특히 sibling/guardian walk를 "새 아이디어"로 강조한다(4.1절).

## 2. 실험 절의 구조

- **유형: 벤치마크 표 비교 + 구성요소 분석.** 네 개의 질문(Q1~Q4)으로 나눠 답한다(6절).
  - Q1: GNN+LCC가 기존 헤테로필리 GNN을 개선하는가 → 표 3(정확도 표), 표 4(결합 가중치)
  - Q2: label walk가 효과가 있는가 → 표 5(MLP 대 LCC)
  - Q3: 어떤 walk 유형이 중요한가 → 그림 4(유형별 단독 사용)
  - Q4: walk 길이의 영향 → 그림 5(길이 1, 2, 3)
- **데이터셋**(표 2): Cornell(183 노드), Texas(183), Wisconsin(251), Chameleon(2,277), Squirrel(5,201), Roman-Empire(22,662), Amazon-Ratings(24,492). 모두 방향 그래프, edge homophily 0.044~0.382.
- **베이스라인**: GCN, GAT, H2GCN, LINKX, GloGNN, 그리고 MLP(표 5). 관련 연구 절에서 소개한 CAGNN, ACM, LG-GNN은 표 3에 없다.
- **지표**: 테스트 정확도(%) ± 표준편차.
- **반복·편차**: PyG가 제공하는 5개 분할에 대해 평균(6.1절). 분할 비율은 48/32/20(앞 5개 데이터셋), 50/25/25(뒤 2개). 분할당 재시작 횟수는 적혀 있지 않다.
- **하이퍼파라미터**: 검증 세트로 그리드 서치. walk 길이 {1, 2, 3}, walk 수 {3, 5, 7}, 임베딩 차원 {8, 16, 32}, 온도 {0.01~0.09, 0.1~1.0}(6.1절, 부록 B. 본문 문장에는 "임베딩 차원" 표기가 빠져 있고 표 6에서 확인된다). 베이스라인 GNN의 튜닝 방법은 적혀 있지 않다.
- **민감도**: walk 길이에 대한 민감도(Q4), walk 유형별 기여(Q3)가 있다. 논문은 GNN+LCC가 단독 모델보다 못한 4/21 경우를 따로 떼어 결합 가중치로 설명한다(6.2절 "Analysis for exceptional cases").
- **없는 것**: 유의성 검정, 학습 라벨 비율을 바꾼 실험, 실행 시간·복잡도 분석, 호모필리 그래프나 무방향 그래프에서의 결과.

## 3. 재현하려면 실제로 손이 가는 작업

- (2026-12-25 갱신: 저장소의 `main.py`, `createLCE.py`, `requirements.txt`, `utils/arguments.py`, `datasets/directed_heterophilous_graphs.py`를 열어 보고 이 절의 "확인하지 못했다" 항목을 고쳤다. `model.py`와 `datasets/data_loading.py`는 일부만 봤다. 머리말의 "코드 파일은 열어 보지 않았다"는 1차 작성 시점 기준이다. 코드를 실행하지는 않았다.)
- **데이터**: 7개 모두 공개 벤치마크이고 PyG 분할을 쓴다고 한다. 저장소의 `datasets/` 폴더에는 데이터가 아니라 로더 코드가 있다. WebKB 3종과 Chameleon·Squirrel은 PyG의 `WebKB`, `WikipediaNetwork` 클래스로, Roman-Empire·Amazon-Ratings는 구글 드라이브 주소에서 `gdown`으로 받는다. 데이터셋 이름은 `cornell, texas, wisconsin, squirrel, chameleon, directed-roman-empire, directed-amazon-ratings`.
- **코드**: 공개. `main.py`, `createLCE.py`, `model.py`, `utils/`, `requirements.txt`. README에 표 6의 최적값을 그대로 넣은 실행 예(`--model h2gcn+lcc`, `--temperature 0.2` 등)가 있고 `--seed` 옵션이 있다(기본값 100, 실행 시작 때 한 번 고정). 지원 모델: gcn, gat, h2gcn, linkx, glognn, lcc, 세 가지 +lcc. 표 5의 MLP 단독은 선택지에 없다.
- **이미 제공되는 것**: 데이터셋별 최적 walk 파라미터와 온도(표 6). LCC 단독과 MLP는 구조가 단순해(2층 MLP 임베딩 + MLP 분류기) 코드 없이도 본문 4절과 Algorithm 1만으로 구현 가능한 수준으로 기술돼 있다.
- **코드에서 확인한 것**
  - `requirements.txt`에 버전 고정이 없다(torch, torch-geometric, torch-scatter, torch-sparse, torch-cluster 등 패키지 이름만 있음). `model.py`가 가져오는 `tqdm`은 목록에 없다.
  - 베이스라인과 LCC 분류기의 하이퍼파라미터는 `main.py`에 고정값으로 박혀 있다: 은닉 32, 2층, lr 0.01, weight decay 5e-4, 최대 1000 epoch, 검증 손실 기준 patience 30. 베이스라인을 튜닝하는 코드는 없다. GCN·GAT·H2GCN·GloGNN은 무방향으로 바꾼 엣지를, LINKX는 방향 엣지를 받는다.
  - label context embedding 학습은 300 epoch, Adam lr 0.01, 배치 2048, 음성 표본 2개다. forward·backward walk는 `torch_cluster`의 `random_walk`(p=100, q=0.01)로 뽑는다.
  - 5개 분할은 데이터에 딸린 분할 마스크의 0~4번 열이다. 표준편차는 `np.std`(ddof=0)다.
  - 임베딩 손실은 테스트 노드의 라벨만 가린다. 검증 노드의 라벨은 문맥으로 쓰인다. 본문 4.2절의 "학습 세트에 없으면 null"과 다르다.
- **직접 해야 하는 것**
  - 환경 구성: 버전이 고정돼 있지 않아 torch와 PyG 확장 패키지의 조합을 스스로 맞춰야 한다. sibling·guardian walk 함수에 `@torch.compile`이 붙어 있어 환경에 따라 꺼야 할 수 있다(동작 여부는 실행해 보지 않아 모른다).
  - 표 5의 MLP를 다시 얻으려면 MLP 단독 실행 경로를 보태야 한다.
  - 코드의 고정값이 논문 실험에 쓰인 설정과 같은지는 저장소만으로 알 수 없다.
- **계산 자원**: 논문에 실험 환경(GPU 등) 기재가 없다. Cornell/Texas/Wisconsin은 노드 200개 안팎이라 CPU로 충분할 규모다. Roman-Empire, Amazon-Ratings(2만 노드대)와 Squirrel(엣지 21만)에서 GloGNN·H2GCN이 노트북 CPU로 얼마나 걸리는지는 확인하지 못했다.

## 4. 재현하고 나면 손에 남는 기술

- 방향 그래프에서 부모/자식/형제(sibling)/보호자(guardian) 관계를 정의하고 유형별 walk를 추출하는 구현.
- 라벨 시퀀스에 skip-gram식 목적함수를 걸어 노드 임베딩을 학습하는 법(타깃 노드 one-hot → 문맥 라벨 예측, 미관측 라벨은 null 처리, 자기 자신 제외로 누수 방지 — 4.2절).
- 따로 학습한 두 모델을 검증 손실 기반 가중치(온도 조절 softmax, 식 10~12)로 결합하는 사후 앙상블.
- 헤테로필리 벤치마크(WebKB 3종, Wikipedia 2종, Roman-Empire, Amazon-Ratings)를 고정 분할로 돌리고 H2GCN/LINKX/GloGNN을 기준선으로 세우는 평가 절차.
- edge homophily(식 1)와 1차·2차 클래스 라벨 연결성 행렬(그림 1)을 계산해 그래프를 진단하는 법.

## 5. 한계와 미해결 문제

### 논문이 직접 밝힌 것

- 결합 가중치 조절에 개선 여지가 있다. 한쪽 모델의 가중치가 극단적으로 커지면 결합이 잘 작동하지 않는다(6.2절: Squirrel에서 H2GCN 0.916, Amazon-Ratings에서 LCC 0.925, Roman-Empire에서 LCC 0.881).
- 21개 조합 중 4개에서 GNN+LCC가 GNN 단독 또는 LCC 단독보다 낮다(6.2절, 표 3의 Δ).
- 임베딩 모델은 효과 확인이 목적이라 단순한 2층 MLP를 썼고, transformer 등으로의 확장은 향후 과제(4.2절).
- 최적 walk 길이와 가장 중요한 walk 유형이 데이터셋마다 달라서 검증 세트로 튜닝해야 한다(Q3, Q4).
- sibling walk는 그래프 이론의 walk 정의를 엄밀히 따르지 않는다(각주 1).

### 읽으면서 보인 것

- 작은 데이터셋에서는 개선 폭이 표준편차 안에 있다. 예: Cornell에서 H2GCN 74.05±4.3 → H2GCN+LCC 78.92±2.0, Wisconsin에서 GloGNN 85.1±2.3 → GloGNN+LCC 85.1±2.9(표 3). 분할 5개로 평균했고 검정은 없다.
- 표 5에서 LCC가 MLP보다 나은 폭이 WebKB 3종에서는 +0.54~+1.62로 표준편차(3~6)보다 작다. 10%p 이상의 이득은 Chameleon, Squirrel, Roman-Empire, Amazon-Ratings에서 나온다.
- "SOTA를 넘는다"는 주장의 비교 대상은 H2GCN(2020), LINKX(2021), GloGNN(2022)이다. 관련 연구 절에서 최근 방법으로 소개한 ACM, CAGNN, LG-GNN과 방향 그래프용 방법([12])은 표에 없다.
- Roman-Empire에서 LINKX+LCC의 +28.76, GloGNN+LCC의 +22.32는 LCC 단독(81.05)이 해당 GNN(52.35, 58.24)보다 훨씬 높아서 생긴 값이고, 결합 결과(81.11, 80.56)는 LCC 단독과 거의 같다(표 3). 이 경우 Δ는 결합의 효과가 아니라 LCC 단독의 효과다.
- 학습 라벨이 48~50%인 설정에서만 평가했다. label walk는 본문 서술로는 학습 라벨이 있는 노드만 문맥으로 쓰므로(4.1절. 공개 코드는 검증 노드 라벨도 문맥으로 쓴다 — 3절 참조), 라벨 비율이 낮을 때 임베딩이 얼마나 유지되는지는 알 수 없다.
- 검증 세트가 세 군데에 쓰인다: walk 하이퍼파라미터 선택, 결합 가중치 계산(식 8~9), 온도 선택. 표 4의 가중치는 온도에 따라 0.5 근처부터 0.9 이상까지 달라지는데, 온도 탐색 격자가 19개로 촘촘하다. 결합의 이득 중 온도 튜닝의 몫이 얼마인지는 분리돼 있지 않다.
- 베이스라인 GNN이 방향 그래프를 그대로 입력받았는지 무방향으로 바꿔 받았는지, 그리고 베이스라인을 어떻게 튜닝했는지가 본문에 없다.
- Chameleon·Squirrel은 원본 크기(2,277 / 5,201 노드)를 쓴다. 데이터 출처로 인용한 [15](Platonov et al., 2023)가 이 두 데이터셋의 문제를 지적한 논문으로 알려져 있으나, 이 논문은 그 점을 언급하지 않는다. ([15]의 내용은 이번 조사에서 원문으로 확인하지 않았다.)
- walk 추출과 임베딩 학습의 계산 비용, 큰 그래프에서의 확장성은 다루지 않는다. 가장 큰 그래프가 2.4만 노드다.
- forward/backward walk는 노드당 k개를 깊이 우선으로 뽑는데(Algorithm 1), 무작위 추출의 시드에 따른 결과 변동은 보고되지 않는다.
