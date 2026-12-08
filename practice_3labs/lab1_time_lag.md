# 실습 1 · 시계를 맞추고 숨은 37분을 찾는다

**교안** 「온도를 바꿨는데, 품질은 왜 나중에 달라질까?」 1부·2부 (4~24쪽)  ·  **데이터** `case3_stop_startup.csv`  ·  **시간** 약 25분

**오늘의 질문** — 가마 온도를 바꾸면 품질은 몇 분 뒤에 반응할까?

| 순서 | 하는 일 | 남는 결과물 |
|---|---|---|
| 1단계 | 데이터 특징 보기 | 기록 간격, 운전 상태별 행 수 |
| 2단계 | 시간축 그래프 그리기 | 온도·품질 그래프 |
| 3단계 | 0~60분 시차 비교하기 | 시차 곡선 |
| 4단계 | 정지·기동 구간 빼고 다시 비교하기 | 제외 건수, 새 시차 곡선 |
| 5단계 | 37분 전 값을 붙인 학습표 만들기 | 실습 2에서 쓰는 모양의 표 |

### 데이터 특징

가상 시멘트 공장의 4일치 운전 기록입니다. 1분에 한 행씩, 모두 5,760행입니다.

| 열 | 뜻 | 특징 |
|---|---|---|
| `time` | 기록 시각 | 1분 간격 |
| `operation_state` | 운전 상태 | RUN 안정 운전, STOP 정지, STARTUP 기동, MAINTENANCE 정비 |
| `kiln_temp` | 가마(킬른) 온도 | °C, 1분마다 |
| `mill_power` | 분쇄 전력 | kW, 1분마다 |
| `o2_pct` | 가마 출구 산소 농도 | %, 1분마다 |
| `quality_index` | 조기 품질지표 | 점, **15분마다**. 나머지 행은 비어 있음 |

> 교육용 가상 데이터입니다. 37분 지연은 수업용 가정이며, 실제 공장의 지연은 그 공장의 데이터로 찾아야 합니다.

> **준비물** `data/case3_stop_startup.csv` · Google Colab
> **진행 방법** Colab에서 새 노트북을 열고 **코드 1**부터 한 셀씩 붙여 넣어 실행합니다. 코드 아래 "실행 결과"와 내 화면이 같은지 맞춰 봅니다.
> **코드 규칙** 들여쓰기·`def`·`for`문 없이 위에서 아래로 한 줄씩 읽힙니다. 앞 셀을 건너뛰면 오류가 나니 순서대로 실행합니다.
> **모범 노트북** [lab1_time_lag.ipynb](https://colab.research.google.com/github/adminmrobo/AI_for_cement_produce/blob/main/practice_3labs/lab1_time_lag.ipynb)

## 준비 · 도구를 부르고 파일을 올린다

**코드 1**

```python
# 오늘 쓸 도구 두 개를 부릅니다
import pandas as pd               # 표를 다루는 도구
import matplotlib.pyplot as plt   # 그래프를 그리는 도구
```

다음 셀을 실행하면 **[파일 선택]** 버튼이 나옵니다. `case3_stop_startup.csv`를 골라 올리세요.

**코드 2**

```python
# 내 컴퓨터의 CSV 파일을 Colab에 올립니다
from google.colab import files
uploaded = files.upload()
```

**코드 3**

```python
# 올린 파일을 표로 읽습니다. 이 표의 이름은 df 입니다
df = pd.read_csv('case3_stop_startup.csv')
print('행과 열의 수:', df.shape)
df.head()
```

실행 결과

```text
행과 열의 수: (5760, 6)
```

실행 결과

```text
               time operation_state  kiln_temp  mill_power  o2_pct  \
0  2026-11-09 00:00             RUN     1445.0      3200.0    2.40   
1  2026-11-09 00:01             RUN     1445.4      3218.0    2.39   
2  2026-11-09 00:02             RUN     1445.2      3211.0    2.37   
3  2026-11-09 00:03             RUN     1444.7      3222.0    2.37   
4  2026-11-09 00:04             RUN     1444.9      3206.0    2.40   

   quality_index  
0            NaN  
1            NaN  
2            NaN  
3            NaN  
4            NaN  
```

`quality_index`의 `NaN`은 "값이 없음"입니다. 이 시각에는 품질을 재지 않았습니다.

## 1단계 · 데이터 특징을 본다

**코드 4**

```python
# 글자로 된 시각을 진짜 시각으로 바꾸고, 빠른 시각부터 줄을 세웁니다
df['time'] = pd.to_datetime(df['time'])
df = df.sort_values('time').reset_index(drop=True)
# 바로 앞 행과 몇 분 차이인지 셉니다
print(df['time'].diff().value_counts())
```

실행 결과

```text
time
0 days 00:01:00    5759
Name: count, dtype: int64
```

모든 행이 1분 간격입니다. 그래서 이 표에서는 **1행 이동 = 1분 이동**입니다.

**코드 5**

```python
# 품질을 잰 횟수와 재지 않은 횟수
print('품질을 잰 행:', df['quality_index'].notna().sum())
print('품질이 빈 행:', df['quality_index'].isna().sum())
# 빈 값을 0점으로 채우면 평균이 어떻게 될까요?
print('잰 값만 평균:', round(df['quality_index'].mean(), 2))
print('0점으로 채운 평균:', round(df['quality_index'].fillna(0).mean(), 2))
```

실행 결과

```text
품질을 잰 행: 352
품질이 빈 행: 5408
잰 값만 평균: 68.55
0점으로 채운 평균: 4.19
```

0점으로 채우면 평균이 크게 무너집니다. **재지 않은 값은 0점이 아니므로** 그대로 비워 둡니다. (교안 8쪽 퀴즈)

**코드 6**

```python
# 운전 상태마다 몇 분씩 있었는지 셉니다
print(df['operation_state'].value_counts())
```

실행 결과

```text
operation_state
RUN            4985
STARTUP         360
MAINTENANCE     270
STOP            145
Name: count, dtype: int64
```

## 2단계 · 시간축 그래프를 그린다

**코드 7**

```python
# 처음 12시간(720분)만 잘라서 봅니다
part = df.head(720)
part_q = part.dropna(subset=['quality_index'])   # 품질을 잰 행만
plt.figure(figsize=(11, 6))
plt.subplot(2, 1, 1)
plt.plot(part['time'], part['kiln_temp'], color='teal')
plt.title('Kiln temperature (every 1 min)')
plt.ylabel('Temperature (C)')
plt.subplot(2, 1, 2)
plt.plot(part_q['time'], part_q['quality_index'], marker='o', color='darkorange')
plt.title('Quality index (every 15 min)')
plt.ylabel('Quality (points)')
plt.xlabel('Time')
plt.tight_layout()
plt.show()
```

실행 결과

![Kiln temperature (every 1 min) / Quality index (every 15 min)](img/lab1_1.png)

위아래 두 선의 모양을 견줘 보세요. 온도가 먼저 움직이고, 품질이 조금 늦게 비슷한 모양으로 따라옵니다.

## 3단계 · 몇 분을 옮기면 가장 잘 맞을까?

- `shift(37)` : 온도를 37행 아래로 밉니다. 그러면 각 행에 **37분 전 온도**가 놓입니다.
- `corr` : 두 값이 함께 움직이는 정도(상관계수)입니다. 1에 가까울수록 같은 방향으로 움직입니다.

**코드 8**

```python
# 교안 15쪽의 후보 네 개를 하나씩 계산합니다
print(' 0분:', round(df['quality_index'].corr(df['kiln_temp'].shift(0)), 3))
print('20분:', round(df['quality_index'].corr(df['kiln_temp'].shift(20)), 3))
print('37분:', round(df['quality_index'].corr(df['kiln_temp'].shift(37)), 3))
print('50분:', round(df['quality_index'].corr(df['kiln_temp'].shift(50)), 3))
```

실행 결과

```text
 0분: 0.722
20분: 0.84
37분: 0.903
50분: 0.889
```

이번에는 0분부터 60분까지 61개 후보를 한 번에 계산합니다. `shift`에 숫자 목록을 주면 옮긴 열을 한꺼번에 만들어 줍니다.

**코드 9**

```python
minutes = list(range(0, 61))                      # 0, 1, 2, ... 60
shifted = df['kiln_temp'].shift(minutes)          # 0~60분 옮긴 온도 열 61개
corr_all = shifted.corrwith(df['quality_index'])  # 열마다 품질과의 상관계수
corr_all.index = minutes                          # 이름표를 '분'으로 바꾸기
print('가장 잘 맞는 시차:', corr_all.idxmax(), '분')
print('그때 상관계수:', round(corr_all.max(), 3))
```

실행 결과

```text
가장 잘 맞는 시차: 39 분
그때 상관계수: 0.905
```

39분이 나왔습니다. 그런데 이 계산에는 공장이 멈췄던 시간이 섞여 있습니다. 4단계에서 빼고 다시 해 봅니다.

## 4단계 · 정지·기동 구간을 표시하고 뺀다

**코드 10**

```python
# 안정 운전(RUN)과 그 밖의 상태를 다른 색으로 그립니다
run = df[df['operation_state'] == 'RUN']
not_run = df[df['operation_state'] != 'RUN']
plt.figure(figsize=(11, 4))
plt.scatter(run['time'], run['kiln_temp'], s=2, color='teal', label='RUN')
plt.scatter(not_run['time'], not_run['kiln_temp'], s=4, color='darkorange', label='STOP / STARTUP / MAINTENANCE')
plt.title('Kiln temperature by operation state')
plt.xlabel('Time')
plt.ylabel('Temperature (C)')
plt.legend()
plt.show()
```

실행 결과

![Kiln temperature by operation state](img/lab1_2.png)

품질은 과거 온도의 영향을 받습니다. 지금이 RUN이어도 조금 전에 멈춰 있었다면 그 영향이 남습니다.
그래서 **지난 60분 내내 RUN이었던 행**만 남깁니다. (교안 20쪽 '지연의 그림자')

**코드 11**

```python
# RUN이면 1, 아니면 0
df['is_run'] = (df['operation_state'] == 'RUN').astype(int)
# 지금과 지난 60분(모두 61행) 가운데 가장 작은 값. 1이면 내내 RUN이었다는 뜻
df['run_60min'] = df['is_run'].rolling(61).min()
# 몇 건을 쓰고 몇 건을 뺐는지 꼭 적어 둡니다
quality_rows = df['quality_index'].notna().sum()
stable_rows = df[df['run_60min'] == 1]['quality_index'].notna().sum()
print('품질을 잰 행:', quality_rows)
print('쓰는 행:', stable_rows)
print('뺀 행:', quality_rows - stable_rows)
```

실행 결과

```text
품질을 잰 행: 352
쓰는 행: 308
뺀 행: 44
```

뺀 행에는 정지·기동과 이어진 행 말고도, 기록이 60분 쌓이기 전인 맨 앞 행도 들어 있습니다.

**코드 12**

```python
# 안정 운전 행만 골라 시차 비교를 다시 합니다
stable = df['run_60min'] == 1
corr_run = shifted[stable].corrwith(df['quality_index'][stable])
corr_run.index = minutes
print('가장 잘 맞는 시차:', corr_run.idxmax(), '분')
print('그때 상관계수:', round(corr_run.max(), 3))
print('상관계수 0.95 이상인 시차:', corr_run[corr_run >= 0.95].index.min(), '~', corr_run[corr_run >= 0.95].index.max(), '분')
```

실행 결과

```text
가장 잘 맞는 시차: 37 분
그때 상관계수: 0.961
상관계수 0.95 이상인 시차: 35 ~ 39 분
```

**코드 13**

```python
plt.figure(figsize=(11, 4))
plt.plot(corr_all, color='gray', linestyle='--', label='All rows')
plt.plot(corr_run, color='teal', linewidth=2, label='Stable RUN rows')
plt.axvline(corr_run.idxmax(), color='darkorange', label='Best lag (stable RUN)')
plt.title('Correlation between quality and shifted temperature')
plt.xlabel('Lag (minutes)')
plt.ylabel('Correlation')
plt.legend()
plt.show()
```

실행 결과

![Correlation between quality and shifted temperature](img/lab1_3.png)

안정 운전만 보면 봉우리가 **37분**에 섭니다. 봉우리 둘레도 높으므로 "정확히 37분"보다 "35~39분쯤"으로 읽는 편이 안전합니다.
상관이 높다고 원인이 증명된 것은 아닙니다. 제품이 이동하는 시간과 맞는지 현장에서 확인해야 합니다.

## 5단계 · 37분 전 값을 붙여 학습표를 만든다

**코드 14**

```python
df['temp_lag37'] = df['kiln_temp'].shift(37)                      # 37분 전 온도
df['temp_mean10_lag37'] = df['kiln_temp'].rolling(10).mean().shift(37)   # 37~46분 전 온도 평균
df['o2_lag37'] = df['o2_pct'].shift(37)                           # 37분 전 산소
# 안정 운전이고 품질을 잰 행만 남깁니다
table = df[df['run_60min'] == 1].dropna(subset=['quality_index'])
table = table[['time', 'temp_lag37', 'temp_mean10_lag37', 'o2_lag37', 'quality_index']].reset_index(drop=True)
print('학습표 크기:', table.shape)
table.head()
```

실행 결과

```text
학습표 크기: (308, 5)
```

실행 결과

```text
                 time  temp_lag37  temp_mean10_lag37  o2_lag37  quality_index
0 2026-11-09 01:15:00      1441.9            1442.80      2.45           70.0
1 2026-11-09 01:30:00      1442.3            1441.96      2.45           72.5
2 2026-11-09 01:45:00      1443.5            1444.73      2.59           71.5
3 2026-11-09 02:00:00      1447.9            1446.86      2.41           73.2
4 2026-11-09 02:15:00      1447.0            1447.08      2.48           72.2
```

**한 행이 문제 하나**입니다. 앞의 세 값이 문제(입력)이고 `quality_index`가 정답입니다. 실습 2는 이 모양의 표로 시작합니다.

**코드 15**

```python
# 같은 시각 온도와 37분 전 온도를 나란히 비교합니다
now = df[df['run_60min'] == 1].dropna(subset=['quality_index'])
plt.figure(figsize=(11, 4.5))
plt.subplot(1, 2, 1)
plt.scatter(now['kiln_temp'], now['quality_index'], s=12, color='gray')
plt.title('Same-time temperature')
plt.xlabel('Temperature (C)')
plt.ylabel('Quality (points)')
plt.subplot(1, 2, 2)
plt.scatter(now['temp_lag37'], now['quality_index'], s=12, color='teal')
plt.title('Temperature 37 min before')
plt.xlabel('Temperature (C)')
plt.ylabel('Quality (points)')
plt.tight_layout()
plt.show()
```

실행 결과

![Same-time temperature / Temperature 37 min before](img/lab1_4.png)

같은 데이터인데 시간만 맞춰도 흩어진 점이 한 줄로 모입니다.

## 정리

- 결합의 기준은 행 번호가 아니라 **시각**이다.
- 정지·기동 구간을 빼니 시차 후보가 39분에서 37분으로 바뀌었다.
- `shift(37)`은 37**행** 이동이다. 5분 간격 표라면 185분 이동이 된다.

**바꿔 보기** — 4단계의 `rolling(61)`을 `rolling(1)`로 바꾸면 '지금만 RUN'인 행까지 들어옵니다. 쓰는 행 수와 시차 곡선이 어떻게 달라지나요?

**제출물** — 시차 곡선 1장, 쓴 행·뺀 행 수, 우리 조가 고른 시차 범위와 이유 한 줄
