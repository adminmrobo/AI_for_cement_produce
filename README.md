**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AI를 활용한 시멘트 공정 최적화

시멘트 공장의 데이터로 품질을 미리 맞히고, 그 답을 믿어도 되는지 따지고, 단가를 붙여 가장 알맞은 운전을 찾는 강의의 주차별 인터랙티브 해설 페이지입니다. 박사·조수(하루)·초파리 연구원·주판봇이 진행합니다.

**▶ 바로 보기:** https://adminmrobo.github.io/AI_for_cement_produce/

글 · 안상선 ((주)M-Robo 대표) · Ahn Sangsun

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 첫 화면 — 주차별 공장 부지

첫 화면(`index.html`)은 흰 배경 위에 **15개 공장 부지**를 3 × 5(또는 4 × 4) 격자로 놓은 3D 지도입니다. 한 주에 공장 하나이고, 건물 모양은 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)의 3D 공장에서 가져왔습니다. 부지를 누르면 그 주차의 주제와 해설 페이지 링크가 뜹니다. 4 × 4 배치에서는 16번째 부지가 공장 정문(공장 World 전체 보기)입니다.

| 주차 | 공장 | 주차 | 공장 | 주차 | 공장 |
|---|---|---|---|---|---|
| 1 | 사일로·출하 | 6 | 원료·배합장(주판봇) | 11 | 관제실(위험) |
| 2 | 관제실 | 7 | 평가동(중간) | 12 | 굴뚝·대체연료 |
| 3 | 원료·배합장 | 8 | 가마(소성) | 13 | AI 에이전트 차고 |
| 4 | 품질 시험실 | 9 | 냉각기·소프트센서 | 14 | 관제실(보고) |
| 5 | 시멘트 분쇄기 | 10 | 예열탑·버너 | 15 | 평가동(기말) |

새 장을 올리면 `index.html` 아래쪽 스크립트의 `PLOTS` 목록에서 그 주차의 `st`를 `'open'`으로 바꾸고 `url`·`go`를 넣습니다.

## 강의 계획

| 주차 | 강의 주제 | 부제 | 주요 내용 | 해설 페이지 |
|---|---|---|---|---|
| 1주 | 제조 데이터 분석 개론 — 비용과 품질의 상충 구조 | 이 과목의 질문 | 상충 관계의 정식화 · 세 모듈 개관 · 데이터셋 소개 · 분석 환경 첫 실행 | [3D 공장](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2주 | 분석 환경 구축과 생성형 AI 활용 기초 | 도구 준비와 에러 대처 | 클라우드 실행 환경의 구조 · 오류 유형별 대처 절차 · 생성형 AI를 이용한 디버깅 | 준비 중 |
| 3주 | 지도학습 회귀 모델의 이해와 적용 | 첫 예측 모델 | 입력·출력 변수 정의 · 부스팅 트리 회귀 · 성능 지표(RMSE, R²) 해석 | 준비 중 |
| 4주 | 데이터 분할·과적합과 모델 검증 방법론 | 이걸 믿어도 되나 | 학습·검증·시험 분할 · 과적합 · 데이터 누수 · 그룹 단위 분할과 성능 재평가 · 실습: 예시 데이터(생선 시장)로 머신러닝 기초 분류 모델 — 2종·3종·전체 | [실습자료](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5주 | 설명가능 AI를 활용한 변수 중요도 분석 | 무엇이 강도를 정하나 | SHAP 기여도 분해 · 파생 변수 생성 · 중요도와 인과의 구분 · 확인 카드 A · 실습: 4주에 이어 예시 데이터 분류 모델 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6주 | 비용함수 설계와 제약조건 하 최적화 | 값을 붙이면 답이 달라진다 | 목적함수 정의 · 단가 반영 원가 산출 · 목표 성능 제약 하 최소 원가 탐색 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7주 | **중간 평가 — 실습 결과 분석 보고서** | — | 과제 안내 및 배점 설명 · Take home 제출 | — |
| 8주 | 공정 시계열 데이터의 시차 구조와 전처리 | 결과가 늦게 나오는 문제 | 표본 주기 불일치 · 공정 지연(약 37분) · 시차 탐색 · 비정상 운전 구간 식별 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9주 | 소프트센서 구현과 시계열 검증 설계 | 품질 예측 모델 만들기 | 시차 변수 생성 · 정지 구간 제외 · 시간 순서 분할 대 무작위 분할 비교 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10주 | 공정 변수 요인 분석과 경제성 평가 | 연료를 얼마나 줄일 수 있나 | 요인 기여도 순위 · 연료 절감 시나리오 예측 · 비용 환산 · 산업 평균 대조 · 확인 카드 C | 준비 중 |
| 11주 | 위험 기반 의사결정과 최적 운전점 도출 | 경계선 찾기 | 불량 발생 확률 추정 · 기대손실 산출 · 절감액-손실 균형점 · 허용 위험별 권고안 | 준비 중 |
| 12주 | 대체연료 적용의 다목적 상충 분석 | 폐자원 연료 | 대체율 구간별 생산량·품질 비교 · 공개 배출 데이터 수집 및 시각화 · 확인 카드 B | 준비 중 |
| 13주 | AI 모델 계열별 특성과 산업 적용 타당성 평가 | 기술 총괄 | 합성곱 신경망 · 이상 탐지 · 시계열 딥러닝 · 강화학습 · 상용 자동운전 패키지 · 도입 판단 체크리스트 | 준비 중 |
| 14주 | 대규모 언어모델을 활용한 분석 보고 자동화 | 생성형 AI 활용과 마무리 | 프롬프트 구성 · 보고서 초안 생성 · 사실 검증 절차 · 기말 과제 구성 점검 | 준비 중 |
| 15주 | **기말 평가 — 실습 결과 분석 보고서** | — | 과제 안내 및 배점 설명 · Take home 제출 | — |

## 4·5주 실습자료 — 예시 데이터로 배우는 머신러닝 기초 모델

예시 데이터(생선 시장)로 생선의 무게·길이·높이·두께를 보고 종류를 맞히는 분류 모델을 만듭니다. 4주와 5주에 걸쳐 ① → ② → ③ 순서로 진행합니다.

| 순서 | 실습 | 무엇을 맞히나 | Colab |
|---|---|---|---|
| ① | 분류 모델 — 2종류 | 두 종류 중 어느 쪽인지 (이진 분류) | [열기](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 분류 모델 — 3종류 | 세 종류 중 어느 것인지 (다중 분류) | [열기](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 분류 모델 — 전체 | 데이터에 있는 모든 생선 종류 | [열기](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 실습 데이터: `fish_market_full.csv` (수업 제공) — Colab에서 데이터를 올리라는 칸이 나오면 이 파일을 선택합니다.
- Colab 링크를 열고 [파일] → [드라이브에 사본 저장]으로 내 사본을 만든 뒤 실행합니다.

## 폴더 구성

| 폴더 | 내용 | 옛 저장소 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 「시멘트 품질, AI로 미리 본다」 — 해설 페이지, 실습 데이터(`data/`), 그림(`img/`), 그림 명세(`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 「무엇이 강도를 정하고, 얼마에 만들 것인가」 — 해설 페이지, 그림(`img/`), 그림 명세(`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 「온도를 바꿨는데, 품질은 왜 나중에 달라질까?」 — 비전공자판 해설, 실습 데이터(`data/`), 실습 가이드 수정본·그림 명세(`docs/`), **8·9주 통합 실습 노트북**(`cement_time_lag_softsensor_lab.ipynb`·`.py`, 데이터 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 「시험 결과를 기다리지 않고 품질을 알 수 있을까?」 — 비전공자판 해설, 그림 명세(`docs/`) | — |

수업 전체의 공장 지도는 별도 저장소 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world)의 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)입니다 — 3D 공장에서 가마의 37분 지연, 정지·재가동, 소프트센서 예측(ch08·ch09)을 재생합니다.

각 장 폴더 안의 `README.md`에 그 장의 목차와 구성이 있습니다. 새 장은 `chNN_영문이름/` 폴더로 추가하고, 맨 위 `index.html`의 강의 계획 표에서 해당 주차의 "준비 중"을 링크로 바꿉니다.

## 게시

Settings → Pages → Branch `main` / `/(root)`로 두면 https://adminmrobo.github.io/AI_for_cement_produce/ 에서 열립니다.

## 저작권

캐릭터 이름·설정·그림 © 안상선. 허락 없이 사용할 수 없습니다. 캐릭터 원본: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). 시멘트 기초 설명은 삼표그룹 블로그 「건축재료학개론 – 시멘트편」(2022)이 다루는 주제를 따라 일반 교과서 지식으로 풀어 썼습니다. 실습 데이터·단가는 교육용 가상값입니다.

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

첫 화면(`index.html`)은 흰 배경 위에 **15개 공장 부지**를 3 × 5(또는 4 × 4) 격자로 놓은 3D 지도입니다. 한 주에 공장 하나이고, 건물 모양은 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)의 3D 공장에서 가져왔습니다. 부지를 누르면 그 주차의 주제와 해설 페이지 링크가 뜹니다. 4 × 4 배치에서는 16번째 부지가 공장 정문(공장 World 전체 보기)입니다.

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

첫 화면(`index.html`)은 흰 배경 위에 **15개 공장 부지**를 3 × 5(또는 4 × 4) 격자로 놓은 3D 지도입니다. 한 주에 공장 하나이고, 건물 모양은 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)의 3D 공장에서 가져왔습니다. 부지를 누르면 그 주차의 주제와 해설 페이지 링크가 뜹니다. 4 × 4 배치에서는 16번째 부지가 공장 정문(공장 World 전체 보기)입니다.

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

첫 화면(`index.html`)은 흰 배경 위에 **15개 공장 부지**를 3 × 5(또는 4 × 4) 격자로 놓은 3D 지도입니다. 한 주에 공장 하나이고, 건물 모양은 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)의 3D 공장에서 가져왔습니다. 부지를 누르면 그 주차의 주제와 해설 페이지 링크가 뜹니다. 4 × 4 배치에서는 16번째 부지가 공장 정문(공장 World 전체 보기)입니다.

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

첫 화면(`index.html`)은 흰 배경 위에 **15개 공장 부지**를 3 × 5(또는 4 × 4) 격자로 놓은 3D 지도입니다. 한 주에 공장 하나이고, 건물 모양은 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)의 3D 공장에서 가져왔습니다. 부지를 누르면 그 주차의 주제와 해설 페이지 링크가 뜹니다. 4 × 4 배치에서는 16번째 부지가 공장 정문(공장 World 전체 보기)입니다.

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

첫 화면(`index.html`)은 흰 배경 위에 **15개 공장 부지**를 3 × 5(또는 4 × 4) 격자로 놓은 3D 지도입니다. 한 주에 공장 하나이고, 건물 모양은 [시멘트 공장 World](https://adminmrobo.github.io/smart_factory_world/cement/)의 3D 공장에서 가져왔습니다. 부지를 누르면 그 주차의 주제와 해설 페이지 링크가 뜹니다. 4 × 4 배치에서는 16번째 부지가 공장 정문(공장 World 전체 보기)입니다.

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

The first screen (`index.html`) is a 3D map with a white background, placing **15 factory sites** in a 3 × 5 (or 4 × 4) grid. One factory per week, and the building models come from the 3D factory in the [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Tapping a site shows that week's topic and a link to its explanation page. In the 4 × 4 layout, the 16th site is the factory gate (view of the whole Factory World).

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

The first screen (`index.html`) is a 3D map with a white background, placing **15 factory sites** in a 3 × 5 (or 4 × 4) grid. One factory per week, and the building models come from the 3D factory in the [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Tapping a site shows that week's topic and a link to its explanation page. In the 4 × 4 layout, the 16th site is the factory gate (view of the whole Factory World).

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

The first screen (`index.html`) is a 3D map with a white background, placing **15 factory sites** in a 3 × 5 (or 4 × 4) grid. One factory per week, and the building models come from the 3D factory in the [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Tapping a site shows that week's topic and a link to its explanation page. In the 4 × 4 layout, the 16th site is the factory gate (view of the whole Factory World).

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

The first screen (`index.html`) is a 3D map with a white background, placing **15 factory sites** in a 3 × 5 (or 4 × 4) grid. One factory per week, and the building models come from the 3D factory in the [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Tapping a site shows that week's topic and a link to its explanation page. In the 4 × 4 layout, the 16th site is the factory gate (view of the whole Factory World).

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

The first screen (`index.html`) is a 3D map with a white background, placing **15 factory sites** in a 3 × 5 (or 4 × 4) grid. One factory per week, and the building models come from the 3D factory in the [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Tapping a site shows that week's topic and a link to its explanation page. In the 4 × 4 layout, the 16th site is the factory gate (view of the whole Factory World).

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

The first screen (`index.html`) is a 3D map with a white background, placing **15 factory sites** in a 3 × 5 (or 4 × 4) grid. One factory per week, and the building models come from the 3D factory in the [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Tapping a site shows that week's topic and a link to its explanation page. In the 4 × 4 layout, the 16th site is the factory gate (view of the whole Factory World).

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

首页（`index.html`）是白色背景上以3 × 5（或4 × 4）网格排列的**15个工厂地块**的3D地图。每周对应一座工厂，建筑造型取自[水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)的3D工厂。点击地块会弹出该周的主题及解说页面链接。在4 × 4布局中，第16个地块是工厂大门（查看完整的工厂 World）。

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

首页（`index.html`）是白色背景上以3 × 5（或4 × 4）网格排列的**15个工厂地块**的3D地图。每周对应一座工厂，建筑造型取自[水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)的3D工厂。点击地块会弹出该周的主题及解说页面链接。在4 × 4布局中，第16个地块是工厂大门（查看完整的工厂 World）。

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

首页（`index.html`）是白色背景上以3 × 5（或4 × 4）网格排列的**15个工厂地块**的3D地图。每周对应一座工厂，建筑造型取自[水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)的3D工厂。点击地块会弹出该周的主题及解说页面链接。在4 × 4布局中，第16个地块是工厂大门（查看完整的工厂 World）。

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

首页（`index.html`）是白色背景上以3 × 5（或4 × 4）网格排列的**15个工厂地块**的3D地图。每周对应一座工厂，建筑造型取自[水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)的3D工厂。点击地块会弹出该周的主题及解说页面链接。在4 × 4布局中，第16个地块是工厂大门（查看完整的工厂 World）。

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

首页（`index.html`）是白色背景上以3 × 5（或4 × 4）网格排列的**15个工厂地块**的3D地图。每周对应一座工厂，建筑造型取自[水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)的3D工厂。点击地块会弹出该周的主题及解说页面链接。在4 × 4布局中，第16个地块是工厂大门（查看完整的工厂 World）。

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

首页（`index.html`）是白色背景上以3 × 5（或4 × 4）网格排列的**15个工厂地块**的3D地图。每周对应一座工厂，建筑造型取自[水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)的3D工厂。点击地块会弹出该周的主题及解说页面链接。在4 × 4布局中，第16个地块是工厂大门（查看完整的工厂 World）。

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

最初の画面（`index.html`）は白い背景の上に**15の工場敷地**を3 × 5（または4 × 4）の格子で並べた3D地図です。1週に工場が一つで、建物の形は[セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/)の3D工場から取りました。敷地を押すと、その週のテーマと解説ページへのリンクが出ます。4 × 4配置では16番目の敷地が工場の正門（工場 World全体を見る）です。

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

最初の画面（`index.html`）は白い背景の上に**15の工場敷地**を3 × 5（または4 × 4）の格子で並べた3D地図です。1週に工場が一つで、建物の形は[セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/)の3D工場から取りました。敷地を押すと、その週のテーマと解説ページへのリンクが出ます。4 × 4配置では16番目の敷地が工場の正門（工場 World全体を見る）です。

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

最初の画面（`index.html`）は白い背景の上に**15の工場敷地**を3 × 5（または4 × 4）の格子で並べた3D地図です。1週に工場が一つで、建物の形は[セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/)の3D工場から取りました。敷地を押すと、その週のテーマと解説ページへのリンクが出ます。4 × 4配置では16番目の敷地が工場の正門（工場 World全体を見る）です。

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

最初の画面（`index.html`）は白い背景の上に**15の工場敷地**を3 × 5（または4 × 4）の格子で並べた3D地図です。1週に工場が一つで、建物の形は[セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/)の3D工場から取りました。敷地を押すと、その週のテーマと解説ページへのリンクが出ます。4 × 4配置では16番目の敷地が工場の正門（工場 World全体を見る）です。

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

最初の画面（`index.html`）は白い背景の上に**15の工場敷地**を3 × 5（または4 × 4）の格子で並べた3D地図です。1週に工場が一つで、建物の形は[セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/)の3D工場から取りました。敷地を押すと、その週のテーマと解説ページへのリンクが出ます。4 × 4配置では16番目の敷地が工場の正門（工場 World全体を見る）です。

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

最初の画面（`index.html`）は白い背景の上に**15の工場敷地**を3 × 5（または4 × 4）の格子で並べた3D地図です。1週に工場が一つで、建物の形は[セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/)の3D工場から取りました。敷地を押すと、その週のテーマと解説ページへのリンクが出ます。4 × 4配置では16番目の敷地が工場の正門（工場 World全体を見る）です。

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

Birinchi sahifa (`index.html`) oq fon ustida **15 ta zavod maydonini** 3 × 5 (yoki 4 × 4) panjarada joylashtirgan 3D xaritadir. Har hafta bitta zavod bor, bino shakli [sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) dagi 3D zavoddan olingan. Maydonni bossangiz, o‘sha haftaning mavzusi va izohli sahifa havolasi chiqadi. 4 × 4 joylashuvda 16-maydon zavod darvozasi (butun zavod World ko‘rinishi).

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

Birinchi sahifa (`index.html`) oq fon ustida **15 ta zavod maydonini** 3 × 5 (yoki 4 × 4) panjarada joylashtirgan 3D xaritadir. Har hafta bitta zavod bor, bino shakli [sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) dagi 3D zavoddan olingan. Maydonni bossangiz, o‘sha haftaning mavzusi va izohli sahifa havolasi chiqadi. 4 × 4 joylashuvda 16-maydon zavod darvozasi (butun zavod World ko‘rinishi).

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

Birinchi sahifa (`index.html`) oq fon ustida **15 ta zavod maydonini** 3 × 5 (yoki 4 × 4) panjarada joylashtirgan 3D xaritadir. Har hafta bitta zavod bor, bino shakli [sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) dagi 3D zavoddan olingan. Maydonni bossangiz, o‘sha haftaning mavzusi va izohli sahifa havolasi chiqadi. 4 × 4 joylashuvda 16-maydon zavod darvozasi (butun zavod World ko‘rinishi).

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

Birinchi sahifa (`index.html`) oq fon ustida **15 ta zavod maydonini** 3 × 5 (yoki 4 × 4) panjarada joylashtirgan 3D xaritadir. Har hafta bitta zavod bor, bino shakli [sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) dagi 3D zavoddan olingan. Maydonni bossangiz, o‘sha haftaning mavzusi va izohli sahifa havolasi chiqadi. 4 × 4 joylashuvda 16-maydon zavod darvozasi (butun zavod World ko‘rinishi).

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

Birinchi sahifa (`index.html`) oq fon ustida **15 ta zavod maydonini** 3 × 5 (yoki 4 × 4) panjarada joylashtirgan 3D xaritadir. Har hafta bitta zavod bor, bino shakli [sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) dagi 3D zavoddan olingan. Maydonni bossangiz, o‘sha haftaning mavzusi va izohli sahifa havolasi chiqadi. 4 × 4 joylashuvda 16-maydon zavod darvozasi (butun zavod World ko‘rinishi).

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

Birinchi sahifa (`index.html`) oq fon ustida **15 ta zavod maydonini** 3 × 5 (yoki 4 × 4) panjarada joylashtirgan 3D xaritadir. Har hafta bitta zavod bor, bino shakli [sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) dagi 3D zavoddan olingan. Maydonni bossangiz, o‘sha haftaning mavzusi va izohli sahifa havolasi chiqadi. 4 × 4 joylashuvda 16-maydon zavod darvozasi (butun zavod World ko‘rinishi).

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

Màn hình đầu tiên (`index.html`) là bản đồ 3D với **15 khu đất nhà máy** xếp thành lưới 3 × 5 (hoặc 4 × 4) trên nền trắng. Mỗi tuần một nhà máy, và hình dạng tòa nhà lấy từ nhà máy 3D của [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Nhấn vào một khu đất sẽ hiện chủ đề tuần đó và liên kết trang giải thích. Với bố cục 4 × 4, khu đất thứ 16 là cổng nhà máy (xem toàn bộ Factory World).

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.

---

<a id="en"></a>

# AI-based cement process optimization

A week-by-week interactive explainer for the course, in which cement plant data is used to predict quality in advance, to test whether those predictions can be trusted, and to find the most suitable operation once unit costs are attached. Hosted by the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot.

**▶ Open:** https://adminmrobo.github.io/AI_for_cement_produce/index.en.html

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. Opening a translated URL keeps you there.
- Append `?lang=en` (or another code) to the URL to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Front page — weekly factory sites

Màn hình đầu tiên (`index.html`) là bản đồ 3D với **15 khu đất nhà máy** xếp thành lưới 3 × 5 (hoặc 4 × 4) trên nền trắng. Mỗi tuần một nhà máy, và hình dạng tòa nhà lấy từ nhà máy 3D của [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Nhấn vào một khu đất sẽ hiện chủ đề tuần đó và liên kết trang giải thích. Với bố cục 4 × 4, khu đất thứ 16 là cổng nhà máy (xem toàn bộ Factory World).

| Week | Factory | Week | Factory | Week | Factory |
|---|---|---|---|---|---|
| 1 | Silo & dispatch | 6 | Raw material & blending (AbaBot) | 11 | Control room (risk) |
| 2 | Control room | 7 | Evaluation building (midterm) | 12 | Stack & alternative fuel |
| 3 | Raw material & blending | 8 | Kiln (clinkering) | 13 | AI agent garage |
| 4 | Quality testing lab | 9 | Cooler & soft sensor | 14 | Control room (reporting) |
| 5 | Cement mill | 10 | Preheater tower & burner | 15 | Evaluation building (final) |

To add a new chapter, in the script at the bottom of `index.html`, change that week's `st` in the `PLOTS` list to `'open'` and add `url` and `go`.

## Course schedule

| Week | Lecture topic | Subtitle | Main content | Commentary page |
|---|---|---|---|---|
| Week 1 | Introduction to Manufacturing Data Analysis — The Cost–Quality Trade-off | The question of this course | Formalizing the trade-off · overview of three modules · introduction to the dataset · first run of the analysis environment | [3D factory](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Week 2 | Setting up the analysis environment and foundations of generative AI | Tool setup and error handling | Structure of the cloud execution environment · handling procedures by error type · debugging using generative AI | In preparation |
| Week 3 | Understanding and applying supervised regression models | First prediction model | Defining input and output variables · gradient boosting tree regression · interpreting performance metrics (RMSE, R²) | In preparation |
| Week 4 | Data splitting, overfitting, and model validation methodology | Can we trust this? | Train/validation/test split · overfitting · data leakage · group-wise splitting and re-evaluating performance · practice: basic machine learning classification models on example data (fish market) — 2 classes, 3 classes, all | [Practice materials](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Week 5 | Variable importance analysis with explainable AI | What sets the strength? | SHAP contribution decomposition · derived variable creation · distinguishing importance from causation · check card A · practice: example-data classification model, continued from Week 4 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Week 6 | Cost function design and optimization under constraints | Assigning values changes the answer | Defining the objective function · cost calculation with unit prices · searching for minimum cost under target performance constraints | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Week 7 | **Midterm — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |
| Week 8 | Lag structure and preprocessing of process time-series data | the problem of results arriving late | Sampling-period mismatch · process delay (about 37 minutes) · lag search · identifying abnormal operating intervals | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Week 9 | Implementing soft sensors and designing time-series validation | Building a quality prediction model | Creating lagged variables · excluding stoppage intervals · comparing time-ordered split vs random split | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Week 10 | Process-variable factor analysis and economic evaluation | How much fuel can we save? | Factor contribution ranking · fuel-saving scenario prediction · conversion to cost · comparison with industry averages · confirmation card C | In preparation |
| Week 11 | Risk-based decision making and deriving the optimal operating point | Finding the boundary line | Estimating defect probability · calculating expected loss · balance point of savings vs loss · recommendations by allowable risk | In preparation |
| Week 12 | Multi-objective trade-off analysis of alternative fuel adoption | Waste fuel | Comparing output and quality by substitution-rate interval · collecting and visualizing public emission data · confirmation card B | In preparation |
| Week 13 | Evaluating AI model families and feasibility for industrial application | Overall technology summary | Convolutional neural networks · anomaly detection · time-series deep learning · reinforcement learning · commercial autonomous operation packages · adoption checklist | In preparation |
| Week 14 | Automating analysis reports with large language models | Use of generative AI and wrap-up | Prompt design · drafting reports · fact-checking procedures · reviewing the final assignment structure | In preparation |
| Week 15 | **Final exam — practical results analysis report** | — | Assignment guidance and explanation of grading · take-home submission | — |

## Weeks 4–5 practice materials — basic machine learning models with example data

Using example data (fish market), you build classification models that identify a fish's species from its weight, length, height, and thickness. Work through ① → ② → ③ in order across Weeks 4 and 5.

| Order | Practice | What it predicts | Colab |
|---|---|---|---|
| ① | Classification model — 2 classes | Which of two classes (binary classification) | [Open](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Classification model — 3 classes | Which of three classes (multiclass classification) | [Open](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Classification model — all | All fish kinds in the data | [Open](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Practice data: `fish_market_full.csv` (provided in class) — when Colab asks you to upload data, select this file.
- Open the Colab link and create your own copy via [File] → [Save a copy in Drive], then run it.

## Folder structure

| Folder | Content | Legacy repository |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 "Previewing cement quality with AI" — explainer page, practice data (`data/`), figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 "What determines strength, and at what cost will we make it?" — explainer page, figures (`img/`), figure specifications (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 "We changed the temperature — why does quality change later?" — non-specialist explainer, practice data (`data/`), revised practice guide and figure specifications (`docs/`), **integrated Weeks 8–9 practice notebook** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, data `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 "Can we know quality without waiting for test results?" — non-specialist explainer, figure specifications (`docs/`) | — |

The factory map for the whole course is the [Cement Plant World](https://adminmrobo.github.io/smart_factory_world/cement/) in the separate repository [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — it replays the 37-minute kiln delay, shutdowns and restarts, and soft-sensor predictions (ch08·ch09) in the 3D factory.

The `README.md` in each chapter folder contains that chapter's table of contents and structure. Add new chapters as `chNN_english-name/` folders, and in the course schedule table of the top-level `index.html`, change that week's "In preparation" into a link.

## Publishing

Set Settings → Pages → Branch `main` / `/(root)` and it opens at https://adminmrobo.github.io/AI_for_cement_produce/.

## Copyright

Character names, settings, and illustrations © Ahn Sangsun. Not for use without permission. Character originals: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). The cement fundamentals are written as general textbook knowledge following the topics covered in the SamPyo Group blog "Building Materials Science Introduction – Cement" (2022). Practice data and unit prices are fictional values for educational use.

---

<a id="zh"></a>

# 利用AI的水泥工艺优化

这是一门课程的分周交互式讲解页面：用水泥工厂的数据提前预测质量，检验这个答案是否可信，再为其赋予单价，寻找最合适的运行方式。由博士、助手（Haru）、果蝇研究员、算盘宝主持讲解。

**▶ 直接访问：** https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html

作者 · 安相善（(株)M-Robo 代表）· Ahn Sangsun

## 语言

本系列提供韩语原版及 6 种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持的语言，将自动切换到该语言版本。若直接通过翻译版地址访问，则保持打开。
- 在网址末尾加上 `?lang=en` 等参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 首页——按周划分的工厂厂区

Màn hình đầu tiên (`index.html`) là bản đồ 3D với **15 khu đất nhà máy** xếp thành lưới 3 × 5 (hoặc 4 × 4) trên nền trắng. Mỗi tuần một nhà máy, và hình dạng tòa nhà lấy từ nhà máy 3D của [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Nhấn vào một khu đất sẽ hiện chủ đề tuần đó và liên kết trang giải thích. Với bố cục 4 × 4, khu đất thứ 16 là cổng nhà máy (xem toàn bộ Factory World).

| 周次 | 工厂 | 周次 | 工厂 | 周次 | 工厂 |
|---|---|---|---|---|---|
| 1 | 筒仓·出货 | 6 | 原料·配料间（算盘宝） | 11 | 控制室（风险） |
| 2 | 控制室 | 7 | 评价楼（期中） | 12 | 烟囱·替代燃料 |
| 3 | 原料·配料间 | 8 | 窑（煅烧） | 13 | AI 智能体车库 |
| 4 | 质量检测室 | 9 | 冷却机·软测量 | 14 | 控制室（报告） |
| 5 | 水泥磨 | 10 | 预热塔·燃烧器 | 15 | 评价楼（期末） |

添加新章节时，请在 `index.html` 底部脚本的 `PLOTS` 列表中，将对应周次的 `st` 改为 `'open'`，并填入 `url` 与 `go`。

## 课程计划

| 周次 | 授课主题 | 副标题 | 主要内容 | 解说页面 |
|---|---|---|---|---|
| 第1周 | 水泥工业数据分析导论——成本与质量的权衡结构 | 本课程的问题 | 权衡关系的形式化 · 三个模块概览 · 数据集介绍 · 分析环境首次运行 | [3D 工厂](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 第2周 | 分析环境搭建与生成式 AI 应用基础 | 工具准备与错误应对 | 云端执行环境的结构 · 按错误类型的应对流程 · 利用生成式 AI 进行调试 | 准备中 |
| 第3周 | 监督学习回归模型的理解与应用 | 第一个预测模型 | 输入·输出变量定义 · 提升树回归 · 性能指标（RMSE、R²）解读 | 准备中 |
| 第4周 | 数据划分、过拟合与模型验证方法论 | 这个结果可以相信吗 | 训练·验证·测试划分 · 过拟合 · 数据泄漏 · 按组划分与性能重新评估 · 实习：用鱼市场示例数据做机器学习基础分类模型——2类·3类·全部 | [实习资料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 第5周 | 用可解释 AI 进行变量重要性分析 | 什么决定强度 | SHAP 贡献度分解 · 衍生变量生成 · 重要性与因果的区分 · 确认卡 A · 实习：接续第 4 周，用示例数据做分类模型 | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 第6周 | 成本函数设计与约束条件下的优化 | 赋予数值，答案就会改变 | 目标函数定义 · 按单价计算成本 · 在目标性能约束下寻找最低成本 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 第7周 | **期中评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |
| 第8周 | 工艺时间序列数据的时滞结构与预处理 | 结果迟到的问题 | 采样周期不一致 · 工序延迟（约37分钟）· 时滞探索 · 识别异常运转区间 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 第9周 | 软测量的实现与时间序列验证设计 | 建立品质预测模型 | 生成时滞变量 · 排除停机区间 · 比较按时间顺序划分与随机划分 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 第10周 | 工艺变量的因素分析与经济性评估 | 燃料能减少多少 | 因素贡献度排序 · 燃料节省情景预测 · 换算成本 · 与产业平均对照 · 确认卡 C | 准备中 |
| 第11周 | 基于风险的决策与最优运行点推导 | 寻找边界线 | 不良发生概率估计 · 期望损失计算 · 节省额与损失的平衡点 · 按可接受风险的建议方案 | 准备中 |
| 第12周 | 替代燃料应用的多目标权衡分析 | 废弃物燃料 | 按替代率区间比较产量·品质 · 收集并可视化公开排放数据 · 确认卡 B | 准备中 |
| 第13周 | 按 AI 模型类别评估特性与产业应用可行性 | 技术总览 | 卷积神经网络 · 异常检测 · 时间序列深度学习 · 强化学习 · 商用自动运转套件 · 导入判断检查表 | 准备中 |
| 第14周 | 利用大语言模型实现分析报告自动化 | 生成式 AI 活用与收尾 | 提示词构成 · 报告草稿生成 · 事实核查流程 · 期末作业结构检查 | 准备中 |
| 第15周 | **期末评估——实习结果分析报告** | — | 作业说明与评分标准说明 · 居家提交 | — |

## 第 4·5 周实习资料——用示例数据学习机器学习基础模型

用示例数据（鱼市场）根据鱼的重量、长度、高度、厚度判断鱼的种类，建立分类模型。第 4 周与第 5 周按 ① → ② → ③ 的顺序进行。

| 顺序 | 实践 | 预测什么 | Colab |
|---|---|---|---|
| ① | 分类模型——2 类 | 判断属于两类中的哪一类（二分类） | [打开](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分类模型——3 类 | 判断属于三类中的哪一类（多分类） | [打开](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分类模型——全部 | 数据中所有的鱼种类 | [打开](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 实习数据：`fish_market_full.csv`（课程提供）——当 Colab 要求上传数据时，请选择此文件。
- 打开 Colab 链接后，点击 [文件] → [保存到云端硬盘副本] 创建自己的副本，然后运行。

## 文件夹结构

| 文件夹 | 内容 | 旧版仓库 |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「用 AI 预先看水泥质量」——讲解页面、实习数据（`data/`）、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「什么决定强度，又该以多少成本生产」——讲解页面、图片（`img/`）、图片说明（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「改了温度，质量为什么要过一段时间才变？」——面向非专业人士的讲解、实习数据（`data/`）、实习指南修订版与图片说明（`docs/`），以及 **第 8·9 周综合实习笔记本**（`cement_time_lag_softsensor_lab.ipynb`·`.py`，数据 `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「不等待检验结果，能否知道质量？」——面向非专业人士的讲解、图片说明（`docs/`） | — |

全课程的工厂地图位于另一个仓库 [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) 中的 [水泥工厂 World](https://adminmrobo.github.io/smart_factory_world/cement/)——在 3D 工厂中回放窑 37 分钟的延迟、停机与重启，以及软测量预测（ch08·ch09）。

每章文件夹里的`README.md`中有该章的目录和结构。新章节以`chNN_英文名/`文件夹的形式添加，并在最上层`index.html`的课程计划表中，把对应周次的“准备中”替换为链接。

## 发布

在 Settings → Pages 中设置 Branch `main` / `/(root)`，即可通过 https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html 访问。

## 版权

角色名称、设定与插图 © 安相善。未经许可不得使用。角色原稿：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。水泥基础说明参照三表集团博客《建筑材料学概论——水泥篇》（2022）所涉主题，以一般教科书知识改写。实习数据与单价为教学用虚拟值。

---

<a id="ja"></a>

# AIを活用したセメント工程の最適化

セメント工場のデータで品質を先に当て、その答えを信用してよいかを検討し、単価を入れて最も適切な運転を探す講義の、週ごとのインタラクティブ解説ページです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行します。

**▶ 今すぐ見る:** https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html

Text · Ahn Sangsun (M-Robo Inc., CEO) · Ahn Sangsun

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 今すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [今すぐ見る](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## 最初の画面 — 週ごとの工場敷地

Màn hình đầu tiên (`index.html`) là bản đồ 3D với **15 khu đất nhà máy** xếp thành lưới 3 × 5 (hoặc 4 × 4) trên nền trắng. Mỗi tuần một nhà máy, và hình dạng tòa nhà lấy từ nhà máy 3D của [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Nhấn vào một khu đất sẽ hiện chủ đề tuần đó và liên kết trang giải thích. Với bố cục 4 × 4, khu đất thứ 16 là cổng nhà máy (xem toàn bộ Factory World).

| 週 | 工場 | 週 | 工場 | 週 | 工場 |
|---|---|---|---|---|---|
| 1 | サイロ・出荷 | 6 | 原料・配合場（アバボット） | 11 | 管制室（リスク） |
| 2 | 管制室 | 7 | 評価棟（中間） | 12 | 煙突・代替燃料 |
| 3 | 原料・配合場 | 8 | キルン（焼成） | 13 | AIエージェント車庫 |
| 4 | 品質試験室 | 9 | クーラー・ソフトセンサー | 14 | 管制室（報告） |
| 5 | セメント粉砕機 | 10 | 予熱塔・バーナー | 15 | 評価棟（期末） |

新しい章を載せるときは、`index.html` 下部のスクリプトの `PLOTS` リストで、その週の `st` を `'open'` に変え、`url`・`go` を入れます。

## 講義計画

| 週 | 講義テーマ | 副題 | 主な内容 | 解説ページ |
|---|---|---|---|---|
| 1週 | 製造データ分析入門 — コストと品質のトレードオフ構造 | この科目の問い | トレードオフの定式化 · 3モジュールの概観 · データセットの紹介 · 分析環境の初回実行 | [3D 工場](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2週 | 分析環境の構築と生成AI活用の基礎 | ツールの準備とエラー対処 | クラウド実行環境の構造 · エラー種別ごとの対処手順 · 生成AIを使ったデバッグ | 準備中 |
| 3週 | 教師あり学習の回帰モデルの理解と適用 | 最初の予測モデル | 入力・出力変数の定義 · ブースティング木の回帰 · 性能指標（RMSE、R²）の解釈 | 準備中 |
| 4週 | データ分割・過学習とモデル検証の方法論 | これは信用していいのか | 学習・検証・テストの分割 · 過学習 · データリーク · グループ単位の分割と性能の再評価 · 実習: 例データ（魚市場）で機械学習の基礎分類モデル — 2種・3種・全体 | [実習資料](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5週 | 説明可能AIを使った変数重要度分析 | 何が強度を決めるのか | SHAP による寄与度の分解 · 派生変数の生成 · 重要度と因果の区別 · 確認カード A · 実習: 4週に続けて例データの分類モデル | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6週 | コスト関数の設計と制約条件下の最適化 | 値を入れると答えが変わる | 目的関数の定義 · 単価を反映した原価の算出 · 目標性能の制約下での最小原価の探索 | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7週 | **中間評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |
| 8週 | 工程時系列データのラグ構造と前処理 | 結果が遅れて出てくる問題 | サンプル周期の不一致 · 工程の遅れ（約37分） · ラグの探索 · 異常運転区間の特定 | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9週 | ソフトセンサーの実装と時系列検証の設計 | 品質予測モデルを作る | ラグ変数の生成 · 停止区間の除外 · 時間順の分割とランダム分割の比較 | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10週 | 工程変数の要因分析と経済性評価 | 燃料をどれだけ減らせるか | 要因の寄与度ランキング · 燃料削減シナリオの予測 · コストへの換算 · 業界平均との比較 · 確認カード C | 準備中 |
| 11週 | リスクに基づく意思決定と最適な運転点の導出 | 境界線を探す | 不良発生確率の推定 · 期待損失の算出 · 削減額と損失の均衡点 · 許容リスク別の推奨案 | 準備中 |
| 12週 | 代替燃料適用の多目的トレードオフ分析 | 廃資源燃料 | 代替率区間ごとの生産量・品質の比較 · 公開排出データの収集と可視化 · 確認カード B | 準備中 |
| 13週 | AIモデル系統ごとの特性と産業適用の妥当性評価 | 技術総括 | 畳み込みニューラルネットワーク · 異常検知 · 時系列ディープラーニング · 強化学習 · 市販の自動運転パッケージ · 導入判断チェックリスト | 準備中 |
| 14週 | 大規模言語モデルを使った分析レポートの自動化 | 生成AIの活用と締めくくり | プロンプトの構成 · レポート草稿の生成 · 事実検証の手順 · 期末課題の構成チェック | 準備中 |
| 15週 | **期末評価 — 実習結果の分析レポート** | — | 課題の案内と配点の説明 · テイクホーム提出 | — |

## 4・5週の実習資料 — 例データで学ぶ機械学習の基礎モデル

例データ（魚市場）で、魚の重さ・長さ・高さ・厚さを見て種類を当てる分類モデルを作ります。4週と5週にわたって ① → ② → ③ の順に進めます。

| 順番 | 実習 | 何を当てるか | Colab |
|---|---|---|---|
| ① | 分類モデル — 2種類 | 2つの種類のどちらか（二値分類） | [開く](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | 分類モデル — 3種類 | 3つの種類のどれか（多クラス分類） | [開く](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | 分類モデル — 全体 | データにあるすべての魚の種類 | [開く](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- 実習データ: `fish_market_full.csv`（授業で提供） — Colab でデータをアップロードする欄が出たら、このファイルを選びます。
- Colab のリンクを開き、[ファイル] → [ドライブにコピーを保存] で自分のコピーを作ってから実行します。

## フォルダ構成

| フォルダ | 内容 | 旧リポジトリ |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05「セメントの品質を、AIで先に見る」 — 解説ページ、実習データ（`data/`）、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06「何が強度を決め、いくらで作るか」 — 解説ページ、図（`img/`）、図の仕様（`docs/`） | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08「温度を変えたのに、品質はなぜ後から変わるのか？」 — 非専門家向け解説、実習データ（`data/`）、実習ガイドの修正版・図の仕様（`docs/`）、**8・9週の統合実習ノートブック**（`cement_time_lag_softsensor_lab.ipynb`・`.py`、データ `data/cement_sensor_1min.csv`・`cement_quality_15min.csv`） | — |
| `ch09_soft_sensor_validation/` | ch09「試験結果を待たずに品質がわかるか？」 — 非専門家向け解説、図の仕様（`docs/`） | — |

授業全体の工場マップは別リポジトリ [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) の [セメント工場 World](https://adminmrobo.github.io/smart_factory_world/cement/) です — 3D 工場でキルンの37分の遅れ、停止・再稼働、ソフトセンサーの予測（ch08・ch09）を再生します。

各章フォルダ内の `README.md` に、その章の目次と構成があります。新しい章は `chNN_英語名/` フォルダとして追加し、トップの `index.html` の講義計画表で該当週の「準備中」をリンクに変えます。

## 公開

Settings → Pages → Branch `main` / `/(root)` にすると https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html で開けます。

## 著作権

キャラクターの名前・設定・絵 © アン・サンソン。無断での使用はできません。キャラクター原本: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。セメントの基礎説明は、サムピョグループのブログ「建築材料学入門 – セメント編」（2022）が扱うテーマに沿って、一般的な教科書の知識としてまとめました。実習データ・単価は教育用の仮の値です。

---

<a id="uz"></a>

# Sement ishlab chiqarish jarayonini AI yordamida optimallashtirish

Bu sement zavodi maʼlumotlari yordamida sifatni oldindan bashorat qilish, bu javobga ishonish mumkinmi yoki yoʻqligini tekshirish va narx qoʻyib eng mos ish rejimini topish boʻyicha darsning haftalik interaktiv izoh sahifasi. Doktor, yordamchi (Haru), meva pashshasi tadqiqotchisi va AbaBot taqdim etadi.

**▶ Koʻrish:** https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi variantda koʻrilishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til variantlari fayli `nom.tilkodi.html` shaklida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Bosh sahifa — haftalik zavod uchastkalari

Màn hình đầu tiên (`index.html`) là bản đồ 3D với **15 khu đất nhà máy** xếp thành lưới 3 × 5 (hoặc 4 × 4) trên nền trắng. Mỗi tuần một nhà máy, và hình dạng tòa nhà lấy từ nhà máy 3D của [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Nhấn vào một khu đất sẽ hiện chủ đề tuần đó và liên kết trang giải thích. Với bố cục 4 × 4, khu đất thứ 16 là cổng nhà máy (xem toàn bộ Factory World).

| Hafta | Zavod | Hafta | Zavod | Hafta | Zavod |
|---|---|---|---|---|---|
| 1 | Silos·chiqarish | 6 | Xomashyo·aralashtirish (AbaBot) | 11 | Boshqaruv xonasi (xavf) |
| 2 | Boshqaruv xonasi | 7 | Baholash binosi (oraliq) | 12 | Quvur·muqobil yoqilgʻi |
| 3 | Xomashyo·aralashtirish | 8 | Pech (kuydirish) | 13 | AI agentlar garaji |
| 4 | Sifat sinov laboratoriyasi | 9 | Sovutgich·yumshoq sensor | 14 | Boshqaruv xonasi (hisobot) |
| 5 | Sement maydalagich | 10 | Isitish minorasi·gorelka | 15 | Baholash binosi (yakuniy) |

Yangi bob qoʻshilganda `index.html` pastidagi skriptda `PLOTS` roʻyxatida oʻsha haftaning `st` qiymatini `'open'` qiling va `url`·`go` qoʻshing.

## Kurs rejasi

| Hafta | Kurs mavzusi | Kichik sarlavha | Asosiy mazmun | Izoh sahifasi |
|---|---|---|---|---|
| 1-hafta | Ishlab chiqarish ma’lumotlarini tahlil qilishga kirish — xarajat va sifat oʻrtasidagi zidliklar | Bu fan savoli | Zidlik munosabatining rasmiylashtirilishi · uch modul sharhi · maʼlumotlar toʻplami bilan tanishuv · tahlil muhitini birinchi ishga tushirish | [3D zavod](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2-hafta | Tahlil muhitini qurish va generativ AI asoslari | Vositalarni tayyorlash va xatolarni bartaraf etish | Bulutli ishga tushirish muhitining tuzilishi · xato turlari boʻyicha bartaraf etish tartibi · generativ AI yordamida nosozliklarni tuzatish | Tayyorlanmoqda |
| 3-hafta | Nazoratli oʻrganish regressiya modellarini tushunish va qoʻllash | Birinchi bashorat modeli | Kirish va chiqish oʻzgaruvchilarini aniqlash · boosting daraxt regressiyasi · sifat koʻrsatkichlarini (RMSE, R²) talqin qilish | Tayyorlanmoqda |
| 4-hafta | Maʼlumotlarni boʻlish, haddan tashqari moslashish va modelni tekshirish metodologiyasi | Bunga ishonsa boʻladimi | Oʻquv · tekshiruv · sinov boʻlinmasi · haddan tashqari moslashish · maʼlumot sizib chiqishi · guruh boʻyicha boʻlish va unumdorlikni qayta baholash · amaliyot: baliq bozori namunaviy maʼlumotlari bilan mashina oʻrganishining asosiy tasniflash modeli — 2 tur · 3 tur · hammasi | [Amaliyot materiallari](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5-hafta | Tushuntiriladigan AI yordamida oʻzgaruvchilar ahamiyatini tahlil qilish | Mustahkamlikni nima belgilaydi | SHAP hissa dekompozitsiyasi · hosila oʻzgaruvchilar yaratish · ahamiyat va sabab oʻrtasidagi farq · tekshirish kartasi A · amaliyot: 4-haftadan davom etib namunaviy tasniflash modeli | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6-hafta | Xarajat funksiyasini loyihalash va cheklovlar ostida optimallashtirish | Qiymat qoʻshilsa, javob oʻzgaradi | Maqsad funksiyasini aniqlash · narxni hisobga olgan tannarx hisobi · unumdorlik cheklovi ostida eng kam tannarxni izlash | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7-hafta | **Oraliq baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |
| 8-hafta | Jarayon vaqt qatorlari tuzilishi va oldindan ishlov berish | Natija kech chiqadigan muammo | Namuna davri nomuvofiqligi · jarayon kechikishi (taxminan 37 daqiqa) · lag qidiruvi · beqaror ish oraligʻini aniqlash | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9-hafta | Yumshoq sensorni amalga oshirish va vaqt qatori tekshiruvini loyihalash | Sifat bashorat modelini yaratish | Lag oʻzgaruvchilar yaratish · turgʻun oraliqlarni chiqarib tashlash · vaqt tartibidagi boʻlish va tasodifiy boʻlishni solishtirish | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10-hafta | Jarayon oʻzgaruvchilari boʻyicha omil tahlili va iqtisodiy baho | Yoqilgʻini qancha kamaytirish mumkin | Omillar hissasi reytingi · yoqilgʻi tejash stsenariysini bashorat qilish · xarajatga aylantirish · sanoat oʻrtachasi bilan solishtirish · tekshirish kartasi C | Tayyorlanmoqda |
| 11-hafta | Xavfga asoslangan qaror qabul qilish va optimal ish nuqtasini aniqlash | Chegara chizigʻini topish | Nuqson ehtimolini baholash · kutilgan zararni hisoblash · tejash va zarar muvozanat nuqtasi · ruxsat etilgan xavf boʻyicha tavsiyalar | Tayyorlanmoqda |
| 12-hafta | Muqobil yoqilgʻini qoʻllashning koʻp maqsadli zidliklari tahlili | Chiqindi yoqilgʻi | Almashtirish darajasi oraliqlari boʻyicha ishlab chiqarish va sifatni solishtirish · ochiq emissiya maʼlumotlarini yigʻish va vizualizatsiya · tekshirish kartasi B | Tayyorlanmoqda |
| 13-hafta | AI model turlarining xususiyatlari va sanoatda qoʻllash maqsadga muvofiqligini baholash | Texnologiya umumiy koʻrinishi | Konvolyutsion neyron tarmoqlar · anomaliyani aniqlash · vaqt qatorlari chuqur oʻrganishi · mustahkamlovchi oʻrganish · tayyor avtonom boshqaruv paketi · joriy etish tekshiruv roʻyxati | Tayyorlanmoqda |
| 14-hafta | Katta til modellari yordamida tahlil hisobotini avtomatlashtirish | Generativ AI qoʻllanishi va yakuni | So‘rovni tuzish · hisobot qoralamasini yaratish · faktlarni tekshirish tartibi · yakuniy loyiha tuzilishini tekshirish | Tayyorlanmoqda |
| 15-hafta | **Yakuniy baholash — amaliy natijalar tahlili hisoboti** | — | Vazifa va ballar tushuntirishi · Take home topshirish | — |

## 4–5-hafta amaliyoti — namunaviy maʼlumotlar bilan mashina oʻrganishining asosiy modellari

Namunaviy maʼlumotlar (baliq bozori) yordamida baliqning ogʻirligi, uzunligi, balandligi va qalinligiga qarab turini aniqlaydigan tasniflash modelini yarating. 4- va 5-haftalarda ① → ② → ③ tartibida davom etiladi.

| Tartib | Amaliyot | Nimani bashorat qilamiz | Colab |
|---|---|---|---|
| ① | Tasniflash modeli — 2 tur | Ikki turdan qaysi biri (ikkilik tasniflash) | [Ochish](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Tasniflash modeli — 3 tur | Uch turdan qaysi biri (koʻp sinfli tasniflash) | [Ochish](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Tasniflash modeli — hammasi | Maʼlumotlarda bor barcha baliq turlari | [Ochish](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Amaliyot maʼlumoti: `fish_market_full.csv` (dars tomonidan taqdim etiladi) — Colab maʼlumot yuklashni soʻrasa, shu faylni tanlang.
- Colab havolasini oching va [Fayl] → [Diskga nusxa saqlash] orqali oʻz nusxangizni yarating, soʻng ishga tushiring.

## Papka tuzilishi

| Papka | Mazmun | Eski omborxona |
|---|---|---|
| `ch05_explainable_ai_importance/` | ch05 «Sement sifatini oldindan koʻramiz» — izoh sahifasi, amaliyot maʼlumotlari (`data/`), rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | ch06 «Mustahkamlikni nima belgilaydi va qanchaga qilamiz» — izoh sahifasi, rasmlar (`img/`), rasm tavsifi (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | ch08 «Haroratni oʻzgartirdik, sifat nega keyinroq oʻzgaradi?» — texnik boʻlmaganlar uchun izoh, amaliyot maʼlumotlari (`data/`), amaliyot qoʻllanmasi tahriri va rasm tavsifi (`docs/`), **8–9-haftalar birlashtirilgan amaliyot daftari** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, maʼlumot `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | ch09 «Sinov natijasini kutmasdan sifatni bilsa boʻladimi?» — texnik boʻlmaganlar uchun izoh, rasm tavsifi (`docs/`) | — |

Kursning umumiy zavod xaritasi alohida [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) omborida, [Sement zavodi World](https://adminmrobo.github.io/smart_factory_world/cement/) sahifasida — 3D zavodda pechning 37 daqiqalik kechikishi, toʻxtash va qayta ishga tushirish, yumshoq sensor bashorati (ch08·ch09) takrorlanadi.

Har bir bob papkasidagi `README.md` da oʻsha bobning mazmuni va tuzilishi bor. Yangi bob `chNN_ingliz_nomi/` papkasi sifatida qoʻshiladi, bosh `index.html`dagi kurs rejasi jadvalida oʻsha haftaning «Tayyorlanmoqda» yozuvi havolaga almashtiriladi.

## Nashr

Settings → Pages → Branch `main` / `/(root)` qilib qoʻyilsa, https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html manzilida ochiladi.

## Mualliflik huquqi

Qahramonlar nomi, sozlamalari va rasmlari © Ahn Sangsun. Ruxsatsiz foydalanish mumkin emas. Qahramonlar asl nusxasi: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Sement asoslari tushuntirishi «Qurilish materialshunosligi kirishi – sement boʻlimi» (Sampyo Group blogi, 2022) mavzularini asos qilib, umumiy darslik bilgimlari asosida yozilgan. Amaliyot maʼlumotlari va narxlar oʻquv uchun uydirma qiymatlardir.

---

<a id="ru"></a>

# Оптимизация процесса производства цемента с использованием ИИ

Интерактивные страницы-разборы по неделям курса: на данных цементного завода предсказываем качество, проверяем, можно ли верить ответу, и подбираем оптимальный режим работы с учётом цен. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот.

**▶ Открыть:** https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html

Автор · Ан Сансон (генеральный директор M-Robo) · Ahn Sangsun

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Адреса переводов открываются напрямую.
- Добавьте `?lang=en` в конце адреса, чтобы сразу открыть нужный язык.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Главный экран — участки заводов по неделям

Первый экран (`index.html`) — трёхмерная карта на белом фоне, где **15 заводских участков** расставлены в сетку 3 × 5 (или 4 × 4). Одна неделя соответствует одному заводу, а облик зданий взят с 3D-завода из [Цементного завода World](https://adminmrobo.github.io/smart_factory_world/cement/). При нажатии на участок появляются тема недели и ссылка на страницу разбора. В сетке 4 × 4 шестнадцатый участок — главные ворота завода (общий вид завода World).

| Неделя | Завод | Неделя | Завод | Неделя | Завод |
|---|---|---|---|---|---|
| 1 | Силосы·отгрузка | 6 | Сырьё·дозирование (АбаБот) | 11 | Диспетчерская (опасность) |
| 2 | Диспетчерская | 7 | Здание оценки (промежуточная) | 12 | Дымовая труба·альтернативное топливо |
| 3 | Сырьё·дозирование | 8 | Печь (обжиг) | 13 | Гараж ИИ-агентов |
| 4 | Лаборатория качества | 9 | Охладитель·программный датчик | 14 | Диспетчерская (отчёт) |
| 5 | Цементная мельница | 10 | Циклонный теплообменник·горелка | 15 | Здание оценки (итоговая) |

Чтобы добавить новый раздел, в списке `PLOTS` в скрипте внизу `index.html` измените `st` этой недели на `'open'` и укажите `url` и `go`.

## План курса

| Неделя | Тема занятия | Подзаголовок | Основное содержание | Страница разбора |
|---|---|---|---|---|
| 1 нед. | Введение в анализ производственных данных — структура компромисса между затратами и качеством | Вопрос этого курса | Формализация компромисса · обзор трёх модулей · знакомство с наборами данных · первый запуск среды анализа | [3D-завод](https://adminmrobo.github.io/smart_factory_world/cement/) |
| 2 нед. | Построение среды анализа и основы генеративного ИИ | Подготовка инструментов и устранение ошибок | Структура облачной среды выполнения · порядок действий по типам ошибок · отладка с помощью генеративного ИИ | В подготовке |
| 3 нед. | Модели регрессии с учителем: понимание и применение | Первая модель прогноза | Определение входных и выходных переменных · регрессия бустинговыми деревьями · интерпретация метрик качества (RMSE, R²) | В подготовке |
| 4 нед. | Разбиение данных, переобучение и методология проверки моделей | Можно ли этому верить | Разбиение на обучающую, валидационную и тестовую выборки · переобучение · утечка данных · разбиение по группам и переоценка качества · практика: базовые модели машинного обучения для классификации на примере данных (рынок рыбы) — 2 вида · 3 вида · все виды | [Материалы практики](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| 5 нед. | Анализ важности переменных с помощью объяснимого ИИ | Что определяет прочность | Разложение вклада SHAP · создание производных переменных · различие между важностью и причинностью · карточка проверки A · практика: продолжение 4 недели — классификационная модель на примере данных | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| 6 нед. | Проектирование функции издержек и оптимизация при ограничениях | Если назначить цену, ответ меняется | Определение целевой функции · расчёт себестоимости с учётом цен · поиск минимальной себестоимости при ограничении целевого качества | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| 7 нед. | **Промежуточная оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |
| 8 нед. | Структура временных сдвигов и предобработка данных технологических временных рядов | Проблема запаздывающего результата | Несоответствие периодов выборки · технологическая задержка (около 37 минут) · поиск сдвигов · выявление режимов ненормальной работы | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| 9 нед. | Реализация программного датчика и проектирование проверки на временных рядах | Построение модели прогноза качества | Создание переменных сдвига · исключение простойных интервалов · сравнение разбиения по времени и случайного разбиения | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| 10 нед. | Факторный анализ технологических переменных и оценка экономической эффективности | Насколько можно сократить расход топлива | Ранжирование вклада факторов · прогноз сценариев экономии топлива · пересчёт в деньги · сравнение со среднеотраслевыми значениями · карточка проверки C | В подготовке |
| 11 нед. | Принятие решений с учётом риска и поиск оптимальной точки работы | Поиск границы | Оценка вероятности брака · расчёт ожидаемых потерь · баланс между экономией и потерями · рекомендации по допустимому риску | В подготовке |
| 12 нед. | Многокритериальный анализ компромиссов при использовании альтернативного топлива | Отходы в качестве топлива | Сравнение выпуска и качества по диапазонам замещения · сбор и визуализация открытых данных о выбросах · карточка проверки B | В подготовке |
| 13 нед. | Оценка особенностей семейств моделей ИИ и обоснованности их промышленного применения | Общий обзор технологий | Сверточные нейронные сети · обнаружение аномалий · глубокое обучение временных рядов · обучение с подкреплением · коммерческие пакеты автономного управления · контрольный список для принятия решения о внедрении | В подготовке |
| 14 нед. | Автоматизация отчётов по анализу с использованием больших языковых моделей | Применение генеративного ИИ и завершение курса | Составление промптов · генерация черновика отчёта · процедура проверки фактов · проверка структуры итогового задания | В подготовке |
| 15 нед. | **Итоговая оценка — отчёт по результатам практики** | — | Инструкции к заданию и распределение баллов · сдача на дом (take home) | — |

## Материалы практики к 4–5 неделям — базовые модели машинного обучения на примере данных

На примере данных рынка рыбы мы строим модель классификации, которая по весу, длине, высоте и толщине рыбы определяет её вид. Работа идёт на 4 и 5 неделях в порядке ① → ② → ③.

| Порядок | Практика | Что предсказываем | Colab |
|---|---|---|---|
| ① | Классификация — 2 вида | Какой из двух видов (бинарная классификация) | [Открыть](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Классификация — 3 вида | Какой из трёх видов (многоклассовая классификация) | [Открыть](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Классификация — все виды | Все виды рыбы из набора данных | [Открыть](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Данные для практики: `fish_market_full.csv` (предоставлены на занятии) — когда Colab попросит загрузить данные, выберите этот файл.
- Откройте ссылку Colab и выберите [Файл] → [Сохранить копию на Диске], чтобы создать свою копию, затем запускайте её.

## Структура папок

| Папка | Содержание | Старый репозиторий |
|---|---|---|
| `ch05_explainable_ai_importance/` | гл. 05 «Качество цемента — предсказываем заранее с ИИ» — страница разбора, данные практики (`data/`), рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | гл. 06 «Что определяет прочность и сколько это будет стоить» — страница разбора, рисунки (`img/`), описания рисунков (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | гл. 08 «Изменили температуру — почему качество меняется позже?» — разбор для неспециалистов, данные практики (`data/`), исправленная версия руководства и описания рисунков (`docs/`), **объединённый блокнот практики 8–9 недель** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, данные `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | гл. 09 «Можно ли узнать качество, не дожидаясь результатов испытаний?» — разбор для неспециалистов, описания рисунков (`docs/`) | — |

Карта завода для всего курса находится в отдельном репозитории [smart_factory_world](https://github.com/adminmrobo/smart_factory_world) — [Цементный завод World](https://adminmrobo.github.io/smart_factory_world/cement/). В 3D-заводе воспроизводятся 37-минутная задержка печи, остановка и повторный запуск, прогноз программного датчика (гл. 08·09).

В `README.md` внутри папки каждой главы есть её оглавление и состав. Новые главы добавляйте в папку `chNN_английское_название/` и в таблице плана курса в `index.html` замените «В подготовке» на ссылку для соответствующей недели.

## Публикация

Установите Settings → Pages → Branch `main` / `/(root)` — и страница откроется по адресу https://adminmrobo.github.io/AI_for_cement_produce/.

## Авторские права

Имена персонажей, сюжет и рисунки © Ан Сансон. Без разрешения использовать нельзя. Исходные изображения персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Базовые сведения о цементе изложены по общим учебным знаниям в рамках тем, которые рассматривает блог Samyang Group «Строительные материалы — цемент» (2022). Данные для практики и цены — учебные условные значения.

---

<a id="vi"></a>

# Tối ưu hóa quy trình xi măng bằng AI

Đây là trang giải thích tương tác theo từng tuần của khóa học: dùng dữ liệu nhà máy xi măng để dự đoán chất lượng trước, kiểm tra xem có nên tin kết quả đó không, và tìm vận hành phù hợp nhất khi gắn đơn giá. Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt nội dung.

**▶ Xem ngay:** https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html

Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được lưu trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu mở bằng địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/AI_for_cement_produce/index.vi.html) |
<!-- /i18n:langtable -->

## Màn hình đầu — khu nhà máy theo tuần

Màn hình đầu tiên (`index.html`) là bản đồ 3D với **15 khu đất nhà máy** xếp thành lưới 3 × 5 (hoặc 4 × 4) trên nền trắng. Mỗi tuần một nhà máy, và hình dạng tòa nhà lấy từ nhà máy 3D của [Cement Factory World](https://adminmrobo.github.io/smart_factory_world/cement/). Nhấn vào một khu đất sẽ hiện chủ đề tuần đó và liên kết trang giải thích. Với bố cục 4 × 4, khu đất thứ 16 là cổng nhà máy (xem toàn bộ Factory World).

| Tuần | Nhà máy | Tuần | Nhà máy | Tuần | Nhà máy |
|---|---|---|---|---|---|
| 1 | Silo·xuất hàng | 6 | Khu nguyên liệu·phối trộn (AbaBot) | 11 | Phòng điều khiển (rủi ro) |
| 2 | Phòng điều khiển | 7 | Tòa đánh giá (giữa kỳ) | 12 | Ống khói·nhiên liệu thay thế |
| 3 | Khu nguyên liệu·phối trộn | 8 | Lò nung (clinker) | 13 | Gara tác tử AI |
| 4 | Phòng thí nghiệm chất lượng | 9 | Máy làm nguội·soft sensor | 14 | Phòng điều khiển (báo cáo) |
| 5 | Máy nghiền xi măng | 10 | Tháp preheater·đầu đốt | 15 | Tòa đánh giá (cuối kỳ) |

Để thêm một chương mới, trong danh sách `PLOTS` ở đoạn script cuối `index.html`, đổi `st` của tuần đó thành `'open'` và thêm `url`·`go`.

## Kế hoạch khóa học

| Tuần | Chủ đề bài học | Phụ đề | Nội dung chính | Trang giải thích |
|---|---|---|---|---|
| Tuần 1 | Nhập môn phân tích dữ liệu sản xuất — Cấu trúc đánh đổi giữa chi phí và chất lượng | Câu hỏi của môn học này | Hình thức hóa đánh đổi · Tổng quan ba mô-đun · Giới thiệu bộ dữ liệu · Chạy thử môi trường phân tích | [Nhà máy 3D](https://adminmrobo.github.io/smart_factory_world/cement/) |
| Tuần 2 | Xây dựng môi trường phân tích và nền tảng sử dụng AI tạo sinh | Chuẩn bị công cụ và xử lý lỗi | Cấu trúc môi trường chạy đám mây · Quy trình xử lý theo từng loại lỗi · Gỡ lỗi nhờ AI tạo sinh | Đang chuẩn bị |
| Tuần 3 | Mô hình hồi quy có giám sát: hiểu và áp dụng | Mô hình dự đoán đầu tiên | Xác định biến đầu vào·đầu ra · Hồi quy cây tăng cường · Diễn giải chỉ số hiệu năng (RMSE, R²) | Đang chuẩn bị |
| Tuần 4 | Chia dữ liệu, quá khớp và phương pháp kiểm định mô hình | Có tin được không | Chia tập huấn luyện·kiểm định·kiểm tra · Quá khớp · Rò rỉ dữ liệu · Chia theo nhóm và đánh giá lại hiệu năng · Thực hành: mô hình phân loại học máy cơ bản trên dữ liệu ví dụ (chợ cá) — 2 loại·3 loại·toàn bộ | [Tài liệu thực hành](https://adminmrobo.github.io/AI_for_cement_produce/#practice) |
| Tuần 5 | Phân tích mức độ quan trọng của biến bằng AI có thể giải thích | Cái gì quyết định cường độ | Phân rã đóng góp SHAP · Tạo biến dẫn xuất · Phân biệt mức quan trọng và nhân quả · Thẻ xác nhận A · Thực hành: tiếp nối tuần 4 với mô hình phân loại dữ liệu ví dụ | [ch05](https://adminmrobo.github.io/AI_for_cement_produce/ch05_explainable_ai_importance/) |
| Tuần 6 | Thiết kế hàm chi phí và tối ưu hóa dưới ràng buộc | Gắn giá trị vào thì đáp án đổi | Định nghĩa hàm mục tiêu · Tính chi phí có phản ánh đơn giá · Tìm chi phí tối thiểu dưới ràng buộc hiệu năng mục tiêu | [ch06](https://adminmrobo.github.io/AI_for_cement_produce/ch06_cost_function_optimization/) |
| Tuần 7 | **Đánh giá giữa kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |
| Tuần 8 | Cấu trúc trễ và tiền xử lý của dữ liệu chuỗi thời gian quy trình | Vấn đề kết quả đến chậm | Lệch chu kỳ lấy mẫu · Trễ quy trình (khoảng 37 phút) · Tìm độ trễ · Nhận diện đoạn vận hành bất thường | [ch08](https://adminmrobo.github.io/AI_for_cement_produce/ch08_timeseries_lag_preprocessing/) |
| Tuần 9 | Triển khai soft sensor và thiết kế kiểm định chuỗi thời gian | Xây dựng mô hình dự đoán chất lượng | Tạo biến trễ · Loại trừ đoạn dừng · So sánh chia theo thứ tự thời gian và chia ngẫu nhiên | [ch09](https://adminmrobo.github.io/AI_for_cement_produce/ch09_soft_sensor_validation/) |
| Tuần 10 | Phân tích yếu tố quy trình và đánh giá kinh tế | Có thể giảm được bao nhiêu nhiên liệu | Xếp hạng đóng góp yếu tố · Dự báo kịch bản tiết kiệm nhiên liệu · Quy đổi chi phí · So với trung bình ngành · Thẻ xác nhận C | Đang chuẩn bị |
| Tuần 11 | Ra quyết định dựa trên rủi ro và tìm điểm vận hành tối ưu | Tìm ranh giới | Ước lượng xác suất lỗi · Tính tổn thất kỳ vọng · Điểm cân bằng giữa tiết kiệm và tổn thất · Khuyến nghị theo mức rủi ro chấp nhận được | Đang chuẩn bị |
| Tuần 12 | Phân tích đánh đổi đa mục tiêu khi áp dụng nhiên liệu thay thế | Nhiên liệu phế thải | So sánh sản lượng·chất lượng theo khoảng tỷ lệ thay thế · Thu thập và trực quan hóa dữ liệu phát thải công khai · Thẻ xác nhận B | Đang chuẩn bị |
| Tuần 13 | Đánh giá đặc tính từng họ mô hình AI và tính khả thi khi áp dụng công nghiệp | Tổng quan công nghệ | Mạng nơ-ron tích chập · Phát hiện bất thường · Học sâu chuỗi thời gian · Học tăng cường · Gói lái tự động thương mại · Danh sách kiểm tra khi quyết định áp dụng | Đang chuẩn bị |
| Tuần 14 | Tự động hóa báo cáo phân tích bằng mô hình ngôn ngữ lớn | Ứng dụng AI tạo sinh và kết thúc | Xây dựng prompt · Tạo bản nháp báo cáo · Quy trình kiểm chứng sự thật · Rà soát cấu trúc bài tập cuối kỳ | Đang chuẩn bị |
| Tuần 15 | **Đánh giá cuối kỳ — Báo cáo phân tích kết quả thực hành** | — | Hướng dẫn bài tập và giải thích điểm · Nộp bài take home | — |

## Tài liệu thực hành tuần 4·5 — mô hình học máy cơ bản trên dữ liệu ví dụ

Dùng dữ liệu ví dụ (chợ cá) để xây dựng mô hình phân loại: dựa vào trọng lượng, chiều dài, chiều cao, độ dày của cá để đoán loài. Thực hiện theo thứ tự ① → ② → ③ qua tuần 4 và tuần 5.

| Thứ tự | Bài thực hành | Dự đoán gì | Colab |
|---|---|---|---|
| ① | Mô hình phân loại — 2 loại | Thuộc một trong hai loại (phân loại nhị phân) | [Mở](https://colab.research.google.com/drive/1ZbHg_-juEGpRCSn1_u2SgljcfdwS11UI?usp=sharing) |
| ② | Mô hình phân loại — 3 loại | Thuộc loại nào trong ba loại (phân loại đa lớp) | [Mở](https://colab.research.google.com/drive/1bwRHW-kncC3VBbYRpwGpthNgjCn3QHEg?usp=sharing) |
| ③ | Mô hình phân loại — toàn bộ | Tất cả các loại cá có trong dữ liệu | [Mở](https://colab.research.google.com/drive/1ceeu8Oe4-OVSWGjlo2m6-4-xfif0dHYE?usp=sharing) |

- Dữ liệu thực hành: `fish_market_full.csv` (do lớp cung cấp) — khi Colab yêu cầu tải dữ liệu lên, hãy chọn tệp này.
- Mở liên kết Colab, chọn [Tệp] → [Lưu bản sao vào Drive] để có bản của riêng bạn rồi chạy.

## Cấu trúc thư mục

| Thư mục | Nội dung | Kho cũ |
|---|---|---|
| `ch05_explainable_ai_importance/` | Chương 05 「Chất lượng xi măng, dự đoán trước bằng AI」 — trang giải thích, dữ liệu thực hành (`data/`), hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_07` |
| `ch06_cost_function_optimization/` | Chương 06 「Điều gì quyết định độ bền, và làm với giá bao nhiêu」 — trang giải thích, hình (`img/`), đặc tả hình (`docs/`) | `ai_for_cement_produce_08` |
| `ch08_timeseries_lag_preprocessing/` | Chương 08 「Đổi nhiệt độ rồi, chất lượng sao lại thay đổi muộn?」 — bản dành cho người không chuyên, dữ liệu thực hành (`data/`), bản sửa hướng dẫn thực hành·đặc tả hình (`docs/`), **notebook thực hành tích hợp tuần 8·9** (`cement_time_lag_softsensor_lab.ipynb`·`.py`, dữ liệu `data/cement_sensor_1min.csv`·`cement_quality_15min.csv`) | — |
| `ch09_soft_sensor_validation/` | Chương 09 「Có thể biết chất lượng mà không cần chờ kết quả thí nghiệm không?」 — bản dành cho người không chuyên, đặc tả hình (`docs/`) | — |

Bản đồ nhà máy của cả khóa học nằm trong kho riêng [smart_factory_world](https://github.com/adminmrobo/smart_factory_world), tại [Thế giới nhà máy xi măng](https://adminmrobo.github.io/smart_factory_world/cement/) — phát lại độ trễ lò nung 37 phút, dừng và khởi động lại, dự đoán soft sensor (chương 08·09) trên nhà máy 3D.

`README.md` trong mỗi thư mục chương chứa mục lục và cấu trúc của chương đó. Thêm chương mới bằng thư mục `chNN_tên_tiếng_anh/`, rồi trong bảng kế hoạch khóa học ở `index.html` đổi "Đang chuẩn bị" của tuần tương ứng thành liên kết.

## Xuất bản

Đặt Settings → Pages → Branch `main` / `/(root)` để mở tại https://adminmrobo.github.io/AI_for_cement_produce/.

## Bản quyền

Tên nhân vật, thiết lập và hình minh họa © Ahn Sangsun. Không được dùng khi chưa được cho phép. Nhân vật gốc: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions). Phần giải thích cơ bản về xi măng được viết lại theo kiến thức sách giáo khoa phổ thông, theo các chủ đề trong "Kiến trúc vật liệu học – Phần xi măng" (2022) của blog Tập đoàn Sampyo. Dữ liệu thực hành và đơn giá là giá trị giả dành cho giáo dục.
