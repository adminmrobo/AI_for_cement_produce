# 실습 2 · 품질을 미리 맞히는 AI를 만들고, 미래로 시험한다

**교안** 「온도를 바꿨는데, 품질은 왜 나중에 달라질까?」 3부·4부 (25~48쪽)  ·  **데이터** `case5_time_validation.csv`  ·  **시간** 약 25분

**오늘의 질문** — 시험에서 좋은 점수를 받은 AI를 내일도 믿어도 될까?

| 순서 | 하는 일 | 남는 결과물 |
|---|---|---|
| 1단계 | 데이터 특징 보기 | 기간, 요약표 |
| 2단계 | MAE를 손으로 계산하기 | 오차 읽는 법 |
| 3단계 | 무작위로 나눠 시험하기 | MAE ① |
| 4단계 | 시간 순서로 나눠 시험하기 | MAE ②, 실제·예측 그래프 |
| 5단계 | 왜 달라졌는지 찾기 | 날짜별 오차 그래프 |

### 데이터 특징

실습 1의 5단계에서 만든 것과 **같은 모양의 학습표**입니다. 이번에는 40일치, 3,836행입니다.

| 열 | 뜻 | 역할 |
|---|---|---|
| `sample_time` | 시료를 뜬 시각 (15분 간격) | 줄 세우는 기준 |
| `temp_lag37` | 37분 전 온도 (°C) | 입력 |
| `temp_mean10_lag37` | 37~46분 전 온도 평균 (°C) | 입력 |
| `o2_lag37` | 37분 전 산소 (%) | 입력 |
| `quality_index` | 조기 품질지표 (점) | 정답 |

입력은 모두 과거 값입니다. 빈 값은 없습니다.

> 교육용 가상 데이터입니다. 뒤쪽 어느 날부터 무언가가 달라집니다. 5단계에서 직접 찾아봅니다.

> **준비물** `data/case5_time_validation.csv` · Google Colab
> **진행 방법** Colab에서 새 노트북을 열고 **코드 1**부터 한 셀씩 붙여 넣어 실행합니다. 코드 아래 "실행 결과"와 내 화면이 같은지 맞춰 봅니다.
> **코드 규칙** 들여쓰기·`def`·`for`문 없이 위에서 아래로 한 줄씩 읽힙니다. 앞 셀을 건너뛰면 오류가 나니 순서대로 실행합니다.
> **모범 노트북** [lab2_soft_sensor.ipynb](https://colab.research.google.com/github/adminmrobo/AI_for_cement_produce/blob/main/practice_3labs/lab2_soft_sensor.ipynb)

## 준비 · 도구를 부르고 파일을 올린다

**코드 1**

```python
import pandas as pd                                    # 표를 다루는 도구
import matplotlib.pyplot as plt                        # 그래프를 그리는 도구
from sklearn.ensemble import RandomForestRegressor     # 랜덤포레스트 모델
from sklearn.model_selection import train_test_split   # 무작위로 나누는 도구
from sklearn.metrics import mean_absolute_error        # MAE(평균 몇 점 틀렸나)
```

다음 셀을 실행하고 `case5_time_validation.csv`를 골라 올리세요.

**코드 2**

```python
# 내 컴퓨터의 CSV 파일을 Colab에 올립니다
from google.colab import files
uploaded = files.upload()
```

**코드 3**

```python
df = pd.read_csv('case5_time_validation.csv')
# 시각으로 바꾸고 시간순으로 줄을 세웁니다
df['sample_time'] = pd.to_datetime(df['sample_time'])
df = df.sort_values('sample_time').reset_index(drop=True)
print('행과 열의 수:', df.shape)
df.head()
```

실행 결과

```text
행과 열의 수: (3836, 5)
```

실행 결과

```text
          sample_time  temp_lag37  temp_mean10_lag37  o2_lag37  quality_index
0 2026-10-01 01:00:00      1447.5             1447.8      2.60           73.0
1 2026-10-01 01:15:00      1444.7             1445.1      2.71           69.4
2 2026-10-01 01:30:00      1449.0             1449.9      2.61           71.5
3 2026-10-01 01:45:00      1428.1             1432.6      2.57           66.4
4 2026-10-01 02:00:00      1431.5             1430.6      2.69           67.4
```

## 1단계 · 데이터 특징을 본다

**코드 4**

```python
print('시작:', df['sample_time'].min())
print('끝  :', df['sample_time'].max())
print('빈 값의 수:', df.isna().sum().sum())
# 열마다 평균(mean), 최솟값(min), 최댓값(max)을 봅니다
df.drop(columns='sample_time').describe().round(2)
```

실행 결과

```text
시작: 2026-10-01 01:00:00
끝  : 2026-11-09 23:45:00
빈 값의 수: 0
```

실행 결과

```text
       temp_lag37  temp_mean10_lag37  o2_lag37  quality_index
count     3836.00            3836.00   3836.00        3836.00
mean      1446.94            1446.90      2.40          72.53
std         10.46              10.08      0.23           3.27
min       1408.10            1413.20      1.55          60.40
25%       1439.80            1439.90      2.24          70.40
50%       1447.00            1447.00      2.40          72.60
75%       1454.00            1453.70      2.55          74.70
max       1483.90            1485.30      3.38          83.50
```

## 2단계 · MAE를 손으로 계산한다

MAE는 **평균 몇 점 틀렸나**입니다. 교안 36쪽의 예를 그대로 계산해 봅니다.

**코드 5**

```python
error1 = abs(70 - 68)    # 실제 70점, 예측 68점 → 2점 틀림
error2 = abs(75 - 78)    # 실제 75점, 예측 78점 → 3점 틀림
print('손으로 구한 MAE:', (error1 + error2) / 2)
print('도구로 구한 MAE:', mean_absolute_error([70, 75], [68, 78]))
```

실행 결과

```text
손으로 구한 MAE: 2.5
도구로 구한 MAE: 2.5
```

## 3단계 · 실험 A — 무작위로 섞어 나눈다

**랜덤포레스트**는 스무고개처럼 "온도가 1,450도보다 높은가?" 같은 질문을 이어 답을 내는 나무를 여러 그루 만들고, 그 답을 평균 내는 모델입니다. 여기서는 100그루를 씁니다.

- `fit` : 문제와 정답을 보고 공부하기
- `predict` : 새 문제에 답하기

**코드 6**

```python
# 입력(문제) X 와 정답 y 를 나눕니다
X = df[['temp_lag37', 'temp_mean10_lag37', 'o2_lag37']]
y = df['quality_index']
# 행을 섞어서 80%는 공부용, 20%는 시험용으로 나눕니다
X_train_A, X_test_A, y_train_A, y_test_A = train_test_split(X, y, test_size=0.2, random_state=42)
print('공부용:', len(X_train_A), '행 / 시험용:', len(X_test_A), '행')
```

실행 결과

```text
공부용: 3068 행 / 시험용: 768 행
```

**코드 7**

```python
model_A = RandomForestRegressor(n_estimators=100, random_state=42)   # 나무 100그루
model_A.fit(X_train_A, y_train_A)                                    # 공부하기
pred_A = model_A.predict(X_test_A)                                   # 시험 보기
mae_A = mean_absolute_error(y_test_A, pred_A)                        # 채점하기
print('무작위 분할 MAE:', round(mae_A, 2), '점')
```

실행 결과

```text
무작위 분할 MAE: 1.07 점
```

평균 1점쯤 틀립니다. 좋아 보입니다. 그런데 이 시험은 10시 정각과 10시 30분으로 공부하고 10시 15분을 맞히는 시험에 가깝습니다.

## 4단계 · 실험 B — 과거로 공부하고 미래로 시험한다

모델도 입력도 그대로이고, **나누는 방법만** 바꿉니다. 공부용과 시험용 사이에는 60분(4행)을 비웁니다.

**코드 8**

```python
cut = int(len(df) * 0.8)     # 앞쪽 80%가 끝나는 자리
gap = 4                      # 15분 × 4행 = 60분 비우기
X_train_B = X.iloc[:cut]         # 앞쪽 = 과거
y_train_B = y.iloc[:cut]
X_test_B = X.iloc[cut + gap:]    # 뒤쪽 = 미래
y_test_B = y.iloc[cut + gap:]
time_B = df['sample_time'].iloc[cut + gap:]
print('공부 기간 끝  :', df['sample_time'].iloc[cut - 1])
print('시험 기간 시작:', df['sample_time'].iloc[cut + gap])
```

실행 결과

```text
공부 기간 끝  : 2026-11-01 23:45:00
시험 기간 시작: 2026-11-02 01:00:00
```

**코드 9**

```python
model_B = RandomForestRegressor(n_estimators=100, random_state=42)   # 똑같은 모델
model_B.fit(X_train_B, y_train_B)
pred_B = model_B.predict(X_test_B)
mae_B = mean_absolute_error(y_test_B, pred_B)
print('시간순 + gap MAE:', round(mae_B, 2), '점')
```

실행 결과

```text
시간순 + gap MAE: 1.67 점
```

**코드 10**

```python
# 교안 47쪽 표를 채웁니다
result = pd.DataFrame({'split': ['Random', 'Time order + gap'], 'MAE': [round(mae_A, 2), round(mae_B, 2)]})
result
```

실행 결과

```text
              split   MAE
0            Random  1.07
1  Time order + gap  1.67
```

같은 AI인데 미래로 시험하니 오차가 1.07점에서 1.67점으로 커졌습니다. 현장에서 쓸 점수는 **시간순 점수**입니다. (라이브러리 버전에 따라 끝자리 0.01점쯤은 다를 수 있습니다.)

**코드 11**

```python
# 시험 기간의 처음 이틀(15분 × 192행)만 실제 품질과 예측을 겹쳐 봅니다
plt.figure(figsize=(11, 4))
plt.plot(time_B.head(192), y_test_B.head(192), color='gray', label='Actual')
plt.plot(time_B.head(192), pred_B[:192], color='darkorange', linestyle='--', label='Predicted')
plt.title('Actual vs predicted quality (first 2 days of the future period)')
plt.xlabel('Time')
plt.ylabel('Quality (points)')
plt.legend()
plt.show()
```

실행 결과

![Actual vs predicted quality (first 2 days of the future period)](img/lab2_1.png)

모양은 잘 따라가는데, 예측선이 실제선보다 위에 떠 있는 때가 많습니다.

## 5단계 · 왜 미래에서 더 틀렸을까?

**코드 12**

```python
# 시험 기간의 오차(실제 - 예측)를 날짜별로 평균 냅니다
check = pd.DataFrame({'date': time_B.dt.strftime('%m-%d'), 'error': y_test_B - pred_B})
daily_error = check.groupby('date')['error'].mean()
plt.figure(figsize=(11, 4))
plt.bar(daily_error.index, daily_error, color='darkorange')
plt.axhline(0, color='black', linewidth=1)
plt.title('Daily mean error (actual - predicted)')
plt.xlabel('Date')
plt.ylabel('Error (points)')
plt.show()
print(daily_error.round(2))
```

실행 결과

![Daily mean error (actual - predicted)](img/lab2_2.png)

실행 결과

```text
date
11-02   -1.73
11-03   -1.87
11-04   -1.78
11-05   -1.79
11-06   -0.89
11-07   -1.34
11-08   -1.26
11-09   -2.05
Name: error, dtype: float64
```

여드레 내내 막대가 모두 아래(마이너스)를 향합니다. 실제 품질이 예측보다 매일 낮았다는 뜻입니다. 우연한 오차라면 위아래로 섞여야 합니다. 입력 온도를 확인해 봅니다.

**코드 13**

```python
# 40일 동안의 하루 평균 온도와 하루 평균 품질
date = df['sample_time'].dt.date
daily_temp = df.groupby(date)['temp_lag37'].mean()
daily_quality = df.groupby(date)['quality_index'].mean()
plt.figure(figsize=(11, 6))
plt.subplot(2, 1, 1)
plt.plot(daily_temp, marker='o', color='teal')
plt.title('Daily mean temperature')
plt.ylabel('Temperature (C)')
plt.subplot(2, 1, 2)
plt.plot(daily_quality, marker='o', color='darkorange')
plt.title('Daily mean quality')
plt.ylabel('Quality (points)')
plt.tight_layout()
plt.show()
```

실행 결과

![Daily mean temperature / Daily mean quality](img/lab2_3.png)

11월 2일부터 온도 숫자가 전보다 7도쯤 높아졌는데 품질은 그만큼 오르지 않았습니다. 이 데이터는 **온도 센서를 교체한 뒤 눈금이 달라진 상황**을 흉내 낸 것입니다.

무작위 분할은 교체 뒤의 데이터도 공부에 섞어 썼기 때문에 이 문제를 가렸습니다. 시간순 시험은 그대로 드러냈습니다.

## 정리 · 교안 44쪽 다섯 가지 질문

| 질문 | 오늘의 답 |
|---|---|
| Q1 미래 정보가 입력에 들어갔나? | 아니다. 모두 37분 이전 값이다 |
| Q2 측정 시각과 등록 시각을 구분했나? | 이 표에는 등록 시각이 없다. 현장에서는 따로 확인한다 |
| Q3 정지·기동 구간은 처리했나? | 이 표에는 상태 열이 없다. 실습 1의 방법으로 먼저 거른다 |
| Q4 미래 구간의 MAE는? | 1.67점 |
| Q5 새 실측으로 다시 평가할 계획인가? | 센서 교체 뒤 데이터를 모아 다시 공부시킨다 |

**바꿔 보기** — 4단계의 `0.8`을 `0.9`로 바꾸면 교체 뒤 데이터가 공부용에 조금 들어갑니다. MAE가 어떻게 달라지나요? (원인을 배우는 연습입니다. 실제 평가에서는 점수를 보고 나누는 자리를 바꾸지 않습니다.)

**제출물** — MAE 비교표, 날짜별 오차 그래프, 판정(사용 검토 / 보완 후 재검증 / 보류)과 이유 한 줄
