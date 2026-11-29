**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 자율주행차 배터리 AI 공장

자율주행차에 들어가는 대용량 배터리(수십 Ah급 셀)를 다루는 연구실 해설 시리즈입니다. 공장마다 3D 모형이 있고, 같은 12칸 배치와 같은 캐릭터 자리(전신)를 씁니다. 연구실 스킬 ai-lab-explainer v1.14("낮의 연구실", 흰 배경)를 따릅니다.

- 사이트(올린 뒤): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/
- 글 · 안상선 ((주)M-Robo 대표) · 개인 소개 페이지: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| 파일 | 공장 | 내용 |
|---|---|---|
| `index.html` | 공장 목록 | 공장 6칸: ①·②·③ 가동, ④·⑤·⑥ 예비 부지 |
| `classifier.html` | ① 배터리 불량품 판정기 | 분류 모델 엔진부 제작 — 도감 엔진 9종, 정비 작업장 10곳 |
| `regression.html` | ② 배터리 수명 예측 장치 | 회귀 모델 엔진부 제작 — 회귀 엔진 9종, 잡음 바닥, 과대예측 비용 |
| `factory.html` | ③ 배터리 생산 공장 | 완전 자동화 10공정 3D 시뮬레이션과 최적화 실습 키트 |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 배터리 생산 공장 (`factory.html`)

셀을 만드는 완전 자동화 라인(믹싱 → 코팅 → 건조 → 압연 → 슬리팅 → 적층 → 조립·실링 → 전해액 주입 → 화성 → 에이징·검사·라벨)을 1시간 단위로 7일 돌립니다(`build/fsim.js`).

- **라벨**: 기계마다 잰 센서 값 18개가 셀 라벨에 기록됩니다. 라벨 CSV를 내려받아 ①·②의 학습 데이터로 이어 볼 수 있습니다.
- **증산 → 병목·불량**: 속도를 올리면 화성(최대 속도 1.05×)이 병목이 되어 앞에 재공품이 쌓이고, 불량률은 e^{2(속도−1)}배로 늡니다. 화성 설비를 늘리면 병목이 적층으로 옮겨 갑니다.
- **24시간 → 고열**: 쉬는 시간이 없으면 기계 온도가 오르고, 55 °C부터 불량이, 60 °C부터 센서 오기(치우침·멈춤·자리 바뀜)가 늡니다. 오기 라벨은 검사 유출도 늘립니다.
- **전기료**: 시간대 3단계 예시 요금(95·140·210원/kWh), 기본 부하 150 kW(드라이룸 등), 냉각·이중 검증 전력.
- **최적화**: 목표 함수 = 하루 이익(매출 − 재료 − 유출 − 전기 − 설비), 제약 = 라벨 오기율 3% 이하. 자동 최적화는 11,440가지 격자 탐색(상위 10개가 2% 안 — 평평한 꼭대기).
- **실습 키트**: 미션 K1 병목 찾기 · K2 병목 풀어 증산 · K3 24시간 열 관리 · K4 전기료 줄이기 · K5 종합 최적화(자동 최적값의 97%), 기록지 CSV, 교사용 메모.
- **대결**: 밤 16시간(초파리) vs 24시간·속도 1.1×·화성 +1(주판봇) → 냉각 1단이면 초파리(주판봇 라벨 오기율 14.8% 실격), 2단이면 주판봇 → **C 조건부**.
- 기본 설정(16시간 · 6시 시작 · 냉각 1단): 하루 양품 4,658셀, 불량률 2.95%, 라벨 오기율 2.48%, 하루 이익 약 797만 원. 자동 최적: 24시간 · 속도 1.0× · 냉각 2단, 하루 약 1,327만 원 (모두 설명용 예시값).

## ① 배터리 불량품 판정기 (`classifier.html`)


| 섹션 | 내용 |
|---|---|
| 엔진(모델) 조립 공장 3D 그림 | 12공정: P1~P4 데이터세트 → P5 머신러닝 도감관 · P6 신경망 도감관 → P7 엔진 장착 → P8 시운전 벤치 → P9 정비 ①~⑩ → P10 비교·선정 → P11 출고 → P12 2편 검증장(공사 중) |
| 공장 현황판 | 장착 엔진, 벤치 순위, 정비 작업장 10곳의 검사 램프 |
| 데이터세트 | 셀 1,000개 × 측정값 4개, 불량 약 20%, 훈련 600 · 검증 200 · 시험 200(2편까지 봉인) |
| 엔진 창고 | 머신러닝 도감 7종(로지스틱 회귀·결정 트리·랜덤 포레스트·그래디언트 부스팅·SVM·나이브 베이즈·k-최근접 이웃) + 신경망 도감 2종(DFF·오토인코더), CNN·LSTM은 보관 |
| 장착·시운전 | 엔진마다 손잡이 하나, 판정 경계 지도, 혼동 행렬 |
| 벤치 | 9종 같은 조건 비교(검증 F1 · 훈련 F1 · 저장 값) |
| 정비 ①~⑩ | 카드 01~10 = 부품 창고 · 뉴런 조립대 · 설계도실 · 계량실 · 첫 시동 · 원인 추적실 · 조정대 · 길들이기 라인 · 개조 공정 · 출고 검사실 |
| 대결 | 로지스틱 회귀(5개) vs DFF(49개), 훈련·검증을 10번 나눠 평균 F1과 이긴 횟수로 판정 → **R 주판봇 승** |
| 출고 | 엔진 선정, 2편 예고 |
| 지식 색인 · 꾸러미 | `#kg`, `#export` (노드 99 · 관계 150 · 문헌 17) |

기본 설정 벤치(시드 고정, `node code/check_numbers.js`로 재현) — 검증 F1: DFF 0.894 · SVM 0.828 · k-최근접 0.784 · 로지스틱 0.782 · 부스팅 0.771 · 랜덤 포레스트 0.711 · 나이브 베이즈 0.667 · 결정 트리 0.636 · 오토인코더 0.581.

엔진 9종은 외부 라이브러리 없이 이 저장소(`build/engines.js`)에서 직접 구현한 단순판입니다. 예컨대 부스팅은 XGBoost 자체가 아니라 같은 원리의 작은 구현입니다.

## 자매편: 배터리 수명 예측 장치 ① 엔진부 (`regression.html`)

같은 셀 1,000개로 **수명(충·방전 횟수)**을 맞히는 예측 장치를 만듭니다. 섹션 순서는 판정기 편과 같고, 두 페이지는 서로 링크됩니다.

| 섹션 | 회귀 편에서 바뀐 점 |
|---|---|
| 데이터세트 | 수명 평균 1,078회 · 표준편차 92회(훈련), 수명도 표준화해 배우고 성적은 회로 되돌려 잼 |
| 엔진 창고 | 머신러닝 도감 8종(선형 회귀·릿지·라쏘·회귀 트리·랜덤 포레스트·그래디언트 부스팅·k-최근접 이웃·가우시안 프로세스) + DFF(출력 항등) |
| 장착·시운전 | 예측 지형 지도, 실제–예측 그림, 허용 오차 슬라이더와 과대예측(길게 틀린 셀) 개수 |
| 벤치 | 검증 평균 오차(MAE, 낮을수록 좋음) · R² · 5번 나눈 평균 ± 편차 |
| 정비 ①②⑤⑧⑨⑩ | ① 출력 부호 검사(카드 01 값은 4칸 모두 틀림) · ② 카드 02의 z = −1.8은 수명 점수로는 맞음 · ⑤ 제곱 손실과 평균 기준선 · ⑧ 손실 + 검증 MAE + 실제–예측 · ⑨ 공장 B 60셀 미세조정 · ⑩ 용량 실험(MAE) |
| 대결 | 릿지(5개) vs 그래디언트 부스팅(100그루), 정답 셀 40개·600개 × 10번 나누기 → **C 조건부** (40개: 릿지 41.3 vs 47.2회, 부스팅 0/10 · 600개: 38.0 vs 29.0회, 부스팅 10/10) |
| 장착 (감사 반영) | 비대칭 비용 슬라이더(과대 1회 = 과소 k회)와 최소 비용 여유분, 가우시안 프로세스 95% 예측 구간 |
| 잡음 바닥 | 수명 공식 잡음(표준편차 30회) → 평균 오차 바닥 ≈ 23.9회, 데이터세트·벤치에 표시 |
| 지식 색인 · 꾸러미 | 노드 103 · 관계 161 · 문헌 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5번 나눈 평균 검증 오차(회): DFF 26.1±0.9 · 가우시안 프로세스 27.0±1.8 · 부스팅 28.8±1.8 · 랜덤 포레스트 33.0±1.6 · k-최근접 33.8±1.7 · 선형 38.0±1.6 · 릿지 38.2±1.7 · 라쏘 38.7±1.9 · 회귀 트리 48.0±3.1. 1·2위 차이(0.9회)는 흔들림보다 작아 "비슷하게 좋다"로 읽습니다. 정비 수치: ⑧ 검증 MAE 23.2회(에포크 90) · ⑨ 그대로 157.1 / 처음부터 42.7 / 전체 27.8 / 어댑터 25.9회 · ⑩ 시드 3개 평균 검증 MAE 최저는 은닉 2개(31.4회, 2위 은닉 4개 32.7회와 차이는 흔들림 안), 은닉 32개는 훈련 10.0 / 검증 39.3회.

## 데이터
배터리 셀 1,000개(공장 A)와 400개(공장 B)는 시드로 만든 **설명용 모형**이며 실제 측정값이 아닙니다(`build/bm.js`).

## 다시 만들기
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html(본문) · page.style.html · page.js(페이지 스크립트) · bm.js(데이터·신경망) · engines.js(분류 엔진 9종) · engines_reg.js(회귀 엔진 9종) · reg.src.html · reg.js · common.css/common.js(공용 모듈) · kgx.js(지식 색인·꾸러미) · sprites96.js(캐릭터 팩 38장).

## 그림
표지 `cover_01`(판정기)·`cover_01r`(예측 장치)·`cover_03`(생산 공장)은 **생성 대기**. 지시문 `COVER_03_battery_production_factory.md` 포함. 지시문 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, 명세 `IMG_01_battery_model_factory.md`, 현황 `cover_manifest.json`.

## 출처
eeanimation 「AI Parameters」 카드 10장(사용자 제공), 안상선 「머신러닝 모델 도감」·「신경망 도감」, Rumelhart 외 1986, Kingma·Ba 2015, Goodfellow 외 2016, Hu 외 2022, Ba 외 2016, Zhang·Sennrich 2019, Vaswani 외 2017, Rajbhandari 외 2020, Ouyang 외 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson 외 2019, (회귀 편) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (생산 공장) Kwade 외 2018, Goldratt·Cox 1984, Little 1961, Ahmed 외 2016. 자세한 표는 페이지 바닥글.

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

## 시제품 테스트 랩실 (`testlab.html`)

공장 목록 바로 아래의 랩실입니다. 첫 시제품은 **생선 통조림 분류 장비**(7어종 다중 분류).

- 시료: Fish Market 10배 증강 파일(`build/fish_market_10x.csv`, 1,580마리). 늘린 1,422마리로만 장비를 만들고, 원본 158마리는 봉인해 실제 테스트에 씀
- 장비 34대: 로지스틱 회귀 · KNN · SVC(linear · rbf) × 설정값 × 입력 4개/6개, 5겹 교차검증(랩 점수)
- 3D 시험 라인 12칸(다른 공장과 같은 배치·캐릭터 자리), 판정 확신도 3D 지형(optimization_3d_map의 Surf3D)
- 주요 수치: 랩 점수 1등 SVC linear C=100 입력 4개 — 교차검증 99.2%, 실제 테스트 89.9%. 대결(1차 시험 엿보고 고르기 vs 랩 점수로 고르기, 반 나누기 20번): 2차 검수 평균 90.3% vs 90.5%, 보고 점수 부풀림 3.2%p vs 8.7%p
- 다시 만들기: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

공장 목록 맨 아래에는 이웃 사이트 [옆에 있는 시멘트 공장](https://adminmrobo.github.io/smart_factory_world/cement/)(스마트 팩토리 World) 카드가 있습니다.

## ④ 태양광 패널 셀 생산 공장 (`solar.html`)

6시그마를 목표로 하는 태양광 셀 공장. 원재료 수입처(가상 공급사 A·B·C)·공장(1·2)·생산 방식(2·3교대)·생산 시기(계절)·생산량(가동률 70·85·100%)에 따라 셀 효율 분포가 달라지고, 그래서 불량 판정 문턱도 달라져야 함을 보여 줍니다.

- 품질 특성: 광열화(LID) 뒤 효율 ≥ 22.40% (설명용 규격). 출하 검사는 광열화 전 효율과 EL 크랙만 잼
- 분포: 효율 정규(시간대 24개 혼합), 크랙 포아송, 표본 불량 이항, 작은 표본 평균 t — [확률분포 딕셔너리](https://adminmrobo.github.io/probability_distribution_dictionary/) 링크
- AI 간이 판정기(HTML): v1 = 기준 조건(A·2공장·3교대·봄·85%) 광열화 시험 500개로 학습한 회귀 + 문턱 22.75%, v2 = 조건 인식(부분 풀링)
- 주요 수치: 기준 조건 공정 5.94σ, 최악 조건(C·1공장·2교대·여름·100%) 3.21σ, v1을 그대로 쓸 때 최악 유출 약 4.3만 DPMO
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- 다시 만들기: `python3 build/kg_solar.py && node build/build.js` (계산 모듈 `build/solar_sim.js`)

## ⑤ 배터리 열폭주 실험 랩 (`blast.html`) — 증설

소방 당국의 압착 실험 뉴스 사례(MBC, 2026-11-16: 1,300 kg으로 누르자 충전율 100%만 화염, 70%는 연기, 50·30%는 변화 없음)를 출발점으로 삼은 3D 방폭 실험 랩. 뉴스 문장은 옮기지 않고 실험 조건·결과만 사례로 씁니다.

- **3D 방폭 시험실**: 컨베이어 칸이 아니라 방 하나에서 진행. 가운데 유리 방폭 챔버 안 유압 프레스(E4)가 앤빌(E3) 위 셀을 누르고, 식구들은 관제실 방폭 유리(E11) 뒤에서 지켜봄(장비 E1~E12). 화염 단계면 부풂 → 가스 분출 → **폭발**(섬광·불덩이·챔버 벽에 튕기는 파편·충격파·유리 금) → 분출 화염 → 질식·냉각 소화 → 배기. "폭발 시연" 버튼(기록에 넣지 않음), 느린 화면, 시점 4개
- **CSV · Colab** (`#colab`): 내 실험 기록·뉴스 4점 CSV 내려받기, 예시 데이터 `data/blast_trials_300.csv`(시드 2026, `node code/make_blast_data.js`), 열 설명 `data/blast_trials_dictionary.md`, 노트북 `notebooks/blast_thermal_runaway_logistic.ipynb`([Colab에서 열기](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — 완전 분리 · 순서형 로지스틱(statsmodels) · L2 로지스틱 교차검증 · 충전율 기준 표. 노트북 원본 `.py`에서 `python3 code/make_notebook.py`로 만들고 실행 결과까지 담음
- 모델: 비례 오즈 로지스틱(없음<연기<화염). 입력 = 충전율, 압력(650·1,300·2,000 kg), 형태(원통·각형), 주변 온도. 참 모형은 뉴스 방향에 맞춘 **가정**(80% 화염 약 24%)
- 함정: 뉴스 점 4개는 완전 분리 → 규제 없이 맞추면 기울기가 끝없이 커짐(1→6.6). L2 규제·경계 근처 반복 실험으로 해결
- 대결: 주판봇(뉴스 4점, 규제 없음) vs 초파리(실험 60회 + 약한 규제), 새 실험 300회 로그 손실 0.81 vs 0.44 → F
- 충전율 기준 표: 30·50·80·100% × 강한 충격 비율 × 하루 10만 개 예상 화염 건수
- 다시 만들기: `python3 build/kg_blast.py && node build/build.js` (계산 모듈 `build/blast_sim.js`)
- 공장 목록: ⑤ 자리에 가동, 증설 부지 ⑦ 추가, 이벤트 "열폭주 경보" 추가. 표지 `cover_06` 반영(프롬프트 `COVER_PROMPT_06.md`)

## 이 사이트에 대하여

제조업 AI 강의에 사용한 커리큘럼을 바탕으로, 그 가운데 "프로그램"·"데이터 분석"·"모델 분석"에 쓰인 내용을 쉬운 이해와 시연을 위해 공장 모형으로 다시 구성한 페이지입니다. 제작: 안상선. 첫 페이지(`index.html`)에 커리큘럼 갈래와 페이지의 대응표가 있습니다.

표지 그림 지시문: `COVER_PROMPTS_00_04_05.md`(첫 페이지·랩실·④), 기존 `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## 공장 이벤트 (조건부)

과부하·고열·불량 대량 발생 같은 이벤트 알림은 **첫 페이지에서는 뜨지 않습니다.** 그 공장 페이지에 들어가서, 사용자가 조작해 **조건이 거짓→참으로 바뀌는 순간** 한 번 뜹니다(`build/fac_events.js`, 데이터 `build/hub_events_data.js`). 각 공장 페이지 아래에 "이 공장의 이벤트"(조건·발생 시각·다시 보기), 첫 페이지에는 전체 안내표가 있습니다.

| 이벤트 | 공장 | 조건 |
|---|---|---|
| 과부하 경보 | ③ | 7일 끝 재공품 > 1,500셀 |
| 고열 경보 | ③ | 최고 기계 온도 > 60 °C |
| 전기료 피크 | ③ | 하루 전기료 > 기본 설정 × 1.1 |
| 불량품 대량 발생 | ④ | 고른 조건 공정 시그마 < 3.5σ |
| 신규 수입처 | ④ | 수입처 C 선택 |
| 교대 인계 | ④ | 3D 시계가 인계 시각(3교대 06·14·22시, 2교대 08·20시) 통과 |
| 랩 점수의 배신 | 랩실 | 158마리 검수 끝, 랩 점수보다 5%p 넘게 낮음 |
| 시운전 QC 불합격 | ① | 시운전 검증 F1 < 0.80 또는 정비 작업장 불합격 |
| 열폭주 경보 | ⑤ | 압착한 셀이 화염 단계 → 폭발 장면 뒤 |

## 첫 페이지 3D 그림

공장 카드의 그림 `img/fac3d_*.webp`는 각 공장 페이지의 3D 모형을 헤드리스 브라우저로 찍은 것입니다: `python3 code/capture_3d.py` (빌드 뒤 실행).

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- 대결(여름 분기 18칸): 라벨 60개 → 무승부(26.8억 vs 27.0억, 부분 풀링 24.7억), 600개 → 조건별 승(11.7억 vs 26.2억) → C 조건부
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).

---

<a id="en"></a>

# Autonomous Vehicle Battery AI Factory

This is a lab-commentary series on large-capacity batteries (tens of Ah cells) for self-driving cars. Each factory has a 3D model using the same 12-bay layout and the same character slots (full body). It follows the lab skill ai-lab-explainer v1.14 ("Daytime lab", white background).

- Site (after publishing): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html
- Writer · Ahn Sangsun (CEO, M-Robo Inc.) · Personal page: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Files | Plant | Content |
|---|---|---|
| `index.html` | Factory list | Factory 6 bays: ①·②·③ running, ④·⑤·⑥ reserved sites |
| `classifier.html` | ① Battery defect classifier | Building the classifier engine — 9 catalog engines, 10 repair stations |
| `regression.html` | ② Battery life prediction device | Building the regression model engine — 9 regression engines, noise floor, over-prediction cost |
| `factory.html` | ③ Battery production factory | Fully automated 10-process 3D simulation and optimization practice kit |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first visit a Korean page and your browser language is supported, it moves you to that language version. If you open a translated address, it stays there.
- Add `?lang=en` to the end of the address to open it directly in that language.
- Language files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Battery production factory (`factory.html`)

Runs a fully automated cell-making line (mixing → coating → drying → rolling → slitting → stacking → assembly and sealing → electrolyte injection → formation → aging, inspection, labeling) for 7 days in 1-hour steps (`build/fsim.js`).

- **Labels**: 18 sensor readings from each machine are recorded on the cell label. You can download the label CSV and use it as training data for ① and ②.
- **Speed-up → bottleneck and defects**: raising speed makes formation (max speed 1.05×) the bottleneck, so work-in-progress piles up in front of it, and the defect rate rises by e^{2(speed−1)}. Adding formation equipment moves the bottleneck to stacking.
- **24 hours → high heat**: without rest, machine temperature rises; defects grow from 55 °C and sensor misreadings (drift, stalls, misplacement) grow from 60 °C. Misread labels also increase leakage at inspection.
- **Electricity bill**: example three-tier time pricing (95·140·210 KRW/kWh), base load 150 kW (dry room, etc.), cooling and double-check power.
- **Optimization**: objective = daily profit (revenue − material − leakage − electricity − equipment), constraint = label error rate 3% or less. Automatic optimization is a grid search over 11,440 cases (top 10 within 2% — a flat peak).
- **Practice kit**: mission K1 find the bottleneck · K2 relieve the bottleneck and raise output · K3 manage heat over 24 hours · K4 reduce electricity cost · K5 overall optimization (97% of the automatic optimum), record sheet CSV, teacher notes.
- **Showdown**: 16-hour night (Fruit Fly) vs 24 hours, speed 1.1×, formation +1 (AbaBot) → with one cooling stage the Fruit Fly wins (AbaBot disqualified at 14.8% label misread rate), with two stages AbaBot wins → **C conditional**.
- Default settings (16 hours · start at 6:00 · cooling level 1): daily good output 4,658 cells, defect rate 2.95%, label error rate 2.48%, daily profit about 7.97 million KRW. Automatic optimum: 24 hours · speed 1.0× · cooling level 2, about 13.27 million KRW per day (all illustrative example values).

## ① Battery defect classifier (`classifier.html`)


| Section | Content |
|---|---|
| 3D picture of the engine (model) assembly factory | 12 processes: P1~P4 datasets → P5 machine-learning catalog · P6 neural-network catalog → P7 engine installation → P8 test bench → P9 repair ①~⑩ → P10 comparison and selection → P11 shipping → P12 part-2 verification site (under construction) |
| Factory status board | Installed engines, bench ranking, inspection lamps at 10 repair stations |
| Dataset | 1,000 cells × 4 measurements, about 20% defects, train 600 · validation 200 · test 200 (sealed until Part 2) |
| Engine storage | 7 machine-learning catalog (logistic regression · decision tree · random forest · gradient boosting · SVM · naive Bayes · k-nearest neighbors) + 2 neural-network catalog (DFF · autoencoder), CNN and LSTM kept in storage |
| Installation and test run | One handle per engine, decision boundary map, confusion matrix |
| Bench | Compare the 9 kinds under the same conditions (validation F1 · training F1 · saved value) |
| Repair ①~⑩ | Cards 01~10 = parts store · neuron assembly bench · design room · weighing room · first start · root-cause room · tuning bench · break-in line · modification process · shipping inspection room |
| Showdown | Logistic regression (5) vs DFF (49): split training and validation 10 times, judge by average F1 and wins → **R AbaBot wins** |
| Shipping | Engine selection, preview of part 2 |
| Knowledge index · bundle | `#kg`, `#export` (99 nodes · 150 relations · 17 references) |

Default benchmark (fixed seed; reproduce with `node code/check_numbers.js`) — validation F1: DFF 0.894 · SVM 0.828 · k-nearest neighbors 0.784 · logistic regression 0.782 · boosting 0.771 · random forest 0.711 · naive Bayes 0.667 · decision tree 0.636 · autoencoder 0.581.

The 9 engines are simplified versions implemented directly in this repository (`build/engines.js`) without external libraries. For example, the boosting here is a small implementation of the same principle, not XGBoost itself.

## Companion piece: Battery Life Prediction Device ① Engine (`regression.html`)

We build a predictor that estimates **cycle life (charge/discharge count)** from the same 1,000 cells. The section order matches the classifier part, and the two pages link to each other.

| Section | What changed from the regression piece |
|---|---|
| Dataset | Average cycle life 1,078 · standard deviation 92 (training); life is also standardized for learning and converted back for the score |
| Engine storage | Machine learning catalog of 8 models (linear regression · ridge · lasso · regression tree · random forest · gradient boosting · k-nearest neighbors · Gaussian process) + DFF (identity output) |
| Installation and test run | Prediction landscape map, actual-vs-predicted plot, tolerance slider, and count of over-predictions (cells with large errors) |
| Bench | Validation mean error (MAE, lower is better) · R² · mean ± spread over 5 splits |
| Fixes ①②⑤⑧⑨⑩ | ① Output sign check (card 01's values were wrong in all 4 cells) · ② z = −1.8 in card 02 is correct for a lifespan score · ⑤ Squared loss and mean baseline · ⑧ Loss + validation MAE + actual-vs-predicted · ⑨ Fine-tuning on 60 cells from Factory B · ⑩ Capacity experiment (MAE) |
| Showdown | Ridge (5 features) vs gradient boosting (100 trees), 40-cell and 600-cell correct-answer sets × 10 splits → **C conditional** (40 cells: ridge 41.3 vs 47.2 cycles, boosting 0/10 · 600 cells: 38.0 vs 29.0 cycles, boosting 10/10) |
| Mounted (audit reflected) | Asymmetric cost slider (1 over-prediction = k under-predictions), minimum cost margin, and Gaussian process 95% prediction intervals |
| Noise floor | Lifespan formula noise (standard deviation 30 cycles) → mean error floor ≈ 23.9 cycles, shown in the dataset and benchmark |
| Knowledge index · bundle | 103 nodes · 161 relations · 19 references (`build/kg_reg.json`, `refs_reg.json`, `meta_reg.json`) |

Mean validation error over 5 splits (cycles): DFF 26.1±0.9 · Gaussian process 27.0±1.8 · boosting 28.8±1.8 · random forest 33.0±1.6 · k-nearest neighbors 33.8±1.7 · linear 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regression tree 48.0±3.1. The gap between 1st and 2nd (0.9 cycles) is smaller than the fluctuation, so we read it as "similarly good." Fix figures: ⑧ validation MAE 23.2 cycles (epoch 90) · ⑨ as-is 157.1 / from scratch 42.7 / full 27.8 / adapter 25.9 cycles · ⑩ lowest mean validation MAE over 3 seeds is 2 hidden units (31.4 cycles; the difference from 4 hidden units at 32.7 is within fluctuation); 32 hidden units gives training 10.0 / validation 39.3 cycles.

## Data
The 1,000 battery cells (factory A) and 400 (factory B) are **illustrative models** built from seeds and are not real measurements (`build/bm.js`).

## Rebuild
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (body) · page.style.html · page.js (page script) · bm.js (data · neural network) · engines.js (9 classification engines) · engines_reg.js (9 regression engines) · reg.src.html · reg.js · common.css/common.js (shared modules) · kgx.js (knowledge index · bundle) · sprites96.js (38-image character pack).

## Figure
Covers `cover_01` (classifier), `cover_01r` (prediction device), and `cover_03` (production factory) are **pending generation**. Includes the instruction `COVER_03_battery_production_factory.md`. Instructions `COVER_01_battery_model_factory.md` and `COVER_01r_battery_life_regressor.md`, spec `IMG_01_battery_model_factory.md`, status `cover_manifest.json`.

## Sources
eeanimation "AI Parameters" cards ×10 (provided by user), Ahn Sangsun's "Machine Learning Model Catalog" and "Neural Network Catalog," Rumelhart et al. 1986, Kingma & Ba 2015, Goodfellow et al. 2016, Hu et al. 2022, Ba et al. 2016, Zhang & Sennrich 2019, Vaswani et al. 2017, Rajbhandari et al. 2020, Ouyang et al. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes & Vapnik 1995, Severson et al. 2019, (regression piece) Hoerl & Kennard 1970, Tibshirani 1996, Rasmussen & Williams 2006. (Production factory) Kwade et al. 2018, Goldratt & Cox 1984, Little 1961, Ahmed et al. 2016. See the footer for the full table.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

## Prototype Test Lab (`testlab.html`)

The lab directly below the factory list. The first prototype is a **canned fish sorting machine** (multi-class classification of 7 species).

- Sample: Fish Market 10× augmented file (`build/fish_market_10x.csv`, 1,580 fish). The device is built only from the 1,422 augmented fish; the 158 originals are sealed and used for the real test.
- 34 machines: logistic regression · KNN · SVC (linear · rbf) × settings × 4/6 inputs, 5-fold cross-validation (lab score)
- 3D test line with 12 slots (same layout and character positions as the other factories), and a 3D confidence map of judgments (Surf3D from optimization_3d_map)
- Key figures: lab score winner SVC linear C=100 with 4 inputs — cross-validation 99.2%, real test 89.9%. Showdown (choosing after peeking at the first test vs choosing by lab score, 20 splits): second-round inspection mean 90.3% vs 90.5%, reported-score inflation 3.2%p vs 8.7%p
- Rebuild: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

At the very bottom of the factory list is a card for a neighboring site, [the cement factory next door](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Solar Panel Cell Production Factory (`solar.html`)

A solar cell factory aiming for Six Sigma. It shows that the cell efficiency distribution changes with raw material supplier (fictional suppliers A·B·C), factory (1·2), shift pattern (2 or 3 shifts), production season, and output level (utilization 70·85·100%), so the defect threshold must also change.

- Quality characteristic: efficiency ≥ 22.40% after light-induced degradation (LID) (illustrative spec). Shipping inspection uses only pre-LID efficiency and EL cracks.
- Distributions: efficiency normal (24 mixed time slots), cracks Poisson, sample defects binomial, small-sample mean t — link to the [probability distribution dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Simple AI judge (HTML): v1 = regression trained on 500 LID tests under reference conditions (A · factory 2 · 3 shifts · spring · 85%) + threshold 22.75%; v2 = condition-aware (partial pooling)
- Key figures: process sigma under reference conditions 5.94σ, worst condition (C · factory 1 · 2 shifts · summer · 100%) 3.21σ, worst-case leakage of about 43,000 DPMO when using v1 as is
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Rebuild: `python3 build/kg_solar.py && node build/build.js` (computation module `build/solar_sim.js`)

## ⑤ Battery Thermal Runaway Test Lab (`blast.html`) — expanded

A 3D explosion test lab, using as its starting point a news case of a fire department crush test (MBC, 2026-11-16: pressing with 1,300 kg, only 100% charge caught fire, 70% produced smoke, 50% and 30% showed no change). The news sentences are not reproduced; only the test conditions and results are used as cases.

- **3D explosion test room**: the process takes place in one room, not on a conveyor. Inside the central glass explosion-proof chamber, a hydraulic press (E4) presses a cell on the anvil (E3), while the family watches from behind the control room's explosion-proof glass (E11) (equipment E1–E12). At the flame stage: swelling → gas venting → **explosion** (flash, fireball, fragments bouncing off the chamber walls, shock wave, cracked glass) → venting flame → smothering and cooling suppression → exhaust. A "demo explosion" button (not recorded), slow motion, 4 viewpoints.
- **CSV · Colab** (`#colab`): download your experiment records and the 4 news points as CSV; example data `data/blast_trials_300.csv` (seed 2026, `node code/make_blast_data.js`); column dictionary `data/blast_trials_dictionary.md`; notebook `notebooks/blast_thermal_runaway_logistic.ipynb` ([open in Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — complete separation · ordinal logistic (statsmodels) · L2 logistic cross-validation · charge-level reference table. The notebook is generated from the source `.py` via `python3 code/make_notebook.py` and includes the execution results.
- Model: proportional odds logistic (none < smoke < flame). Inputs = charge level, pressure (650 · 1,300 · 2,000 kg), shape (cylindrical · prismatic), ambient temperature. The true model is an **assumption** aligned with the news direction (80% flame ≈ 24%).
- Pitfall: the 4 news points are completely separated → fitting without regularization makes the slope grow without bound (1 → 6.6). Solved with L2 regularization and repeated experiments near the boundary.
- Showdown: AbaBot (4 news points, no regularization) vs Fruit Fly Researcher (60 experiments + weak regularization), log loss on 300 new experiments 0.81 vs 0.44 → F
- Charge-level reference table: 30 · 50 · 80 · 100% × strong-impact ratio × expected flame incidents per 100,000 units per day
- Rebuild: `python3 build/kg_blast.py && node build/build.js` (computation module `build/blast_sim.js`)
- Factory list: operating status added at ⑤, expansion site ⑦ added, "thermal runaway alert" event added. Cover `cover_06` reflected (prompt `COVER_PROMPT_06.md`).

## About this site

Based on the curriculum used in the manufacturing AI course, this page reorganizes the parts covering "programming," "data analysis," and "model analysis" into factory models for easier understanding and demonstration. Created by Ahn Sangsun. The first page (`index.html`) has a table mapping the curriculum tracks to the pages.

Cover illustration instructions: `COVER_PROMPTS_00_04_05.md` (first page, lab, ④), existing `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Factory events (conditional)

Event alerts such as overload, high temperature, and mass defect production **do not appear on the first page.** They appear once, when you enter that factory's page and your manipulation changes a condition from false to true (`build/fac_events.js`, data `build/hub_events_data.js`). Each factory page has an "events for this factory" section below (condition, time of occurrence, replay), and the first page has a full table of notices.

| Event | Plant | Condition |
|---|---|---|
| Overload alert | ③ | In-process work > 1,500 cells at end of day 7 |
| High temperature alert | ③ | Maximum machine temperature > 60 °C |
| Electricity cost peak | ③ | Daily electricity cost > default settings × 1.1 |
| Mass defect production | ④ | Process sigma under selected conditions < 3.5σ |
| New supplier | ④ | Supplier C selected |
| Shift handover | ④ | 3D clock passes the handover time (3 shifts 06·14·22h, 2 shifts 08·20h) |
| Betrayal by the lab score | Lab | 158-fish inspection finished, more than 5%p below the lab score |
| Commissioning QC failed | ① | Commissioning validation F1 < 0.80 or maintenance workshop failed |
| Thermal runaway alert | ⑤ | Pressed cell reaches the flame stage → after the explosion scene |

## First page 3D illustration

The factory card images `img/fac3d_*.webp` are captured from each factory page's 3D model using a headless browser: `python3 code/capture_3d.py` (run after the build).

---

<a id="zh"></a>

# 自动驾驶汽车电池 AI 工厂

这是讲解自动驾驶汽车所用大容量电池（数十Ah级电芯）的实验室系列。每座工厂都有3D模型，使用相同的12格布局与相同的人物位置（全身）。遵循实验室技能 ai-lab-explainer v1.14（"白天的实验室"，白底）。

- 网站（上线后）：https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html
- 文 · 安相先（M-Robo 公司 CEO）· 个人介绍页：[www.ahnboat.xyz](https://www.ahnboat.xyz)

| 文件 | 工厂 | 内容 |
|---|---|---|
| `index.html` | 工厂目录 | 工厂6格：①·②·③ 运行中，④·⑤·⑥ 备用用地 |
| `classifier.html` | ① 电池次品判定机 | 分类模型引擎部制造 — 图鉴引擎9种，维修工位10处 |
| `regression.html` | ② 电池寿命预测装置 | 回归模型引擎部制造 — 回归引擎9种，噪声底线，过度预测成本 |
| `factory.html` | ③ 电池生产工厂 | 全自动10道工序3D模拟与优化实习套件 |

## 语言

本系列可以用韩文原版与6种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，会切换到该语言版本。若以译文版网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ 电池生产工厂（`factory.html`）

从制造电芯的全自动生产线（混料 → 涂布 → 干燥 → 压延 → 分切 → 叠片 → 组装·封口 → 电解液注入 → 化成 → 老化·检验·贴标）每1小时为一步，运行7天（`build/fsim.js`）。

- **标签**：各设备测得的18个传感器值会记录在电芯标签上。可下载标签CSV，并用于①·②的学习数据。
- **增产 → 瓶颈·次品**：提高速度后，化成（最高速度1.05×）成为瓶颈，前方在制品堆积，次品率按e^{2(速度−1)}倍上升。增加化成设备后，瓶颈转移到叠片。
- **24小时 → 高温**：没有休息时间，设备温度上升，55 °C起次品增加，60 °C起传感器误读（偏移·停止·位置错乱）增加。误读标签也会增加检验漏出。
- **电费**：分时段3级示例电价（95·140·210韩元/kWh），基础负荷150 kW（干燥室等），冷却与双重验证电力。
- **优化**：目标函数 = 日利润（销售 − 材料 − 泄漏 − 电费 − 设备），约束 = 标签错误率3%以下。自动优化为11,440种网格搜索（前10个在2%以内——平坦的顶部）。
- **实习套件**：任务 K1 找瓶颈 · K2 解除瓶颈以增产 · K3 24小时热管理 · K4 降低电费 · K5 综合优化（自动最优值的97%），记录表CSV，教师用备注。
- **对决**：夜间16小时（果蝇） vs 24小时·速度1.1×·化成+1（算盘宝） → 冷却1级时果蝇胜（算盘宝标签误读率14.8%被取消资格），2级时算盘宝胜 → **C 有条件**。
- 默认设定（16小时 · 6点开始 · 冷却1级）：每日良品4,658个，次品率2.95%，标签误读率2.48%，每日利润约797万韩元。自动最优：24小时 · 速度1.0× · 冷却2级，每日约1,327万韩元（均为说明用示例值）。

## ① 电池次品判定器（`classifier.html`）


| 区块 | 内容 |
|---|---|
| 引擎（模型）组装工厂3D示意图 | 12道工序：P1~P4 数据集 → P5 机器学习图鉴官 · P6 神经网络图鉴官 → P7 装引擎 → P8 试运行台 → P9 维修 ①~⑩ → P10 比较·选定 → P11 出库 → P12 第2篇验证场（施工中） |
| 工厂状态板 | 装载的引擎、台架排名、维修工位10处的检验灯 |
| 数据集 | 电芯1,000个 × 测量值4个，次品约20%，训练600 · 验证200 · 测试200（至第2篇封存） |
| 引擎仓库 | 机器学习图鉴7种（逻辑回归·决策树·随机森林·梯度提升·SVM·朴素贝叶斯·k近邻）+ 神经网络图鉴2种（DFF·自编码器），CNN·LSTM 保管中 |
| 装载·试运行 | 每个引擎一个把手，判定边界图，混淆矩阵 |
| 台架 | 9种在相同条件下比较（验证F1 · 训练F1 · 保存值） |
| 维修 ①~⑩ | 卡片 01~10 = 零件仓库 · 神经元组装台 · 设计图室 · 计量室 · 首次启动 · 原因追踪室 · 调校台 · 磨合生产线 · 改造工序 · 出库检验室 |
| 对决 | 逻辑回归（5个）vs DFF（49个），训练·验证分10次，按平均F1与获胜次数判定 → **R 算盘宝胜** |
| 出库 | 引擎选定，预告第2篇 |
| 知识索引 · 工具包 | `#kg`, `#export`(节点 99 · 关系 150 · 文献 17) |

默认设置基准（固定随机种子，`node code/check_numbers.js` 可复现）——验证 F1：DFF 0.894 · SVM 0.828 · k-近邻 0.784 · 逻辑回归 0.782 · 提升 0.771 · 随机森林 0.711 · 朴素贝叶斯 0.667 · 决策树 0.636 · 自编码器 0.581。

9 种引擎不依赖外部库，是本仓库（`build/engines.js`）直接实现的简化版。例如提升法并非 XGBoost 本身，而是同一原理的小型实现。

## 姊妹篇：电池寿命预测装置 ①引擎部（`regression.html`）

用同样的1,000个电芯，建立预测**寿命（充放电次数）**的预测装置。各章节顺序与判定器篇相同，两个页面互相链接。

| 区块 | 回归篇的变化 |
|---|---|
| 数据集 | 寿命平均1,078次 · 标准差92次（训练），寿命也标准化后学习，结果再换算回去 |
| 引擎仓库 | 机器学习图鉴 8 种（线性回归·岭回归·Lasso·回归树·随机森林·梯度提升·k-近邻·高斯过程）+ DFF（输出恒等） |
| 装载·试运行 | 预测地形图、实测–预测图、容差滑块以及过度预测（错误较大的电芯）数量 |
| 台架 | 验证平均误差（MAE，越低越好）· R² · 5 折平均 ± 标准差 |
| 修复 ①②⑤⑧⑨⑩ | ① 输出符号检查（卡片 01 的值 4 格全错）· ② 卡片 02 的 z = −1.8 作为寿命分数是对的 · ⑤ 平方损失与均值基线 · ⑧ 损失 + 验证 MAE + 实测–预测 · ⑨ 工厂 B 60 个电芯微调 · ⑩ 容量实验（MAE） |
| 对决 | 岭回归（5 个）vs 梯度提升（100 棵），正确答案 40 个·600 个 × 10 次划分 → **C 条件性**（40 个：岭回归 41.3 vs 47.2 次，提升 0/10 · 600 个：38.0 vs 29.0 次，提升 10/10） |
| 装载（审计后） | 非对称成本滑块（过度预测 1 次 = 不足预测 k 次）与最低成本余量，高斯过程 95% 预测区间 |
| 噪声底 | 寿命公式噪声（标准差 30 次）→ 平均误差下限 ≈ 23.9 次，在数据集与基准中标示 |
| 知识索引 · 工具包 | 节点 103 · 关系 161 · 文献 19（`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`） |

5 折平均验证误差（次）：DFF 26.1±0.9 · 高斯过程 27.0±1.8 · 提升 28.8±1.8 · 随机森林 33.0±1.6 · k-近邻 33.8±1.7 · 线性 38.0±1.6 · 岭回归 38.2±1.7 · Lasso 38.7±1.9 · 回归树 48.0±3.1。第 1、2 名差距（0.9 次）小于波动，应读作“差不多都好”。修复数值：⑧ 验证 MAE 23.2 次（第 90 轮）· ⑨ 原样 157.1 / 从头 42.7 / 全部 27.8 / 适配器 25.9 次 · ⑩ 3 个种子平均验证 MAE 最低为隐藏层 2 个（31.4 次，与第 2 名隐藏层 4 个的 32.7 次差距在波动范围内），隐藏层 32 个训练 10.0 / 验证 39.3 次。

## 数据
1,000个电池电芯（工厂A）和400个电芯（工厂B）是用种子生成的**说明用模型**，不是实际测量值（`build/bm.js`）。

## 重新生成
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（正文）· page.style.html · page.js（页面脚本）· bm.js（数据·神经网络）· engines.js（分类引擎 9 种）· engines_reg.js（回归引擎 9 种）· reg.src.html · reg.js · common.css/common.js（公共模块）· kgx.js（知识索引·打包）· sprites96.js（角色包 38 张）。

## 图
封面 `cover_01`（判定器）·`cover_01r`（预测装置）·`cover_03`（生产工厂）为**待生成**。含指令 `COVER_03_battery_production_factory.md`。指令 `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`，规格 `IMG_01_battery_model_factory.md`，现况 `cover_manifest.json`。

## 出处
eeanimation「AI Parameters」卡片 10 张（用户提供），安相善「机器学习模型图鉴」·「神经网络图鉴」，Rumelhart 等 1986，Kingma·Ba 2015，Goodfellow 等 2016，Hu 等 2022，Ba 等 2016，Zhang·Sennrich 2019，Vaswani 等 2017，Rajbhandari 等 2020，Ouyang 等 2022，Prechelt 1998，Breiman 2001，Friedman 2001，Cortes·Vapnik 1995，Severson 等 2019，（回归篇）Hoerl·Kennard 1970，Tibshirani 1996，Rasmussen·Williams 2006。（生产工厂）Kwade 等 2018，Goldratt·Cox 1984，Little 1961，Ahmed 等 2016。详表见页脚。

角色名称、设定与画作未经版权人安相善许可，不得使用。

## 原型测试实验室（`testlab.html`）

位于工厂列表正下方的实验室。首个原型是**鱼罐头分类装置**（7 种鱼多分类）。

- 样本：Fish Market 10倍增广文件（`build/fish_market_10x.csv`，1,580条）。仅用增广的1,422条组装设备，原始158条封存用于实际测试。
- 装置 34 台：逻辑回归 · KNN · SVC（linear · rbf）× 设置值 × 输入 4 个/6 个，5 折交叉验证（实验室分数）
- 3D 测试线 12 格（与其他工厂相同的布局与角色位置），判定置信度 3D 地形（optimization_3d_map 的 Surf3D）
- 主要数值：实验室分数第 1 名 SVC linear C=100 输入 4 个——交叉验证 99.2%，实际测试 89.9%。对决（偷看第一轮测试后选择 vs 按实验室分数选择，划分 20 次）：第二轮检验平均 90.3% vs 90.5%，报告分数虚高 3.2%p vs 8.7%p。
- 重新生成：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工厂列表最下方有相邻站点 [旁边的水泥工厂](https://adminmrobo.github.io/smart_factory_world/cement/)（智能工厂 World）卡片。

## ④ 太阳能电池片生产工厂（`solar.html`）

以 6σ 为目标的太阳能电芯工厂。根据原材料进货商（虚拟供应商 A·B·C）、工厂（1·2）、生产方式（2·3 班倒）、生产季节（季节）与产量（开工率 70·85·100%），电池效率分布会不同，因此不良判定门槛也必须随之不同。

- 质量特性：光致衰减（LID）后效率 ≥ 22.40%（说明用规格）。出厂检验仅使用光致衰减前效率与 EL 裂纹。
- 分布：效率正态（24 个时段混合）、裂纹泊松、样本不良二项、小样本均值 t —— 链接 [概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)
- AI 简易判定器（HTML）：v1 = 基准条件（A·1 工厂·3 班·春季·85%）光致衰减试验 500 个训练的回归 + 门槛 22.75%，v2 = 条件感知（部分汇集）
- 主要数值：基准条件工序 5.94σ，最差条件（C·1 工厂·2 班·夏季·100%）3.21σ，直接使用 v1 时最差流出约 4.3 万 DPMO。
- 对决（夏季季度 18 格）：标签 60 个 → 平局（26.8 亿 对 27.0 亿，部分汇总 24.7 亿），600 个 → 按条件获胜（11.7 亿 对 26.2 亿）→ C 有条件通过
- 重新生成：`python3 build/kg_solar.py && node build/build.js`（计算模块 `build/solar_sim.js`）

## ⑤ 电池热失控实验室（`blast.html`）——扩建

以消防部门挤压实验的新闻案例（MBC，2026-11-16：用 1,300 kg 挤压时，充电率 100% 起火，70% 冒烟，50·30% 无变化）为起点的 3D 防爆实验室。不照搬新闻原文，只把实验条件与结果作为案例使用。

- **3D 防爆试验室**：不是传送带上的格子，而是在一个房间内进行。中央玻璃防爆舱内液压压机（E4）压在砧座（E3）上的电芯，家人在控制室防爆玻璃（E11）后观看（设备 E1~E12）。若进入起火阶段：鼓胀 → 气体喷出 → **爆炸**（闪光·火球·碰撞舱壁弹回的碎片·冲击波·玻璃裂纹）→ 喷出火焰 → 窒息与冷却灭火 → 排气。提供“爆炸演示”按钮（不计入记录）、慢动作与 4 个视角。
- **CSV · Colab**（`#colab`）：下载我的实验记录与新闻 4 点 CSV，示例数据 `data/blast_trials_300.csv`（种子 2026，`node code/make_blast_data.js`），列说明 `data/blast_trials_dictionary.md`，笔记本 `notebooks/blast_thermal_runaway_logistic.ipynb`（[在 Colab 中打开](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）——完全分离 · 有序逻辑回归（statsmodels）· L2 逻辑回归交叉验证 · 充电率基准表。笔记本由原始 `.py` 经 `python3 code/make_notebook.py` 生成，并包含运行结果。
- 模型：比例优势逻辑回归（无 < 冒烟 < 起火）。输入 = 充电率、压力（650·1,300·2,000 kg）、形态（圆柱·方形）、环境温度。真实模型是按新闻方向设定的**假设**（80% 起火约 24%）。
- 陷阱：新闻 4 个点完全分离 → 不加正则会拟合出无限大的斜率（1→6.6）。通过 L2 正则与边界附近的重复实验解决。
- 对决：Haru 机器人（新闻 4 点，无正则）vs 果蝇（实验 60 次 + 弱正则），新实验 300 次的对数损失 0.81 vs 0.44 → F。
- 充电率基准表：30·50·80·100% × 强冲击比例 × 每日 10 万个预计起火次数
- 重新生成：`python3 build/kg_blast.py && node build/build.js`（计算模块 `build/blast_sim.js`）
- 工厂列表：⑤ 位置上线运行，新增扩建用地 ⑦，新增事件“热失控警报”。封面 `cover_06` 已反映（提示词 `COVER_PROMPT_06.md`）。

## 关于本站

以制造业 AI 课程所用的教学大纲为基础，将其中“程序”“数据分析”“模型分析”相关内容，为便于理解与演示，重新组织为工厂模型的页面。制作：安相善。首页（`index.html`）有教学大纲分支与页面的对应表。

封面图指令：`COVER_PROMPTS_00_04_05.md`（首页·实验室·④），既有 `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工厂事件（有条件）

过载、高温、大量不良等事件提醒**不会在首页弹出。** 进入对应工厂页面后，用户操作使条件从假变为真的那一刻，会弹出一次（`build/fac_events.js`，数据 `build/hub_events_data.js`）。每个工厂页面下方有“本工厂的事件”（条件、发生时间、重看），首页有全部事件的汇总表。

| 事件 | 工厂 | 条件 |
|---|---|---|
| 过载警报 | ③ | 第7天末在制品 > 1,500单元 |
| 高温警报 | ③ | 最高设备温度 > 60 °C |
| 电费高峰 | ③ | 单日电费 > 基准设置 × 1.1 |
| 大量不良品 | ④ | 所选条件工序 σ < 3.5σ |
| 新进货商 | ④ | 选择进货商 C |
| 换班交接 | ④ | 3D 时钟经过交接时刻（3 班 06·14·22 时，2 班 08·20 时） |
| 实验室分数的背叛 | 实验室 | 158 条检验完成，比实验室分数低 5%p 以上 |
| 试运行 QC 不合格 | ① | 试运行验证 F1 < 0.80 或维修车间不合格 |
| 热失控警报 | ⑤ | 压碎的电芯进入起火阶段 → 爆炸场景之后 |

## 首页 3D 图

工厂卡片的图 `img/fac3d_*.webp` 是用无头浏览器拍摄各工厂页面 3D 模型的结果：`python3 code/capture_3d.py`（构建后运行）。

---

<a id="ja"></a>

# 自動運転バッテリーAI工場

自動運転車に入る大容量バッテリー（数十Ah級のセル）を扱うラボの解説シリーズです。工場ごとに3Dモデルがあり、同じ12マス配置と同じキャラクターの位置（全身）を使います。ラボのスキル ai-lab-explainer v1.14（「昼のラボ」、白背景）に従います。

- サイト（公開後）: https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html
- 文 · アン・サンソン（(株)M-Robo 代表）· 個人紹介ページ: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| ファイル | 工場 | 内容 |
|---|---|---|
| `index.html` | 工場一覧 | 工場6マス: ①・②・③ 稼働中、④・⑤・⑥ 予備地 |
| `classifier.html` | ① バッテリー不良品判定機 | 分類モデルのエンジン部の製作 — 図鑑エンジン9種、整備作業場10か所 |
| `regression.html` | ② バッテリー寿命予測装置 | 回帰モデルのエンジン部の製作 — 回帰エンジン9種、ノイズの床、過大予測のコスト |
| `factory.html` | ③ バッテリー生産工場 | 完全自動化10工程の3Dシミュレーションと最適化演習キット |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移動します。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐに開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ バッテリー生産工場（`factory.html`）

セルを作る完全自動化ライン（ミキシング → コーティング → 乾燥 → 圧延 → スリッティング → 積層 → 組立・シーリング → 電解液注入 → 化成 → エージング・検査・ラベル）を1時間単位で7日間回します（`build/fsim.js`）。

- **ラベル**: 機械ごとに測ったセンサー値18個がセルのラベルに記録されます。ラベルCSVをダウンロードして、①・②の学習データとしてつなげて見ることができます。
- **増産 → ボトルネック・不良**: 速度を上げると化成（最大速度1.05×）がボトルネックになり、前に仕掛品がたまります。不良率は e^{2(速度−1)} 倍に増えます。化成の設備を増やすと、ボトルネックは積層へ移ります。
- **24時間 → 高温**: 休憩がないと機械の温度が上がり、55 °Cから不良が、60 °Cからセンサーの誤作動（偏り・停止・位置の入れ替わり）が増えます。誤作動したラベルは検査の流出も増やします。
- **電気料金**: 時間帯3段階の例示料金（95・140・210ウォン/kWh）、基本負荷150 kW（ドライルームなど）、冷却・二重検証の電力。
- **最適化**: 目的関数 = 一日の利益（売上 − 材料 − 流出 − 電気 − 設備）、制約 = ラベル誤作動率3%以下。自動最適化は11,440通りのグリッド探索（上位10個が2%以内 — 平らな頂上）。
- **演習キット**: ミッションK1 ボトルネックを探す · K2 ボトルネックを解いて増産 · K3 24時間の熱管理 · K4 電気料金を減らす · K5 総合最適化（自動最適値の97%）、記録用紙CSV、教師用メモ。
- **対決**: 夜16時間（ショウジョウバエ）vs 24時間・速度1.1×・化成+1（アバボット）→ 冷却1段ならショウジョウバエ（アバボットのラベル誤作動率14.8%で失格）、2段ならアバボット → **C 条件付き**。
- 基本設定（16時間 · 6時開始 · 冷却1段）: 一日の良品4,658セル、不良率2.95%、ラベル誤作動率2.48%、一日の利益約797万ウォン。自動最適: 24時間 · 速度1.0× · 冷却2段、一日約1,327万ウォン（すべて説明用の例示値）。

## ① バッテリー不良品判定機（`classifier.html`）


| セクション | 内容 |
|---|---|
| エンジン（モデル）組立工場の3D図 | 12工程: P1〜P4 データセット → P5 機械学習図鑑管 · P6 ニューラルネット図鑑管 → P7 エンジン装着 → P8 試運転ベンチ → P9 整備 ①〜⑩ → P10 比較・選定 → P11 出荷 → P12 第2話検証場（工事中） |
| 工場の掲示板 | 装着したエンジン、ベンチの順位、整備作業場10か所の検査ランプ |
| データセット | セル1,000個 × 測定値4個、不良約20%、学習600 · 検証200 · 試験200（第2話まで封印） |
| エンジン倉庫 | 機械学習図鑑7種（ロジスティック回帰・決定木・ランダムフォレスト・勾配ブースティング・SVM・ナイーブベイズ・k近傍法）+ ニューラルネット図鑑2種（DFF・オートエンコーダ）、CNN・LSTMは保管 |
| 装着・試運転 | エンジンごとに取っ手一つ、判定の境界地図、混同行列 |
| ベンチ | 9種を同じ条件で比較（検証F1 · 学習F1 · 保存値） |
| 整備 ①〜⑩ | カード01〜10 = 部品倉庫 · ニューロン組立台 · 設計図室 · 計量室 · 初起動 · 原因追跡室 · 調整台 · 慣らしライン · 改造工程 · 出荷検査室 |
| 対決 | ロジスティック回帰（5個）vs DFF（49個）を学習・検証に10回分けて平均F1と勝ち数で判定 → **R アバボットの勝ち** |
| 出荷 | エンジン選定、第2話の予告 |
| 知識索引 · 束 | `#kg`, `#export` (ノード 99 · 関係 150 · 文献 17) |

基本設定ベンチ（シード固定、`node code/check_numbers.js` で再現）— 検証 F1: DFF 0.894 · SVM 0.828 · k近傍法 0.784 · ロジスティック 0.782 · ブースティング 0.771 · ランダムフォレスト 0.711 · ナイーブベイズ 0.667 · 決定木 0.636 · オートエンコーダ 0.581。

エンジン9種は外部ライブラリを使わず、このリポジトリ（`build/engines.js`）で直接実装した簡易版です。たとえばブースティングは XGBoost そのものではなく、同じ原理の小さな実装です。

## 姉妹編：バッテリー寿命予測装置 ①エンジン部（`regression.html`）

同じセル1,000個で**寿命（充放電回数）**を当てる予測装置を作ります。セクションの順序は判定器編と同じで、2ページは互いにリンクしています。

| セクション | 回帰編で変わった点 |
|---|---|
| データセット | 寿命の平均1,078回・標準偏差92回（訓練）、寿命も標準化して学習し、成績は回に戻して表示 |
| エンジン倉庫 | 機械学習図鑑8種（線形回帰・リッジ・ラッソ・回帰木・ランダムフォレスト・勾配ブースティング・k近傍法・ガウス過程）＋ DFF（出力は恒等） |
| 装着・試運転 | 予測の地形図、実測–予測の図、許容誤差スライダーと過大予測（大きく外れたセル）の数 |
| ベンチ | 検証の平均誤差（MAE、小さいほど良い）· R² · 5分割の平均 ± 偏差 |
| 整備 ①②⑤⑧⑨⑩ | ① 出力の符号チェック（カード01の値は4つとも外れ）· ② カード02の z = −1.8 は寿命のスコアとしては正しい · ⑤ 二乗損失と平均の基準線 · ⑧ 損失＋検証MAE＋実測–予測 · ⑨ 工場B 60セルで微調整 · ⑩ 容量実験（MAE） |
| 対決 | リッジ（5個）対 勾配ブースティング（100本）、正解セル40個・600個 × 10回分割 → **C 条件付き**（40個：リッジ 41.3 対 47.2回、ブースティング 0/10 · 600個：38.0 対 29.0回、ブースティング 10/10） |
| 搭載（監査を反映） | 非対称コストのスライダー（過大1回 = 過小k回）と最小コストの余裕分、ガウス過程の95%予測区間 |
| ノイズの底 | 寿命の式のノイズ（標準偏差30回）→ 平均誤差の底 ≈ 23.9回、データセット・ベンチに表示 |
| 知識索引 · 束 | ノード 103 · 関係 161 · 文献 19（`build/kg_reg.json`・`refs_reg.json`・`meta_reg.json`） |

5分割の平均検証誤差（回）：DFF 26.1±0.9 · ガウス過程 27.0±1.8 · ブースティング 28.8±1.8 · ランダムフォレスト 33.0±1.6 · k近傍法 33.8±1.7 · 線形 38.0±1.6 · リッジ 38.2±1.7 · ラッソ 38.7±1.9 · 回帰木 48.0±3.1。1位と2位の差（0.9回）は揺れより小さく、「ほぼ同じくらい良い」と読みます。整備の数値：⑧ 検証MAE 23.2回（エポック90）· ⑨ そのまま 157.1 / 最初から 42.7 / 全体 27.8 / アダプタ 25.9回 · ⑩ シード3個の平均検証MAEが最も低いのは隠れ2個（31.4回、2位の隠れ4個 32.7回との差は揺れの範囲内）、隠れ32個は訓練 10.0 / 検証 39.3回。

## データ
バッテリーセル1,000個（工場A）と400個（工場B）はシードで作った**説明用モデル**で、実際の測定値ではありません（`build/bm.js`）。

## 作り直し
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`：page.src.html（本文）· page.style.html · page.js（ページのスクリプト）· bm.js（データ・ニューラルネット）· engines.js（分類エンジン9種）· engines_reg.js（回帰エンジン9種）· reg.src.html · reg.js · common.css/common.js（共通モジュール）· kgx.js（知識索引・パッケージ）· sprites96.js（キャラクターパック38枚）。

## 図
表紙 `cover_01`（判定器）・`cover_01r`（予測装置）・`cover_03`（生産工場）は**生成待ち**。指示文 `COVER_03_battery_production_factory.md` を含む。指示文 `COVER_01_battery_model_factory.md`・`COVER_01r_battery_life_regressor.md`、仕様 `IMG_01_battery_model_factory.md`、現状 `cover_manifest.json`。

## 出典
eeanimation「AI Parameters」カード10枚（ユーザー提供）、安相善「機械学習モデル図鑑」・「ニューラルネットワーク図鑑」、Rumelhart ほか 1986、Kingma・Ba 2015、Goodfellow ほか 2016、Hu ほか 2022、Ba ほか 2016、Zhang・Sennrich 2019、Vaswani ほか 2017、Rajbhandari ほか 2020、Ouyang ほか 2022、Prechelt 1998、Breiman 2001、Friedman 2001、Cortes・Vapnik 1995、Severson ほか 2019、（回帰編）Hoerl・Kennard 1970、Tibshirani 1996、Rasmussen・Williams 2006。（生産工場）Kwade ほか 2018、Goldratt・Cox 1984、Little 1961、Ahmed ほか 2016。詳しい表はページの末尾。

キャラクターの名前・設定・絵は、著作権者である安相善の許諾なしに使用できません。

## 試作品テストラボ（`testlab.html`）

工場一覧のすぐ下のラボです。最初の試作品は**魚の缶詰選別装置**（7魚種の多クラス分類）。

- 試料：Fish Market の10倍拡張ファイル（`build/fish_market_10x.csv`、1,580匹）。増やした1,422匹だけで装置を作り、元の158匹は封印して実際のテストに使用
- 装置34台：ロジスティック回帰 · KNN · SVC（linear · rbf）× 設定値 × 入力4個/6個、5分割交差検証（ラボの点数）
- 3D試験ライン12マス（他の工場と同じ配置・キャラクターの場所）、判定の確信度の3D地形（optimization_3d_map の Surf3D）
- 主な数値：ラボの点数1位 SVC linear C=100 入力4個 — 交差検証 99.2%、実際のテスト 89.9%。対決（1次試験をのぞき見して選ぶ対 ラボの点数で選ぶ、半分に分けて20回）：2次検収の平均 90.3% 対 90.5%、報告点数の水増し 3.2%p 対 8.7%p
- 作り直し：`python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

工場一覧の一番下には、隣のサイト[隣にあるセメント工場](https://adminmrobo.github.io/smart_factory_world/cement/)（スマートファクトリー World）のカードがあります。

## ④ 太陽光パネルのセル生産工場（`solar.html`）

6シグマを目標にする太陽光セルの工場。原材料の輸入先（架空の供給会社 A・B・C）・工場（1・2）・生産方式（2・3交代）・生産時期（季節）・生産量（稼働率 70・85・100%）によってセル効率の分布が変わり、そのため不良判定のしきい値も変えるべきだと示します。

- 品質特性：光劣化（LID）後の効率 ≥ 22.40%（説明用の規格）。出荷検査は光劣化前の効率とEL亀裂だけを使用
- 分布：効率は正規（時間帯24個を混合）、亀裂はポアソン、サンプルの不良は二項、小標本の平均はt — [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/) へのリンク
- AI簡易判定器（HTML）：v1 = 基準条件（A・2工場・3交代・春・85%）の光劣化試験500個で学習した回帰＋しきい値22.75%、v2 = 条件を認識（部分プーリング）
- 主な数値：基準条件の工程 5.94σ、最悪条件（C・1工場・2交代・夏・100%）3.21σ、v1をそのまま使うと最悪時の流出は約4.3万 DPMO
- 対決（夏の四半期 18マス）：ラベル60個 → 引き分け（26.8億 vs 27.0億、部分プーリング 24.7億）、600個 → 条件別の勝ち（11.7億 vs 26.2億）→ C は条件付き
- 作り直し：`python3 build/kg_solar.py && node build/build.js`（計算モジュール `build/solar_sim.js`）

## ⑤ バッテリー熱暴走実験ラボ（`blast.html`）— 増設

消防当局の圧縮実験のニュース事例（MBC、2026-11-16：1,300 kg で押すと充電率100%だけ炎、70%は煙、50・30%は変化なし）を出発点にした3D防爆実験ラボ。ニュース文は訳さず、実験条件と結果だけを事例として使います。

- **3D防爆試験室**：コンベアのマスではなく部屋ひとつで進行。中央のガラス防爆チャンバー内で油圧プレス（E4）がアンビル（E3）の上のセルを押し、家族は管制室の防爆ガラス（E11）の後ろから見守ります（装置 E1〜E12）。炎の段階なら膨張 → ガス噴出 → **爆発**（閃光・火の玉・チャンバーの壁に跳ねる破片・衝撃波・ガラスのひび）→ 噴出する炎 → 窒息・冷却消火 → 排気。「爆発デモ」ボタン（記録には入れない）、スローモーション、視点4つ。
- **CSV · Colab**（`#colab`）：自分の実験記録・ニュース4点の CSV をダウンロード、サンプルデータ `data/blast_trials_300.csv`（シード2026、`node code/make_blast_data.js`）、列の説明 `data/blast_trials_dictionary.md`、ノートブック `notebooks/blast_thermal_runaway_logistic.ipynb`（[Colab で開く](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)）— 完全分離 · 順序ロジスティック（statsmodels）· L2 ロジスティックの交差検証 · 充電率ごとの表。ノートブックの元の `.py` から `python3 code/make_notebook.py` で作り、実行結果まで含む。
- モデル：比例オッズのロジスティック（なし < 煙 < 炎）。入力 = 充電率、圧力（650・1,300・2,000 kg）、形状（円筒・角形）、周囲温度。真のモデルはニュースの方向に合わせた**仮定**（80%が炎で約24%）。
- 罠：ニュースの点4個は完全分離 → 正則化なしで当てはめると傾きが際限なく大きくなる（1→6.6）。L2 正則化と、境界付近の繰り返し実験で解決。
- 対決：主判定器（ニュース4点、正則化なし）対 ショウジョウバエ（実験60回＋弱い正則化）、新しい実験300回のログ損失 0.81 対 0.44 → F。
- 充電率ごとの表：30・50・80・100% × 強い衝撃の割合 × 1日10万個で予想される炎の件数
- 作り直し：`python3 build/kg_blast.py && node build/build.js`（計算モジュール `build/blast_sim.js`）
- 工場一覧：⑤の場所に稼働、増設の敷地 ⑦ を追加、イベント「熱暴走警報」を追加。表紙 `cover_06` を反映（プロンプト `COVER_PROMPT_06.md`）。

## このサイトについて

製造業のAI講義で使ったカリキュラムをもとに、そのうち「プログラム」「データ分析」「モデル分析」に使った内容を、わかりやすく実演できるように工場モデルとして組み直したページです。制作：安相善。最初のページ（`index.html`）にカリキュラムの系統とページの対応表があります。

表紙の絵の指示文：`COVER_PROMPTS_00_04_05.md`（最初のページ・ラボ・④）、既存の `COVER_01_…`、`COVER_01r_…`、`COVER_03_…`。

## 工場イベント（条件付き）

過負荷・高温・不良の大量発生のようなイベント通知は、**最初のページでは出ません。** その工場のページに入って、ユーザーが操作して**条件が偽→真に変わった瞬間**に一度だけ出ます（`build/fac_events.js`、データ `build/hub_events_data.js`）。各工場ページの下に「この工場のイベント」（条件・発生時刻・もう一度見る）があり、最初のページには全体の案内表があります。

| イベント | 工場 | 条件 |
|---|---|---|
| 過負荷警報 | ③ | 7日目終わりの仕掛品 > 1,500セル |
| 高温警報 | ③ | 最高機械温度 > 60 °C |
| 電気代のピーク | ③ | 1日の電気代 > 基本設定 × 1.1 |
| 不良品の大量発生 | ④ | 選んだ条件の工程シグマ < 3.5σ |
| 新規輸入先 | ④ | 輸入先 C を選択 |
| 交代の引き継ぎ | ④ | 3D時計が引き継ぎ時刻（3交代 06・14・22時、2交代 08・20時）を通過 |
| ラボの点数の裏切り | ラボ | 158匹の検収が終わり、ラボの点数より5%p以上低い |
| 試運転QC不合格 | ① | 試運転の検証 F1 < 0.80 または整備作業場の不合格 |
| 熱暴走警報 | ⑤ | 圧縮したセルが炎の段階 → 爆発の場面の後 |

## 最初のページの3D画像

工場カードの画像 `img/fac3d_*.webp` は、各工場ページの3Dモデルをヘッドレスブラウザで撮ったものです：`python3 code/capture_3d.py`（ビルド後に実行）。

---

<a id="uz"></a>

# Avtonom avtomobil batareyasi AI zavodi

Avtonom avtomobillarga oʻrnatiladigan katta sigʻimli batareyalar (oʻnlab Ah li xujayralar) bilan ishlaydigan laboratoriya izohli seriyasi. Har bir zavodning 3D modeli bor, bir xil 12 katakchali joylashuv va bir xil qahramon joyi (toʻliq boʻy) ishlatiladi. Laboratoriya koʻnikmasi ai-lab-explainer v1.14 ("Kunduzgi laboratoriya", oq fon) ga amal qiladi.

- Sayt (joylagandan keyin): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · shaxsiy sahifa: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Fayllar | Zavod | Mazmun |
|---|---|---|
| `index.html` | Zavodlar roʻyxati | Zavod 6 katakcha: ①·②·③ ishlaydi, ④·⑤·⑥ zaxira hudud |
| `classifier.html` | ① Batareya nuqsonli mahsulot tekshirgichi | Tasniflash modeli dvigatel qismini yasash — 9 turdagi dvigatel katalogi, 10 ta taʼmirlash ustaxonasi |
| `regression.html` | ② Batareya umrini bashorat qilish qurilmasi | Regressiya modeli dvigatel qismini yasash — 9 turdagi regressiya dvigatel, shovqin tagi, ortiqcha bashorat narxi |
| `factory.html` | ③ Batareya ishlab chiqarish zavodi | Toʻliq avtomatlashtirilgan 10 jarayonli 3D simulyatsiya va optimallashtirish amaliyot toʻplami |

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet tilidagi nashrda koʻrish mumkin.

- Tanlash usuli: yuqori menyudagi 🌐 til tanlash katagi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirsangiz, shu yerda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til nashri fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Bevosita koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Bevosita koʻrish](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Batareya ishlab chiqarish zavodi (`factory.html`)

Xujayra yasaydigan toʻliq avtomatlashtirilgan liniya (aralashtirish → qoplash → quritish → prokat → kesish → qatlamlash → yigʻish va muhrlash → elektrolit quyish → shakllantirish → eskirtirish, tekshiruv, yorliq) 1 soatlik qadam bilan 7 kun ishlaydi (`build/fsim.js`).

- **Yorliq**: har bir mashinada oʻlchangan 18 ta sensor qiymati xujayra yorligʻiga yoziladi. Yorliq CSV ni yuklab olib, ①·② oʻquv maʼlumoti sifatida koʻrish mumkin.
- **Ishlab chiqarish oshishi → toʻsiq·nuqson**: tezlikni oshirsangiz, shakllantirish (maks. tezlik 1,05×) toʻsiqqa aylanadi va oldida yarim tayyor mahsulot yigʻiladi; nuqson darajasi e^{2(tezlik−1)} marta oʻsadi. Shakllantirish uskunasini koʻpaytirsangiz, toʻsiq yigʻishga oʻtadi.
- **24 soat → yuqori harorat**: dam olish boʻlmasa mashina harorati koʻtariladi; 55 °C dan nuqson, 60 °C dan sensor xatolari (siljish·toʻxtash·oʻrin almashish) oshadi. Xato yorliqlar tekshiruvdan chiqib ketishni ham oshiradi.
- **Elektr narxi**: 3 vaqt oraligʻi namunaviy tarif (95·140·210 won/kWh), asosiy yuklama 150 kVt (quruq xona va h.k.), sovutish va ikki tomonlama tekshiruv quvvati.
- **Optimallashtirish**: maqsad funksiyasi = kunlik foyda (savdo − xomashyo − chiqish − elektr − uskuna), cheklov = yorliq xatosi 3% dan oshmasin. Avtomatik optimallashtirish 11,440 ta to'r bo'yicha qidiradi (eng yaxshi 10 tasi 2% ichida — tekis cho'qqi).
- **Amaliyot toʻplami**: K1 toʻsiqni topish · K2 toʻsiqni ochib ishlab chiqarishni oshirish · K3 24 soat issiqlik boshqaruvi · K4 elektr narxini kamaytirish · K5 yakuniy optimallashtirish (avtomatik optimal qiymatning 97%), yozuv varagʻi CSV, oʻqituvchi eslatmasi.
- **Bellashuv**: 16 soatli tun (Meva pashshasi) vs 24 soat·tezlik 1,1×·shakllantirish +1 (AbaBot) → 1 bosqichli sovutishda Meva pashshasi gʻolib (AbaBot yorliq xato darajasi 14,8% — diskvalifikatsiya), 2 bosqichda AbaBot → **C shartli**.
- Asosiy sozlama (16 soat · 6:00 boshlanishi · sovutish 1 bosqich): kuniga yaxshi mahsulot 4,658 katak, nuqson darajasi 2.95%, yorliq xatosi 2.48%, kunlik foyda taxminan 7.97 mln so'm. Avtomatik optimal: 24 soat · tezlik 1.0× · sovutish 2 bosqich, kuniga taxminan 13.27 mln so'm (hammasi tushuntirish uchun misol qiymatlar).

## ① Batareya nuqsonli mahsulot tekshirgichi (`classifier.html`)


| Boʻlim | Mazmun |
|---|---|
| Dvigatel (model) yigʻish zavodi 3D rasmi | 12 jarayon: P1~P4 maʼlumot toʻplami → P5 mashinali oʻqitish katalogchisi · P6 neyron tarmoq katalogchisi → P7 dvigatel oʻrnatish → P8 sinov stendi → P9 taʼmirlash ①~⑩ → P10 taqqoslash·tanlash → P11 chiqarish → P12 2-qism tekshiruv maydoni (qurilish ostida) |
| Zavod holat taxtasi | Oʻrnatilgan dvigatel, stend reytingi, taʼmirlash ustaxonasi 10 ta tekshiruv chirogʻi |
| Maʼlumotlar toʻplami | 1,000 katak × 4 o'lchov, nuqson taxminan 20%, o'quv 600 · tekshiruv 200 · sinov 200 (2-qismgacha muhrlangan) |
| Dvigatel ombori | Mashinali oʻqitish katalogi 7 tur (logistik regressiya·qaror daraxti·tasodifiy oʻrmon·gradiyent bustingi·SVM·naiv Bayes·k-eng yaqin qoʻshni) + neyron tarmoq katalogi 2 tur (DFF·avtoenkoder), CNN·LSTM saqlanmoqda |
| Oʻrnatish·sinov | Har bir dvigatel uchun bitta tutqich, qaror chegarasi xaritasi, chalkashlik matritsasi |
| Stend | 9 tur bir xil sharoitda taqqoslash (tekshiruv F1 · oʻqitish F1 · saqlangan qiymat) |
| Taʼmirlash ①~⑩ | 01~10 kartalar = detal ombori · neyron yigʻish stoli · loyiha xonasi · oʻlchov xonasi · birinchi ishga tushirish · sabab izlash xonasi · sozlash stoli · moslashtirish liniyasi · qayta qurish jarayoni · chiqish tekshiruv xonasi |
| Bellashuv | Logistik regressiya (5 ta) vs DFF (49 ta), oʻqitish·tekshiruvni 10 marta boʻlib oʻrtacha F1 va gʻalaba soni bilan hukm → **R AbaBot gʻolib** |
| Chiqish | Dvigatel tanlash, 2-qism anonsi |
| Bilimlar indeksi · toʻplam | `#kg`, `#export` (tugunlar 99 · bogʻlanishlar 150 · adabiyot 17) |

Standart sozlamali benchmark (urugʻ qotirilgan, `node code/check_numbers.js` bilan takrorlanadi) — tekshiruv F1: DFF 0.894 · SVM 0.828 · k-eng yaqin qoʻshni 0.784 · logistik 0.782 · boosting 0.771 · tasodifiy oʻrmon 0.711 · naiv Bayes 0.667 · qaror daraxti 0.636 · avtoenkoder 0.581.

Dvigatellarning 9 tasi tashqi kutubxonasiz, bu omborda (`build/engines.js`) toʻgʻridan-toʻgʻri amalga oshirilgan soddalashtirilgan variantlar. Masalan, boosting XGBoostning oʻzi emas, balki shu prinsipdagi kichik amalga oshirish.

## Sherik sahifa: batareya umrini bashorat qilish qurilmasi ① dvigatel qismi (`regression.html`)

Xuddi shu 1,000 katak bilan **xizmat muddati (zaryad-razryad sikllari)**ni topadigan bashorat qurilmasini yasaysiz. Bo'limlar tartibi nuqsonli mahsulot qismi bilan bir xil, ikki sahifa bir-biriga havola qiladi.

| Boʻlim | Regressiya sahifasida oʻzgargan jihatlar |
|---|---|
| Maʼlumotlar toʻplami | Xizmat muddati o'rtachasi 1,078 marta · standart og'ish 92 marta (o'quv), xizmat muddati ham standartlashtirilib o'rganiladi, natija qaytarilib teskari o'giriladi |
| Dvigatel ombori | Mashinaviy oʻrganish katalogi 8 tur (chiziqli regressiya · ridge · lasso · regressiya daraxti · tasodifiy oʻrmon · gradiyent boosting · k-eng yaqin qoʻshni · Gauss jarayoni) + DFF (chiqish identik) |
| Oʻrnatish·sinov | Bashorat xaritasi, haqiqiy–bashorat rasmi, xato chegarasi slayderi va haddan tashqari bashorat (uzoq xato qilingan hujayralar) soni |
| Stend | Tekshiruv oʻrtacha xatosi (MAE, qancha kam boʻlsa shuncha yaxshi) · R² · 5 boʻlakka boʻlingan oʻrtacha ± ogʻish |
| Tuzatishlar ①②⑤⑧⑨⑩ | ① chiqish belgisi tekshiruvi (karta 01 qiymati 4 katakning hammasida notoʻgʻri) · ② karta 02dagi z = −1.8 umr ballida toʻgʻri · ⑤ kvadrat yoʻqotish va oʻrtacha bazaviy chiziq · ⑧ yoʻqotish + tekshiruv MAE + haqiqiy–bashorat · ⑨ zavod B 60 hujayrada aniqlashtirish · ⑩ sigʻim tajribasi (MAE) |
| Bellashuv | Ridge (5 ta) vs gradiyent boosting (100 daraxt), toʻgʻri javobli 40 ta va 600 ta hujayra × 10 marta boʻlish → **C shartli** (40 ta: ridge 41.3 vs 47.2 sikl, boosting 0/10 · 600 ta: 38.0 vs 29.0 sikl, boosting 10/10) |
| Oʻrnatildi (audit hisobga olindi) | Nosimmetrik xarajat slayderi (ortiqcha 1 sikl = kam k sikl) va minimal xarajat zaxirasi, Gauss jarayoni 95% bashorat oraligʻi |
| Shovqin tubi | Umr formulasi shovqini (standart ogʻish 30 sikl) → oʻrtacha xato tubi ≈ 23.9 sikl, maʼlumotlar toʻplami va benchmarkda koʻrsatilgan |
| Bilimlar indeksi · toʻplam | Tugunlar 103 · bogʻlanishlar 161 · adabiyot 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

5 boʻlakka boʻlingan oʻrtacha tekshiruv xatosi (sikl): DFF 26.1±0.9 · Gauss jarayoni 27.0±1.8 · boosting 28.8±1.8 · tasodifiy oʻrmon 33.0±1.6 · k-eng yaqin qoʻshni 33.8±1.7 · chiziqli 38.0±1.6 · ridge 38.2±1.7 · lasso 38.7±1.9 · regressiya daraxti 48.0±3.1. 1- va 2-oʻrin farqi (0.9 sikl) tebranishdan kichik, shuning uchun "deyarli bir xil yaxshi" deb oʻqiladi. Tuzatish raqamlari: ⑧ tekshiruv MAE 23.2 sikl (epoxa 90) · ⑨ oʻzgarishsiz 157.1 / noldan 42.7 / toʻliq 27.8 / adapter 25.9 sikl · ⑩ 3 urugʻ boʻyicha oʻrtacha tekshiruv MAE eng past yashirin qatlam 2 ta (31.4 sikl; 2-oʻrin 4 ta qatlam 32.7 sikl bilan farq tebranish ichida), 32 ta qatlam: oʻquv 10.0 / tekshiruv 39.3 sikl.

## Maʼlumot
Batareya katakning 1,000 (zavod A) va 400 (zavod B) — urug' bilan yaratilgan **tushuntirish uchun model**, haqiqiy o'lchov emas (`build/bm.js`).

## Qayta yaratish
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (asosiy matn) · page.style.html · page.js (sahifa skripti) · bm.js (maʼlumot va neyron tarmoq) · engines.js (tasniflash dvigatellari 9 ta) · engines_reg.js (regressiya dvigatellari 9 ta) · reg.src.html · reg.js · common.css/common.js (umumiy modullar) · kgx.js (bilimlar indeksi · toʻplam) · sprites96.js (qahramonlar toʻplami 38 rasm).

## Rasm
Muqovalar `cover_01` (hakam) · `cover_01r` (bashorat qurilmasi) · `cover_03` (ishlab chiqarish zavodi) — **yaratish kutilmoqda**. Koʻrsatma `COVER_03_battery_production_factory.md` kiritilgan. Koʻrsatmalar `COVER_01_battery_model_factory.md` · `COVER_01r_battery_life_regressor.md`, spetsifikatsiya `IMG_01_battery_model_factory.md`, holat `cover_manifest.json`.

## Manba
eeanimation «AI Parameters» kartalari 10 ta (foydalanuvchi taqdim etgan), Ahn Sangsun «Mashinaviy oʻrganish modellari katalogi» va «Neyron tarmoqlar katalogi», Rumelhart va boshq. 1986, Kingma·Ba 2015, Goodfellow va boshq. 2016, Hu va boshq. 2022, Ba va boshq. 2016, Zhang·Sennrich 2019, Vaswani va boshq. 2017, Rajbhandari va boshq. 2020, Ouyang va boshq. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson va boshq. 2019, (regressiya sahifasi) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (ishlab chiqarish zavodi) Kwade va boshq. 2018, Goldratt·Cox 1984, Little 1961, Ahmed va boshq. 2016. Batafsil jadval sahifa pastki qismida.

Qahramonlar nomi, sozlamalari va rasmlaridan mualliflik huquqi egasi Ahn Sangsunning ruxsatisiz foydalanib boʻlmaydi.

## Prototip sinov laboratoriyasi (`testlab.html`)

Zavodlar roʻyxati ostidagi laboratoriya. Birinchi prototip — **konserva baliq tasniflash qurilmasi** (7 tur, koʻp sinfli).

- Namuna: Fish Market 10 barobar ko'paytirilgan fayl (`build/fish_market_10x.csv`, 1,580 ta). Faqat ko'paytirilgan 1,422 ta bilan qurilma yasaladi, asl 158 ta muhrlanib haqiqiy sinovga ishlatiladi
- Qurilmalar 34 ta: logistik regressiya · KNN · SVC (linear · rbf) × sozlama qiymati × kirish 4 ta/6 ta, 5 qatlamli kross-validatsiya (laboratoriya bali)
- 3D sinov liniyasi 12 katak (boshqa zavodlar bilan bir xil joylashuv va qahramonlar oʻrni), tasniflash ishonchi 3D xaritasi (optimization_3d_map dagi Surf3D)
- Asosiy raqamlar: laboratoriya bali boʻyicha 1-oʻrin SVC linear C=100 kirish 4 ta — kross-validatsiya 99.2%, haqiqiy sinov 89.9%. Musobaqa (1-bosqich sinovni koʻrib tanlash vs laboratoriya bali boʻyicha tanlash, yarim boʻlish 20 marta): 2-bosqich tekshiruvi oʻrtacha 90.3% vs 90.5%, koʻrsatilgan ball shishirilishi 3.2%p vs 8.7%p
- Qayta yaratish: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Zavodlar roʻyxatining eng pastida qoʻshni sayt [yonidagi sement zavodi](https://adminmrobo.github.io/smart_factory_world/cement/) (Aqlli zavod World) kartasi bor.

## ④ Quyosh paneli hujayrasi ishlab chiqarish zavodi (`solar.html`)

6 sigmaga intiluvchi quyosh hujayrasi zavodi. Xomashyo yetkazib beruvchilari (virtual taʼminotchi A·B·C), zavodlar (1·2), ish rejimi (2·3 smena), ishlab chiqarish vaqti (fasl) va hajmi (yuklanish 70·85·100%) boʻyicha hujayra samaradorligi taqsimoti oʻzgaradi, shuning uchun nuqsonli deb hukm qilish chegarasi ham oʻzgarishi kerakligi koʻrsatiladi.

- Sifat xususiyati: yorugʻlik degradatsiyasi (LID) keyin samaradorlik ≥ 22.40% (tushuntirish uchun standart). Chiqarish nazorati faqat degradatsiyadan oldingi samaradorlik va EL yoriqlarini oʻlchaydi
- Taqsimotlar: samaradorlik normal (vaqt zonasi boʻyicha 24 ta aralash), yoriq Puasson, namuna nuqsonlari binomial, kichik namuna oʻrtachasi t — [ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/) havolasi
- AI oddiy hakami (HTML): v1 = bazaviy sharoit (A · 2-zavod · 3-smena · bahor · 85%) yorugʻlik degradatsiyasi sinovi 500 ta bilan oʻrgatilgan regressiya + chegara 22.75%, v2 = sharoitni taniydigan (qisman pooling)
- Asosiy raqamlar: bazaviy sharoit jarayoni 5.94σ, eng yomon sharoit (C · 1-zavod · 2-smena · yoz · 100%) 3.21σ, v1 oʻzgarishsiz ishlatilsa eng yomon chiqish ≈ 43 000 DPMO
- Bellashuv (yozgi chorak, 18 katak): 60 ta yorliq → durang (2.68 mlrd vs 2.70 mlrd, qisman birlashtirish 2.47 mlrd), 600 ta → shartlar boʻyicha gʻalaba (1.17 mlrd vs 2.62 mlrd) → C shartli
- Qayta yaratish: `python3 build/kg_solar.py && node build/build.js` (hisoblash moduli `build/solar_sim.js`)

## ⑤ Batareya issiqlik qochishi tajriba laboratoriyasi (`blast.html`) — kengaytirildi

Yongʻin xizmati siqish tajribasi yangilik misoli (MBC, 2026-11-16: 1 300 kg bilan bosilganda zaryad 100% faqat alanga, 70% tutun, 50 va 30% oʻzgarishsiz) asosida qurilgan 3D portlashga bardoshli tajriba laboratoriyasi. Yangilik matni tarjima qilinmaydi, faqat tajriba sharti va natijasi misol sifatida ishlatiladi.

- **3D portlashga bardoshli sinov xonasi**: konveyer katagi emas, bitta xonada jarayon. Markazdagi shisha portlashga bardoshli kamera ichida gidravlik press (E4) anvil (E3) ustidagi hujayrani bosadi, oila nazorat xonasi portlashga bardoshli oyna (E11) orqasidan kuzatadi (uskunalar E1~E12). Alanga bosqichida boʻrtish → gaz chiqishi → **portlash** (yorugʻlik, olov shari, kamera devoriga urilgan boʻlaklar, zarba toʻlqini, oynada yoriq) → chiqish alangasi → boʻgʻish va sovutib oʻchirish → shamollatish. "Portlash namoyishi" tugmasi (yozuvga kiritilmaydi), sekin tasvir, 4 ta koʻrinish nuqtasi
- **CSV · Colab** (`#colab`): oʻz tajriba yozuvlari va yangilik 4 nuqtasini CSV sifatida yuklab olish, namuna maʼlumot `data/blast_trials_300.csv` (urugʻ 2026, `node code/make_blast_data.js`), ustunlar izohi `data/blast_trials_dictionary.md`, daftar `notebooks/blast_thermal_runaway_logistic.ipynb` ([Colab da ochish](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — toʻliq ajralish · tartibli logistik (statsmodels) · L2 logistik kross-validatsiya · zaryad boʻyicha jadval. Daftar asl `.py` dan `python3 code/make_notebook.py` bilan yaratilgan va natijalari bilan birga
- Model: proporsional koeffitsiyent logistik (yoʻq<tutun<alanga). Kirish = zaryad, bosim (650·1 300·2 000 kg), shakl (silindrik·kvadrat), atrof harorati. Haqiqiy model yangilik yoʻnalishiga mos **taxmin** (80% alanga ≈ 24%)
- Tuzoq: yangilik 4 nuqtasi toʻliq ajralgan → regulyatsiyasiz moslashtirilsa qiyalik cheksiz oshadi (1→6.6). L2 regulyatsiya va chegara yaqinidagi takroriy tajribalar bilan hal qilinadi
- Musobaqa: Ayoq (yangilik 4 nuqta, regulyatsiyasiz) vs Drozofila (60 tajriba + kuchsiz regulyatsiya), yangi 300 tajriba log yoʻqotish 0.81 vs 0.44 → F
- Zaryad boʻyicha jadval: 30·50·80·100% × kuchli zarba ulushi × kuniga 100 000 ta kutilayotgan alanga soni
- Qayta yaratish: `python3 build/kg_blast.py && node build/build.js` (hisoblash moduli `build/blast_sim.js`)
- Zavodlar roʻyxati: ⑤ oʻrnida ishlamoqda, kengayish yeri ⑦ qoʻshildi, "issiqlik qochishi ogohlantirishi" hodisasi qoʻshildi. `cover_06` muqovasi aks ettirildi (koʻrsatma `COVER_PROMPT_06.md`)

## Bu sayt haqida

Ishlab chiqarish sohasidagi AI kursida ishlatilgan oʻquv dasturiga asoslanib, uning "dastur", "maʼlumot tahlili" va "model tahlili"ga oid qismlari oson tushunish va namoyish uchun zavod modeli sifatida qayta tuzilgan sahifa. Muallif: Ahn Sangsun. Bosh sahifada (`index.html`) oʻquv dasturi yoʻnalishlari va sahifalar mosligi jadvali bor.

Muqova rasmi koʻrsatmasi: `COVER_PROMPTS_00_04_05.md` (bosh sahifa, laboratoriya, ④), mavjud `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## Zavod hodisalari (shartli)

Ortiqcha yuklanish, yuqori harorat, nuqsonlar ommaviy chiqishi kabi hodisa xabarlari **bosh sahifada chiqmaydi.** Oʻsha zavod sahifasiga kirib, foydalanuvchi boshqarganda shart **yolgʻondan rostga oʻzgargan paytda** bir marta chiqadi (`build/fac_events.js`, maʼlumot `build/hub_events_data.js`). Har bir zavod sahifasi pastida "Bu zavodning hodisalari" (shart, paydo boʻlgan vaqt, qayta koʻrish), bosh sahifada esa umumiy jadval bor.

| Hodisa | Zavod | Shart |
|---|---|---|
| Ortiqcha yuklanish ogohlantirishi | ③ | 7 kunlik tugallanmagan mahsulot > 1,500 katak |
| Yuqori harorat ogohlantirishi | ③ | Eng yuqori mashina harorati > 60 °C |
| Elektr energiyasi choʻqqisi | ③ | Kunlik elektr narxi > bazaviy sozlama × 1.1 |
| Nuqsonli mahsulotlar ommaviy chiqishi | ④ | Tanlangan sharoit jarayoni sigma < 3.5σ |
| Yangi yetkazib beruvchi | ④ | Yetkazib beruvchi C tanlandi |
| Smena topshirilishi | ④ | 3D soat smena topshirish vaqtidan oʻtdi (3 smena 06·14·22, 2 smena 08·20) |
| Laboratoriya balining xiyonati | Laboratoriya | 158 ta tekshiruv tugadi, laboratoriya balidan 5%p dan koʻproq past |
| Ishga tushirish QC rad etildi | ① | Ishga tushirish tekshiruvi F1 < 0.80 yoki ta’mirlash ustaxonasi rad etdi |
| Issiqlik qochishi ogohlantirishi | ⑤ | Siqilgan hujayra alanga bosqichida → portlash sahnasidan keyin |

## Bosh sahifadagi 3D rasm

Zavod kartasidagi `img/fac3d_*.webp` rasmi har bir zavod sahifasidagi 3D modelning headless brauzerda olingan suratidir: `python3 code/capture_3d.py` (qurilgandan keyin ishga tushiring).

---

<a id="ru"></a>

# Завод батарей для беспилотных автомобилей

Цикл лабораторных разборов о больших батареях для беспилотных автомобилей (ячейки на десятки ампер-часов). У каждого завода есть 3D-модель, одинаковая раскладка из 12 ячеек и одинаковое место персонажа (в полный рост). Следует скиллу лаборатории ai-lab-explainer v1.14 («Дневная лаборатория», белый фон).

- Сайт (после публикации): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html
- Автор · Ан Сансон (генеральный директор M-Robo) · личная страница: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Файлы | Завод | Содержание |
|---|---|---|
| `index.html` | Список заводов | 6 ячеек завода: ①·②·③ работают, ④·⑤·⑥ — резервные участки |
| `classifier.html` | ① Детектор брака батарей | Сборка блока моделей классификации — 9 видов движков из каталога, 10 ремонтных мест |
| `regression.html` | ② Устройство прогноза срока службы батарей | Сборка блока моделей регрессии — 9 видов движков регрессии, шумовой фон, стоимость завышенных прогнозов |
| `factory.html` | ③ Завод батарей | 3D-симуляция полностью автоматизированных 10 процессов и набор для практики оптимизации |

## Язык

Эту серию можно смотреть на корейском (оригинал) и шести иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается браузером.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы переходите на версию на этом языке. Если вы открываете адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` и т. п., чтобы открыть сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Завод по производству батарей (`factory.html`)

Полностью автоматизированная линия изготовления ячеек (смешивание → нанесение покрытия → сушка → прокатка → нарезка → укладка → сборка и герметизация → заливка электролита → формирование → старение, проверка, маркировка) работает 7 дней с шагом в 1 час (`build/fsim.js`).

- **Метки**: каждая машина записывает 18 значений датчиков на метку ячейки. Файл меток CSV можно скачать и использовать как обучающие данные для ① и ②.
- **Рост выпуска → узкое место, брак**: при повышении скорости формирование (макс. скорость 1,05×) становится узким местом, перед ним накапливаются полуфабрикаты, а процент брака растёт в e^{2(скорость−1)} раз. Если добавить формовочное оборудование, узкое место переходит на укладку.
- **24 часа → перегрев**: без перерывов температура машин растёт; с 55 °C растёт брак, с 60 °C — ошибки датчиков (сдвиг, остановка, перестановка). Ошибочные метки также увеличивают утечку при проверке.
- **Электроэнергия**: пример тарифа по 3 зонам времени (95, 140, 210 вон/кВт·ч), базовая нагрузка 150 кВт (например, сухая комната), электроэнергия на охлаждение и двойную проверку.
- **Оптимизация**: целевая функция = дневная прибыль (выручка − сырьё − утечка − электричество − оборудование), ограничение = доля ошибок меток не выше 3%. Автоматическая оптимизация — перебор сетки из 11 440 вариантов (первые 10 в пределах 2% — плоская вершина).
- **Учебный набор**: задание K1 найти узкое место · K2 устранить узкое место и увеличить выпуск · K3 управление теплом за 24 часа · K4 снизить расходы на электричество · K5 комплексная оптимизация (97% от автоматического оптимума), CSV-лист записей, методичка для учителя.
- **Поединок**: 16 часов ночью (дрозофила) против 24 часов, скорость 1,1× и +1 к жаре (АбаБот) → при 1 ступени охлаждения побеждает дрозофила (доля ошибок маркировки АбаБота 14,8% — дисквалификация), при 2 ступенях побеждает АбаБот → **C при условии**.
- Базовые настройки (16 часов · старт в 6:00 · охлаждение 1 ступень): в день 4 658 годных элементов, брак 2,95%, ошибка маркировки 2,48%, прибыль около 7 970 000 вон в день. Автоматический оптимум: 24 часа · скорость 1.0× · охлаждение 2 ступени, около 13 270 000 вон в день (всё — примерные значения для объяснения).

## ① Классификатор бракованных батарей (`classifier.html`)


| Раздел | Содержание |
|---|---|
| 3D-схема сборочного цеха движков (моделей) | 12 участков: P1~P4 наборы данных → P5 смотритель машинного обучения · P6 смотритель нейросетей → P7 установка движка → P8 стенд обкатки → P9 ремонт ①~⑩ → P10 сравнение и отбор → P11 выпуск → P12 полигон 2-й части (в разработке) |
| Табло цеха | Установленные движки, рейтинг стендов, индикаторы проверки на 10 рабочих местах ремонта |
| Набор данных | 1 000 ячеек × 4 измерения, около 20% брака, обучение 600 · проверка 200 · тест 200 (запечатан до части 2) |
| Склад движков | 7 видов машинного обучения (логистическая регрессия · дерево решений · случайный лес · градиентный бустинг · SVM · наивный Байес · k-ближайших соседей) + 2 вида нейросетей (прямого распространения · автоэнкодер), CNN и LSTM в хранении |
| Установка и обкатка | У каждого движка одна ручка, карта границ решений, матрица ошибок |
| Стенд | Сравнение 9 видов в одинаковых условиях (F1 на проверке · F1 на обучении · сохранённое значение) |
| Ремонт ①~⑩ | Карточки 01~10 = склад деталей · сборочный стол нейронов · чертёжный зал · весовая · первый запуск · комната поиска причин · стол наладки · линия притирки · участок переделки · зал выходного контроля |
| Поединок | Логистическая регрессия (5 признаков) против DFF (49 признаков): обучение и проверка делятся 10 раз, по среднему F1 и числу побед судим → **R — побеждает АбаБот** |
| Выдача | Выбор движка, анонс 2-й части |
| Указатель знаний · комплект материалов | `#kg`, `#export` (узлы 99 · связи 150 · источники 17) |

Стандартный стенд (зерно фиксировано, воспроизводится командой `node code/check_numbers.js`) — F1 на проверке: DFF 0.894 · SVM 0.828 · k-ближайших соседей 0.784 · логистическая 0.782 · бустинг 0.771 · случайный лес 0.711 · наивный Байес 0.667 · решающее дерево 0.636 · автоэнкодер 0.581.

9 движков написаны здесь, в этом репозитории (`build/engines.js`), без внешних библиотек и в упрощённом виде. Например, бустинг — не XGBoost, а небольшая реализация того же принципа.

## Парный выпуск: прибор прогноза срока службы батареи ① ядро регрессии (`regression.html`)

На тех же 1 000 ячеек строится прибор, прогнозирующий **срок службы (циклы заряда-разряда)**. Порядок разделов совпадает с частью про детектор, страницы ссылаются друг на друга.

| Раздел | Что изменилось по сравнению с выпуском о классификации |
|---|---|
| Набор данных | Средний срок службы 1 078 циклов · стандартное отклонение 92 цикла (обучение); срок службы тоже обучается в стандартизованном виде и переводится обратно в циклы для оценки |
| Склад движков | Атлас 8 моделей машинного обучения (линейная регрессия · гребневая · лассо · регрессионное дерево · случайный лес · градиентный бустинг · k-ближайших соседей · гауссовский процесс) + DFF (тождественный выход) |
| Установка и обкатка | Карта зон прогноза, график «факт–прогноз», ползунок допуска и число сильных переоценок (сильно ошибочные ячейки) |
| Стенд | Средняя ошибка на валидации (MAE, чем меньше, тем лучше) · R² · среднее ± разброс по 5 разбиениям |
| Исправления ①②⑤⑧⑨⑩ | ① проверка знака выхода (значение карточки 01 неверно во всех 4 ячейках) · ② z = −1.8 в карточке 02 верно для оценки срока · ⑤ квадратичная функция потерь и базовый уровень среднего · ⑧ функция потерь + MAE на валидации + факт–прогноз · ⑨ дообучение на 60 ячейках завода B · ⑩ эксперимент по ёмкости (MAE) |
| Поединок | Гребневая (5 признаков) против градиентного бустинга (100 деревьев), 40 и 600 ячеек с верным ответом × 10 разбиений → **C условно** (40 ячеек: гребневая 41.3 против 47.2 цикла, бустинг 0/10 · 600 ячеек: 38.0 против 29.0 цикла, бустинг 10/10) |
| Встроено (с учётом аудита) | Ползунок асимметричной цены (один цикл переоценки = k циклов недооценки), запас минимальной цены и 95%-й доверительный интервал гауссовского процесса |
| Шумовой предел | Шум формулы срока (стандартное отклонение 30 циклов) → предел средней ошибки ≈ 23.9 цикла, отмечено в наборе данных и стенде |
| Указатель знаний · комплект материалов | Узлы 103 · связи 161 · источники 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Средняя ошибка на валидации по 5 разбиениям (циклы): DFF 26.1±0.9 · гауссовский процесс 27.0±1.8 · бустинг 28.8±1.8 · случайный лес 33.0±1.6 · k-ближайших соседей 33.8±1.7 · линейная 38.0±1.6 · гребневая 38.2±1.7 · лассо 38.7±1.9 · регрессионное дерево 48.0±3.1. Разрыв между 1-м и 2-м местами (0.9 цикла) меньше разброса, поэтому читаем это как «примерно одинаково хорошо». Цифры исправлений: ⑧ MAE на валидации 23.2 цикла (эпоха 90) · ⑨ как есть 157.1 / с нуля 42.7 / полностью 27.8 / адаптер 25.9 цикла · ⑩ лучший средний MAE на валидации по 3 зёрнам — 2 скрытых слоя (31.4 цикла; 2-е место — 4 слоя, 32.7; разница в пределах разброса), 32 слоя дают обучение 10.0 / валидация 39.3 цикла.

## данные
Измерения 1 000 ячеек завода A и 400 ячеек завода B — **учебная модель**, построенная по зерну, а не реальные измерения (`build/bm.js`).

## Пересборка
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (текст) · page.style.html · page.js (скрипт страницы) · bm.js (данные и нейросеть) · engines.js (9 движков классификации) · engines_reg.js (9 движков регрессии) · reg.src.html · reg.js · common.css/common.js (общие модули) · kgx.js (указатель знаний и пакет) · sprites96.js (набор персонажей, 38 изображений).

## Рисунок
Обложки `cover_01` (детектор), `cover_01r` (прибор прогноза) и `cover_03` (фабрика производства) — **ожидают генерации**. Включена инструкция `COVER_03_battery_production_factory.md`. Инструкции `COVER_01_battery_model_factory.md` и `COVER_01r_battery_life_regressor.md`, спецификация `IMG_01_battery_model_factory.md`, статус `cover_manifest.json`.

## Источник
Карточки «AI Parameters» eeanimation (10 шт., предоставлены пользователем), Ан Сансон «Атлас моделей машинного обучения» и «Атлас нейронных сетей», Rumelhart и др. 1986, Kingma·Ba 2015, Goodfellow и др. 2016, Hu и др. 2022, Ba и др. 2016, Zhang·Sennrich 2019, Vaswani и др. 2017, Rajbhandari и др. 2020, Ouyang и др. 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson и др. 2019, (выпуск о регрессии) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Фабрика производства) Kwade и др. 2018, Goldratt·Cox 1984, Little 1961, Ahmed и др. 2016. Подробная таблица — в нижнем колонтитуле страницы.

Имена персонажей, сеттинг и изображения нельзя использовать без разрешения автора Ан Сансона.

## Тестовая лаборатория прототипов (`testlab.html`)

Лаборатория сразу под списком фабрик. Первый прототип — **станок для сортировки рыбных консервов** (многоклассовая классификация 7 видов).

- Выборка: файл Fish Market с 10-кратным увеличением (`build/fish_market_10x.csv`, 1 580 рыб). Прибор строится только на 1 422 увеличенных, 158 исходных запечатываются и используются в реальном тесте
- 34 станка: логистическая регрессия · KNN · SVC (linear · rbf) × значения параметров × 4 или 6 входов, 5-кратная перекрёстная проверка (лабораторный балл)
- 3D-испытательная линия из 12 ячеек (та же раскладка и места персонажей, что на других фабриках), 3D-рельеф уверенности классификации (Surf3D из optimization_3d_map)
- Главные цифры: лабораторный победитель SVC linear C=100 с 4 входами — перекрёстная проверка 99.2%, реальный тест 89.9%. Поединок (1-й тест подглядываем и выбираем против выбора по лабораторному баллу, 20 разбиений): среднее на 2-м аудите 90.3% против 90.5%, завышение заявленного балла +3.2 п.п. против +8.7 п.п.
- Пересборка: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Внизу списка фабрик есть карточка соседнего сайта [цементный завод](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Фабрика производства ячеек солнечных панелей (`solar.html`)

Фабрика солнечных ячеек, нацеленная на 6σ. Показывает, что распределение КПД меняется в зависимости от поставщика сырья (виртуальные поставщики A·B·C), завода (1·2), режима смен (2·3 смены), сезона (времени производства) и загрузки (70·85·100%), поэтому порог отбраковки тоже должен меняться.

- Качественный признак: КПД после светодеградации (LID) ≥ 22.40% (поясняющий стандарт). При выходном контроле учитываются только КПД до деградации и трещины EL
- Распределения: КПД нормальный (смесь 24 временных интервалов), трещины Пуассон, биномиальный брак на выборке, среднее малой выборки t — ссылка на [словарь вероятностных распределений](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Упрощённый AI-детектор (HTML): v1 = регрессия, обученная на 500 испытаниях светодеградации в базовых условиях (A · завод 2 · 3 смены · весна · 85%), порог 22.75%; v2 = учёт условий (частичное объединение)
- Главные цифры: процесс в базовых условиях 5.94σ, худшие условия (C · завод 1 · 2 смены · лето · 100%) 3.21σ, при использовании v1 как есть утечка в худших условиях около 43 000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Пересборка: `python3 build/kg_solar.py && node build/build.js` (расчётный модуль `build/solar_sim.js`)

## ⑤ Лаборатория теплового разгона батареи (`blast.html`) — расширение

3D-лаборатория взрывобезопасных испытаний, которая отталкивается от новостного случая испытания сдавливанием, сообщённого пожарными службами (MBC, 2026-11-16: при сжатии 1 300 кг заряд 100% горел пламенем, 70% — дымил, 50 и 30% не менялись). Текст новости не переводится, в качестве примера берутся только условия опыта и результаты.

- **3D-испытательная комната взрывобезопасности**: процесс идёт не на конвейере, а в одной комнате. Внутри стеклянной взрывозащитной камеры в центре гидравлический пресс (E4) давит ячейку на наковальне (E3), а члены семьи наблюдают за ней из диспетчерской за взрывостойким стеклом (E11) (оборудование E1–E12). Если дело доходит до стадии пламени: вздутие → выброс газа → **взрыв** (вспышка · огненный шар · осколки, отскакивающие от стенок камеры · ударная волна · трещины в стекле) → выбросное пламя → тушение удушением и охлаждением → вентиляция. Кнопка «демонстрация взрыва» (в журнал не попадает), замедленная съёмка, 4 точки обзора
- **CSV · Colab** (`#colab`): скачать журнал своих опытов и 4 новостные точки в CSV, пример данных `data/blast_trials_300.csv` (зерно 2026, `node code/make_blast_data.js`), словарь столбцов `data/blast_trials_dictionary.md`, блокнот `notebooks/blast_thermal_runaway_logistic.ipynb` ([открыть в Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — полное разделение · порядковая логистическая (statsmodels) · логистическая L2 с перекрёстной проверкой · таблица по заряду. Блокнот собран из исходного `.py` командой `python3 code/make_notebook.py` и включает результаты выполнения
- Модель: пропорциональная логистическая (нет < дым < пламя). Входы = заряд, давление (650 · 1 300 · 2 000 кг), форма (цилиндр · призма), температура окружающей среды. Истинная модель — **допущение**, подогнанное под направление новостей (при 80% заряде пламя около 24%)
- Ловушка: 4 новостные точки полностью разделимы → без регуляризации наклон уходит в бесконечность (1 → 6.6). Решается регуляризацией L2 и повторными опытами вблизи границы
- Поединок: Байкерботы (4 новостные точки, без регуляризации) против Дрозофилы (60 опытов + слабая регуляризация), логарифмическая потеря на 300 новых опытах 0.81 против 0.44 → F
- Таблица по заряду: 30 · 50 · 80 · 100% × доля сильных ударов × ожидаемое число пожаров на 100 000 штук в день
- Пересборка: `python3 build/kg_blast.py && node build/build.js` (расчётный модуль `build/blast_sim.js`)
- Список фабрик: на месте ⑤ — работает, добавлена площадка расширения ⑦, добавлено событие «тревога теплового разгона». Обложка `cover_06` учтена (промпт `COVER_PROMPT_06.md`)

## Об этом сайте

Страницы построены на основе учебной программы курса по ИИ в обрабатывающей промышленности. Из неё взяты «программирование», «анализ данных» и «анализ моделей», переработанные в модель фабрики для лёгкого понимания и демонстрации. Автор: Ан Сансон. На первой странице (`index.html`) есть таблица соответствия направлений программы и страниц.

Инструкции к обложкам: `COVER_PROMPTS_00_04_05.md` (первая страница, лаборатории, ④), а также существующие `COVER_01_…`, `COVER_01r_…`, `COVER_03_…`.

## События фабрик (условные)

Уведомления о событиях, таких как перегрузка, сильный нагрев или массовый брак, **на первой странице не появляются.** Они всплывают один раз на странице соответствующей фабрики, когда пользователь действием переводит условие из ложного в истинное (`build/fac_events.js`, данные `build/hub_events_data.js`). Под каждой фабрикой есть «События этой фабрики» (условие, время наступления, повторный просмотр), а на первой странице — общая таблица.

| Событие | Завод | Условие |
|---|---|---|
| Тревога перегрузки | ③ | Незавершённое производство на 7-й день > 1 500 ячеек |
| Тревога перегрева | ③ | Максимальная температура оборудования > 60 °C |
| Пик стоимости электроэнергии | ③ | Стоимость электроэнергии за день > базовая настройка × 1.1 |
| Массовый брак | ④ | Сигма выбранного условия процесса < 3.5σ |
| Новый поставщик | ④ | Выбран поставщик C |
| Передача смены | ④ | Трёхмерные часы прошли время передачи (3 смены — 06·14·22 ч, 2 смены — 08·20 ч) |
| Предательство лабораторного балла | Лаборатория | Проверка 158 рыб завершена, результат более чем на 5 п.п. ниже лабораторного балла |
| Не прошёл контроль качества пусконаладки | ① | F1 пусконаладочной проверки < 0.80 или не пройден участок технического обслуживания |
| Тревога теплового разгона | ⑤ | Сжатая ячейка достигла стадии пламени → после сцены взрыва |

## 3D-изображение на первой странице

Изображения фабрик `img/fac3d_*.webp` на карточках — снимки 3D-моделей со страниц фабрик, сделанные в безголовом браузере: `python3 code/capture_3d.py` (после сборки).

---

<a id="vi"></a>

# Nhà máy pin AI xe tự lái

Loạt giải thích phòng thí nghiệm về pin dung lượng lớn dùng cho xe tự lái (tế bào cỡ chục Ah). Mỗi nhà máy có mô hình 3D, dùng chung bố trí 12 ô và vị trí nhân vật (toàn thân). Theo kỹ năng ai-lab-explainer v1.14 ("Phòng thí nghiệm ban ngày", nền trắng) của phòng lab.

- Trang web (sau khi đăng): https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html
- Viết bởi Ahn Sangsun (Giám đốc M-Robo) · trang giới thiệu cá nhân: [www.ahnboat.xyz](https://www.ahnboat.xyz)

| Tệp | Nhà máy | Nội dung |
|---|---|---|
| `index.html` | Danh sách nhà máy | 6 ô nhà máy: ①·②·③ đang vận hành, ④·⑤·⑥ là đất dự bị |
| `classifier.html` | ① Bộ phân loại lỗi pin | Chế tạo phần động cơ mô hình phân loại — 9 động cơ trong danh mục, 10 xưởng bảo dưỡng |
| `regression.html` | ② Thiết bị dự đoán tuổi thọ pin | Chế tạo phần động cơ mô hình hồi quy — 9 động cơ hồi quy, nền nhiễu, chi phí dự đoán quá mức |
| `factory.html` | ③ Nhà máy sản xuất pin | Bộ thực hành mô phỏng 3D và tối ưu hóa 10 công đoạn tự động hoàn toàn |

## Ngôn ngữ

Loạt này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp chọn ngôn ngữ 🌐 trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mãngôn ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/how_to_make_ai_model_factory_version/index.vi.html) |
<!-- /i18n:langtable -->

## ③ Nhà máy sản xuất pin (`factory.html`)

Dây chuyền tự động hoàn toàn sản xuất tế bào (trộn → phủ → sấy → cán → cắt khe → xếp → lắp·niêm phong → bơm điện giải → hóa thành → lão hóa·kiểm tra·dán nhãn) chạy 7 ngày theo đơn vị 1 giờ (`build/fsim.js`).

- **Nhãn**: 18 giá trị cảm biến đo ở mỗi máy được ghi lên nhãn tế bào. Có thể tải CSV nhãn và nối với ①·② làm dữ liệu học.
- **Tăng sản lượng → nghẽn·lỗi**: tăng tốc độ thì hóa thành (tối đa 1,05×) thành nghẽn, sản phẩm dở dang chồng trước máy, tỷ lệ lỗi tăng e^{2(tốc độ−1)} lần. Thêm thiết bị hóa thành thì nghẽn chuyển sang lắp ráp.
- **24 giờ → nhiệt cao**: không nghỉ thì nhiệt máy tăng; từ 55 °C lỗi tăng, từ 60 °C nhãn cảm biến sai (lệch·dừng·đổi chỗ) tăng. Nhãn sai cũng làm tăng rò rỉ khi kiểm tra.
- **Tiền điện**: giá minh họa 3 mức theo giờ (95·140·210 won/kWh), tải nền 150 kW (phòng khô…), điện làm mát·kiểm chứng kép.
- **Tối ưu**: hàm mục tiêu = lợi nhuận ngày (doanh thu − nguyên liệu − rò rỉ − điện − thiết bị), ràng buộc = tỷ lệ nhãn sai ≤ 3%. Tối ưu tự động duyệt 11.440 lưới (top 10 trong 2% — đỉnh bằng phẳng).
- **Bộ thực hành**: nhiệm vụ K1 tìm nghẽn · K2 gỡ nghẽn tăng sản lượng · K3 quản lý nhiệt 24 giờ · K4 giảm tiền điện · K5 tối ưu tổng hợp (97% giá trị tối ưu tự động), phiếu ghi CSV, ghi chú cho giáo viên.
- **Đối đầu**: 16 giờ đêm (Ruồi giấm) vs 24 giờ·tốc độ 1,1×·hóa thành +1 (AbaBot) → làm mát 1 tầng thì Ruồi giấm (tỷ lệ nhãn sai AbaBot 14,8% bị loại), 2 tầng thì AbaBot → **C có điều kiện**.
- Thiết lập mặc định (16 giờ · bắt đầu lúc 6 giờ · làm mát 1 bậc): mỗi ngày 4,658 ô đạt chuẩn, tỷ lệ lỗi 2.95%, tỷ lệ ghi sai nhãn 2.48%, lợi nhuận mỗi ngày khoảng 7.97 triệu won. Mức tối ưu tự động: 24 giờ · tốc độ 1.0× · làm mát 2 bậc, khoảng 13.27 triệu won mỗi ngày (tất cả là giá trị ví dụ để minh họa).

## ① Bộ phân loại lỗi pin (`classifier.html`)


| Mục | Nội dung |
|---|---|
| Hình 3D nhà máy lắp ráp động cơ (mô hình) | 12 công đoạn: P1~P4 bộ dữ liệu → P5 quản thư viện máy học · P6 quản thư viện nơ-ron → P7 gắn động cơ → P8 bệ chạy thử → P9 bảo dưỡng ①~⑩ → P10 so sánh·chọn → P11 xuất xưởng → P12 phòng kiểm chứng phần 2 (đang thi công) |
| Bảng trạng thái nhà máy | Động cơ đã gắn, bảng xếp hạng bệ thử, đèn kiểm tra 10 xưởng bảo dưỡng |
| Bộ dữ liệu | 1.000 tế bào × 4 giá trị đo, lỗi khoảng 20%, huấn luyện 600 · kiểm chứng 200 · thử 200 (niêm phong đến phần 2) |
| Kho động cơ | Danh mục máy học 7 loại (hồi quy logistic·cây quyết định·rừng ngẫu nhiên·tăng cường gradient·SVM·Naive Bayes·k láng giềng gần) + danh mục nơ-ron 2 loại (DFF·autoencoder), CNN·LSTM để lưu |
| Gắn·chạy thử | Mỗi động cơ có một núm, bản đồ ranh giới phán định, ma trận nhầm lẫn |
| Bệ thử | So sánh 9 loại cùng điều kiện (F1 kiểm chứng · F1 huấn luyện · giá trị lưu) |
| Bảo dưỡng ①~⑩ | Thẻ 01~10 = kho linh kiện · bệ lắp nơ-ron · phòng thiết kế · phòng cân đo · khởi động đầu tiên · phòng truy nguyên · bàn chỉnh · dây chuyền chạy rà · công đoạn cải tạo · phòng kiểm tra xuất xưởng |
| Đối đầu | Hồi quy logistic (5 đầu vào) vs DFF (49 đầu vào), chia huấn luyện·kiểm chứng 10 lần, phán định bằng F1 trung bình và số lần thắng → **R AbaBot thắng** |
| Xuất xưởng | Chọn động cơ, báo trước phần 2 |
| Chỉ mục tri thức · tổng hợp | `#kg`, `#export` (nút 99 · quan hệ 150 · tài liệu 17) |

Bộ thử mặc định (cố định hạt giống, tái lập bằng `node code/check_numbers.js`) — F1 kiểm định: DFF 0.894 · SVM 0.828 · k-láng giềng gần nhất 0.784 · hồi quy logistic 0.782 · boosting 0.771 · rừng ngẫu nhiên 0.711 · Naive Bayes 0.667 · cây quyết định 0.636 · autoencoder 0.581.

9 bộ máy được tự cài đặt trong kho này (`build/engines.js`) mà không dùng thư viện ngoài, ở dạng đơn giản. Ví dụ boosting ở đây là bản nhỏ theo cùng nguyên lý, không phải XGBoost.

## Đi kèm: Thiết bị dự đoán tuổi thọ pin ① Phần động cơ (`regression.html`)

Từ cùng 1.000 ô, xây thiết bị dự đoán **tuổi thọ (số chu kỳ sạc·xả)**. Thứ tự mục giống bản bộ phân loại, hai trang liên kết với nhau.

| Mục | Những thay đổi so với bản hồi quy |
|---|---|
| Bộ dữ liệu | Tuổi thọ trung bình 1.078 chu kỳ · độ lệch chuẩn 92 chu kỳ (huấn luyện); tuổi thọ cũng được chuẩn hóa khi học và đổi ngược lại khi hiển thị điểm |
| Kho động cơ | Sổ tay 8 mô hình học máy (hồi quy tuyến tính · ridge · lasso · cây hồi quy · rừng ngẫu nhiên · gradient boosting · k-láng giềng gần nhất · quy trình Gauss) + DFF (đầu ra đồng nhất) |
| Gắn·chạy thử | Bản đồ địa hình dự đoán, hình thực tế–dự đoán, thanh trượt dung sai và số ô dự đoán quá cao (sai lệch lớn) |
| Bệ thử | Sai số trung bình trên tập kiểm định (MAE, càng thấp càng tốt) · R² · trung bình ± độ lệch qua 5 lần chia |
| Sửa ①②⑤⑧⑨⑩ | ① kiểm tra dấu đầu ra (giá trị thẻ 01 sai ở cả 4 ô) · ② z = −1.8 ở thẻ 02 là đúng về điểm tuổi thọ · ⑤ hàm mất mát bình phương và đường cơ sở trung bình · ⑧ hàm mất mát + MAE kiểm định + thực tế–dự đoán · ⑨ tinh chỉnh 60 ô nhà máy B · ⑩ thí nghiệm dung lượng (MAE) |
| Đối đầu | Ridge (5 đặc trưng) so với gradient boosting (100 cây), chia 40 ô đúng và 600 ô × 10 lần → **C có điều kiện** (40 ô: ridge 41,3 so với 47,2 chu kỳ, boosting 0/10 · 600 ô: 38,0 so với 29,0 chu kỳ, boosting 10/10) |
| Lắp đặt (đã phản ánh kiểm toán) | Thanh trượt chi phí bất đối xứng (dự báo quá 1 lần = dự báo thiếu k lần) và biên chi phí tối thiểu, khoảng dự đoán 95% của quy trình Gauss |
| Sàn nhiễu | Nhiễu trong công thức tuổi thọ (độ lệch chuẩn 30 chu kỳ) → sàn sai số trung bình ≈ 23,9 chu kỳ, hiển thị trên bộ dữ liệu và đường đo |
| Chỉ mục tri thức · tổng hợp | Nút 103 · quan hệ 161 · tài liệu 19 (`build/kg_reg.json`·`refs_reg.json`·`meta_reg.json`) |

Sai số kiểm định trung bình qua 5 lần chia (chu kỳ): DFF 26,1±0,9 · quy trình Gauss 27,0±1,8 · boosting 28,8±1,8 · rừng ngẫu nhiên 33,0±1,6 · k-láng giềng gần nhất 33,8±1,7 · tuyến tính 38,0±1,6 · ridge 38,2±1,7 · lasso 38,7±1,9 · cây hồi quy 48,0±3,1. Chênh lệch hạng 1–2 (0,9 chu kỳ) nhỏ hơn độ dao động, nên đọc là "gần như ngang nhau". Số liệu sửa: ⑧ MAE kiểm định 23,2 chu kỳ (epoch 90) · ⑨ nguyên trạng 157,1 / từ đầu 42,7 / toàn bộ 27,8 / adapter 25,9 chu kỳ · ⑩ MAE kiểm định trung bình 3 hạt giống thấp nhất ở 2 nơ-ron ẩn (31,4 chu kỳ; so với 4 nơ-ron ẩn xếp thứ hai 32,7 chu kỳ, chênh lệch nằm trong độ dao động), 32 nơ-ron ẩn: huấn luyện 10,0 / kiểm định 39,3 chu kỳ.

## Dữ liệu
1.000 ô pin (nhà máy A) và 400 ô (nhà máy B) là **mô hình minh họa** tạo bằng hạt giống, không phải số đo thực tế (`build/bm.js`).

## Tạo lại
```
python3 build/kg_defs.py       # kg.json · refs.json · meta.json
python3 build/kg_reg.py        # kg_reg.json · refs_reg.json · meta_reg.json (회귀 편)
python3 build/reg_make.py      # page.src.html → reg.src.html (회귀 편 본문)
python3 build/reg_js_make.py   # page.js → reg.js (회귀 편 스크립트)
python3 build/kg_fac.py        # kg_fac.json · refs_fac.json · meta_fac.json (배터리 생산 공장)
node build/build.js            # → classifier.html · regression.html · factory.html · index.html(공장 목록)
node code/check_numbers.js     # 기대 수치 확인 (분류)
node code/check_reg.js         # 기대 수치 확인 (회귀)
node code/check_fsim.js        # 기대 수치 확인 (배터리 생산 공장)
python3 code/browser_check.py  # (선택) 헤드리스 브라우저 점검 · PAGE=regression.html 로 회귀 편
```
`build/`: page.src.html (nội dung) · page.style.html · page.js (script trang) · bm.js (dữ liệu·mạng nơ-ron) · engines.js (9 bộ phân loại) · engines_reg.js (9 bộ hồi quy) · reg.src.html · reg.js · common.css/common.js (mô-đun chung) · kgx.js (chỉ mục tri thức·gói) · sprites96.js (38 ảnh nhân vật).

## Hình
Bìa `cover_01` (bộ phân loại) · `cover_01r` (thiết bị dự đoán) · `cover_03` (nhà máy sản xuất) đang **chờ tạo**. Bao gồm chỉ dẫn `COVER_03_battery_production_factory.md`. Chỉ dẫn `COVER_01_battery_model_factory.md`·`COVER_01r_battery_life_regressor.md`, đặc tả `IMG_01_battery_model_factory.md`, tình trạng `cover_manifest.json`.

## Nguồn
Bộ thẻ 10 "AI Parameters" của eeanimation (do người dùng cung cấp), "Sổ tay mô hình học máy" và "Sổ tay mạng nơ-ron" của Ahn Sangsun, Rumelhart và cộng sự 1986, Kingma·Ba 2015, Goodfellow và cộng sự 2016, Hu và cộng sự 2022, Ba và cộng sự 2016, Zhang·Sennrich 2019, Vaswani và cộng sự 2017, Rajbhandari và cộng sự 2020, Ouyang và cộng sự 2022, Prechelt 1998, Breiman 2001, Friedman 2001, Cortes·Vapnik 1995, Severson và cộng sự 2019, (bản hồi quy) Hoerl·Kennard 1970, Tibshirani 1996, Rasmussen·Williams 2006. (Nhà máy sản xuất) Kwade và cộng sự 2018, Goldratt·Cox 1984, Little 1961, Ahmed và cộng sự 2016. Bảng chi tiết ở chân trang.

Tên nhân vật, thiết lập và hình ảnh thuộc quyền tác giả của Ahn Sangsun, không được sử dụng nếu không có sự cho phép.

## Phòng thí nghiệm thử nguyên mẫu (`testlab.html`)

Phòng thí nghiệm ngay dưới danh sách nhà máy. Nguyên mẫu đầu tiên là **thiết bị phân loại cá đóng hộp** (phân loại đa lớp 7 loài).

- Mẫu: tệp Fish Market tăng cường 10 lần (`build/fish_market_10x.csv`, 1.580 con). Chỉ dựng thiết bị từ 1.422 con đã tăng cường, 158 con gốc được niêm phong để kiểm tra thực tế
- 34 thiết bị: hồi quy logistic · KNN · SVC (linear · rbf) × giá trị cài đặt × 4/6 đầu vào, kiểm định chéo 5 lớp (điểm phòng lab)
- Đường thử 3D 12 ô (cùng bố cục và chỗ nhân vật như các nhà máy khác), bản đồ địa hình 3D độ tin cậy phán quyết (Surf3D của optimization_3d_map)
- Số liệu chính: SVC linear C=100 với 4 đầu vào đứng đầu theo điểm phòng lab — kiểm định chéo 99,2%, kiểm tra thực tế 89,9%. Đối đầu (nhìn trước bài thi 1 và chọn vs chọn theo điểm phòng lab, chia đôi 20 lần): kiểm tra 2 trung bình 90,3% vs 90,5%, độ thổi phồng điểm báo cáo 3,2%p vs 8,7%p
- Tạo lại: `python3 code/fish_lab.py && python3 build/kg_test.py && node build/build.js`

Ở cuối danh sách nhà máy có thẻ trang láng giềng [nhà máy xi măng bên cạnh](https://adminmrobo.github.io/smart_factory_world/cement/) (Smart Factory World).

## ④ Nhà máy sản xuất tế bào pin mặt trời (`solar.html`)

Nhà máy tế bào pin mặt trời hướng tới 6 sigma. Cho thấy phân bố hiệu suất tế bào thay đổi theo nhà cung cấp nguyên liệu (công ty giả định A·B·C), nhà máy (1·2), ca làm việc (2·3 ca), mùa sản xuất và sản lượng (hiệu suất vận hành 70·85·100%), nên ngưỡng phán định lỗi cũng phải thay đổi.

- Đặc tính chất lượng: hiệu suất sau suy giảm ánh sáng (LID) ≥ 22,40% (quy cách minh họa). Kiểm tra xuất xưởng chỉ dùng hiệu suất trước suy giảm và vết nứt EL
- Phân bố: hiệu suất chuẩn (hỗn hợp 24 khung giờ), số vết nứt Poisson, tỷ lệ lỗi mẫu nhị thức, trung bình mẫu nhỏ t — liên kết [từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)
- Bộ phán định AI đơn giản (HTML): v1 = hồi quy học từ 500 thử nghiệm suy giảm ánh sáng ở điều kiện chuẩn (A·nhà máy 2·3 ca·mùa xuân·85%) + ngưỡng 22,75%, v2 = nhận biết điều kiện (gộp bán phần)
- Số liệu chính: công đoạn điều kiện chuẩn 5.94σ, điều kiện tệ nhất (C·Nhà máy 1·2 ca·mùa hè·100%) 3.21σ, thất thoát tệ nhất khi dùng nguyên v1 khoảng 43,000 DPMO
- Đối đầu (18 ô quý mùa hè): 60 nhãn → hòa (2.68 tỷ vs 2.70 tỷ, gộp một phần 2.47 tỷ), 600 nhãn → thắng theo điều kiện (1.17 tỷ vs 2.62 tỷ) → C có điều kiện
- Tạo lại: `python3 build/kg_solar.py && node build/build.js` (mô-đun tính toán `build/solar_sim.js`)

## ⑤ Phòng thí nghiệm thử nổ pin nhiệt (`blast.html`) — mở rộng

Phòng thí nghiệm chống nổ 3D lấy bản tin về thí nghiệm ép của cơ quan phòng cháy chữa cháy (MBC, 2026-11-16: ép bằng 1,300 kg thì chỉ mức sạc 100% bốc lửa, 70% ra khói, 50·30% không thay đổi) làm điểm xuất phát. Không chép lại câu chữ của bản tin, chỉ dùng điều kiện và kết quả thí nghiệm làm ví dụ.

- **Phòng thử nổ 3D**: diễn ra trong một căn phòng, không phải trên băng chuyền. Trong buồng thủy tinh chịu nổ ở giữa, máy ép thủy lực (E4) ép tế bào trên đe (E3), mọi người quan sát sau kính chịu nổ phòng điều khiển (E11) (thiết bị E1~E12). Nếu tới giai đoạn cháy: phồng → xịt khí → **nổ** (chớp sáng·quả cầu lửa·mảnh vỡ bật khỏi thành buồng·sóng xung kích·kính nứt) → lửa phụt → dập tắt do ngạt·làm nguội → thông gió. Nút "trình diễn nổ" (không ghi vào nhật ký), chậm chuyển động, 4 góc nhìn.
- **CSV · Colab** (`#colab`): tải CSV nhật ký thí nghiệm của bạn và 4 điểm tin tức, dữ liệu mẫu `data/blast_trials_300.csv` (hạt giống 2026, `node code/make_blast_data.js`), từ điển cột `data/blast_trials_dictionary.md`, sổ tay `notebooks/blast_thermal_runaway_logistic.ipynb` ([mở trong Colab](https://colab.research.google.com/github/adminmrobo/how_to_make_ai_model_factory_version/blob/main/notebooks/blast_thermal_runaway_logistic.ipynb)) — tách hoàn toàn · logistic thứ tự (statsmodels) · logistic L2 kiểm định chéo · bảng theo mức sạc. Sổ tay được tạo từ `.py` gốc bằng `python3 code/make_notebook.py` và kèm cả kết quả chạy.
- Mô hình: logistic tỷ lệ odds tỉ lệ (không có<khói<lửa). Đầu vào = mức sạc, áp lực (650·1,300·2,000 kg), hình dạng (trụ·hộp), nhiệt độ môi trường. Mô hình thật là **giả định** theo hướng của bản tin (80% bốc lửa khoảng 24%)
- Bẫy: 4 điểm tin tức phân tách hoàn toàn → khớp không chính quy hóa làm hệ số tăng vô hạn (1→6,6). Giải quyết bằng chính quy hóa L2 và thí nghiệm lặp gần ranh giới.
- Đối đầu: Bảng số (4 điểm tin tức, không chính quy hóa) vs Ruồi giấm (60 thí nghiệm + chính quy hóa nhẹ), mất mát log trên 300 thí nghiệm mới 0,81 vs 0,44 → F
- Bảng mức sạc: 30·50·80·100% × tỷ lệ va đập mạnh × số ca cháy dự kiến trong 100.000 kiện mỗi ngày
- Tạo lại: `python3 build/kg_blast.py && node build/build.js` (mô-đun tính toán `build/blast_sim.js`)
- Danh sách nhà máy: vận hành ở vị trí ⑤, thêm khu đất mở rộng ⑦, thêm sự kiện "Cảnh báo nhiệt thoát". Phản ánh bìa `cover_06` (lời nhắc `COVER_PROMPT_06.md`)

## Về trang web này

Dựa trên giáo trình dùng trong khóa học AI sản xuất, trang này tái cấu trúc phần "lập trình", "phân tích dữ liệu" và "phân tích mô hình" thành mô hình nhà máy để dễ hiểu và minh họa. Tác giả: Ahn Sangsun. Trang đầu (`index.html`) có bảng đối chiếu nhánh giáo trình và các trang.

Chỉ dẫn vẽ bìa: `COVER_PROMPTS_00_04_05.md` (trang đầu·phòng lab·④), các `COVER_01_…`, `COVER_01r_…`, `COVER_03_…` hiện có.

## Sự kiện nhà máy (có điều kiện)

Thông báo sự kiện như quá tải, nhiệt độ cao, lỗi hàng loạt **không hiện ở trang đầu.** Khi vào trang nhà máy và người dùng thao tác làm điều kiện **chuyển từ sai sang đúng**, thông báo hiện một lần (`build/fac_events.js`, dữ liệu `build/hub_events_data.js`). Dưới mỗi trang nhà máy có "Sự kiện của nhà máy này" (điều kiện, thời điểm xảy ra, xem lại), trang đầu có bảng hướng dẫn tổng.

| Sự kiện | Nhà máy | Điều kiện |
|---|---|---|
| Cảnh báo quá tải | ③ | Hàng bán thành phẩm cuối ngày 7 > 1.500 ô |
| Cảnh báo nhiệt cao | ③ | Nhiệt độ máy cao nhất > 60 °C |
| Đỉnh tiền điện | ③ | Tiền điện một ngày > cài đặt cơ bản × 1,1 |
| Lỗi hàng loạt | ④ | Sigma quy trình điều kiện đã chọn < 3,5σ |
| Nhà cung cấp mới | ④ | Chọn nhà cung cấp C |
| Bàn giao ca | ④ | Đồng hồ 3D qua giờ bàn giao (3 ca 06·14·22h, 2 ca 08·20h) |
| Sự phản bội của điểm phòng lab | Phòng lab | Kiểm tra xong 158 con, thấp hơn điểm phòng lab hơn 5%p |
| Không đạt QC chạy thử | ① | F1 kiểm định chạy thử < 0,80 hoặc không đạt xưởng bảo trì |
| Cảnh báo nhiệt thoát | ⑤ | Tế bào ép ở giai đoạn cháy → sau cảnh nổ |

## Hình 3D trang đầu

Hình `img/fac3d_*.webp` trên thẻ nhà máy là ảnh chụp mô hình 3D của từng trang nhà máy bằng trình duyệt không giao diện: `python3 code/capture_3d.py` (chạy sau khi build).
