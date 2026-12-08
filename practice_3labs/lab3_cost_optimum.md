# 실습 3 · 값을 붙이면 답이 달라진다

**교안** 「값을 붙이면 답이 달라진다」 (공정비용을 고려한 최적화)  ·  **데이터** `cement_fuel_optimum.csv`  ·  **시간** 약 30분

**오늘의 질문** — 품질을 지키면서 연료비가 가장 적게 드는 운전 조건은 어디일까?

| 순서 | 하는 일 | 남는 결과물 |
|---|---|---|
| 1단계 | 원가를 손으로 계산하기 | 58,400원 검산 |
| 2단계 | 데이터 특징 보기 | 연료 가격 그래프 |
| 3단계 | 품질 계산기와 열량 계산기 만들기 | RMSE, 여유분 |
| 4단계 | 모든 후보를 계산해 가장 싼 조건 찾기 | 답 ①②③ 비교표 |
| 5단계 | 가격을 바꿔 보기 | 1주·12주 비교표 |

교안의 세 줄을 이 데이터에 맞춰 쓰면 이렇습니다.

| 교안의 말 | 교안의 예 (배합) | 오늘 실습 (연료) |
|---|---|---|
| 바꿀 것 | 클링커·슬래그 비율, 분말도 | 가마 온도, 폐기물 연료 비율 |
| 줄일 것 | 시멘트 1톤 원가 | 클링커 1톤 연료비 |
| 지킬 것 | 예측 강도 ≥ 목표 + 여유분 | 예측 품질 ≥ 합격선 + 여유분 |

### 데이터 특징

12주 동안 1시간마다 기록한 2,016행입니다. 온도는 37분 시차를 이미 맞춘 값입니다.

| 열 | 뜻 | 단위 |
|---|---|---|
| `sample_time`, `week` | 기록 시각, 몇 번째 주 | 1~12주 |
| `kiln_temp` | 가마 온도 | °C |
| `o2_pct` | 산소 농도 | % |
| `waste_ratio` | 전체 열량 가운데 폐기물 연료가 맡은 몫 | % |
| `heat_gj_t` | 클링커 1톤을 굽는 데 든 열량 | GJ/톤 |
| `coal_price_krw_gj`, `waste_price_krw_gj` | 석탄 가격, 폐기물 연료 가격 | 원/GJ |
| `fuel_cost_krw_t` | 클링커 1톤당 연료비 | 원/톤 |
| `co2_kg_t`, `waste_used_kg_t` | 연료 CO₂, 처리한 폐기물 | kg/톤 |
| `quality_index` | 품질지표 (70점 이상 합격) | 점 |

> 교육용 가상 데이터와 가상 단가입니다. 교안의 배합 데이터(2,000개 배치)는 붙임에 없어서, 같은 분석 순서를 연료 데이터에 적용합니다.

> **준비물** `data/cement_fuel_optimum.csv` · Google Colab
> **진행 방법** Colab에서 새 노트북을 열고 **코드 1**부터 한 셀씩 붙여 넣어 실행합니다. 코드 아래 "실행 결과"와 내 화면이 같은지 맞춰 봅니다.
> **코드 규칙** 들여쓰기·`def`·`for`문 없이 위에서 아래로 한 줄씩 읽힙니다. 앞 셀을 건너뛰면 오류가 나니 순서대로 실행합니다.
> **모범 노트북** [lab3_cost_optimum.ipynb](https://colab.research.google.com/github/adminmrobo/AI_for_cement_produce/blob/main/practice_3labs/lab3_cost_optimum.ipynb)

## 준비 · 도구를 부르고 파일을 올린다

**코드 1**

```python
import pandas as pd                                 # 표를 다루는 도구
import matplotlib.pyplot as plt                     # 그래프를 그리는 도구
from sklearn.linear_model import LinearRegression   # 선형회귀 모델
```

다음 셀을 실행하고 `cement_fuel_optimum.csv`를 골라 올리세요.

**코드 2**

```python
# 내 컴퓨터의 CSV 파일을 Colab에 올립니다
from google.colab import files
uploaded = files.upload()
```

**코드 3**

```python
df = pd.read_csv('cement_fuel_optimum.csv')
print('행과 열의 수:', df.shape)
df.head()
```

실행 결과

```text
행과 열의 수: (2016, 12)
```

실행 결과

```text
        sample_time  week  kiln_temp  o2_pct  waste_ratio  heat_gj_t  \
0  2026-09-07 00:00     1     1422.8    2.42          3.0      3.035   
1  2026-09-07 01:00     1     1427.4    2.63          3.7      3.051   
2  2026-09-07 02:00     1     1425.9    2.66          2.9      3.050   
3  2026-09-07 03:00     1     1430.7    2.43          4.2      3.129   
4  2026-09-07 04:00     1     1424.0    2.50          4.1      3.036   

   coal_price_krw_gj  waste_price_krw_gj  fuel_cost_krw_t  co2_kg_t  \
0             7650.0              1550.0          22660.0     286.7   
1             7650.0              1550.0          22653.0     287.2   
2             7650.0              1550.0          22794.0     288.3   
3             7650.0              1550.0          23132.0     293.6   
4             7650.0              1550.0          22469.0     285.1   

   waste_used_kg_t  quality_index  
0              6.1           71.1  
1              7.5           72.2  
2              5.9           70.0  
3              8.8           70.9  
4              8.3           68.2  
```

## 1단계 · 원가를 손으로 계산한다

파일을 쓰기 전에 교안의 기준 배합부터 계산합니다. **원가 = (비율 × 단가)를 모두 더한 값 + 전기요금**입니다.

**코드 4**

```python
# 기준 배합: 클링커 0.80, 슬래그 0.10, 석회석 0.05, 석고 0.05, 전기 40 kWh
base_cost = 0.80*60000 + 0.10*25000 + 0.05*8000 + 0.05*30000 + 40*150
# 대안 배합: 클링커 0.70, 슬래그 0.20 (슬래그가 늘어 전기는 43 kWh)
alt_cost = 0.70*60000 + 0.20*25000 + 0.05*8000 + 0.05*30000 + 43*150
print('기준 배합 원가:', round(base_cost), '원/톤')
print('대안 배합 원가:', round(alt_cost), '원/톤')
print('차이:', round(base_cost - alt_cost), '원/톤')
```

실행 결과

```text
기준 배합 원가: 58400 원/톤
대안 배합 원가: 55350 원/톤
차이: 3050 원/톤
```

교안의 58,400원, 55,350원과 같습니다. 이제 같은 생각을 연료에 씁니다.

**연료비 = 열량 × (석탄 몫 × 석탄 가격 + 폐기물 몫 × 폐기물 가격)**

**코드 5**

```python
# 첫 번째 행의 연료비를 직접 계산해 표의 값과 맞춰 봅니다
first = df.iloc[0]
waste_part = first['waste_ratio'] / 100    # 폐기물 몫 (3% → 0.03)
coal_part = 1 - waste_part                 # 석탄 몫
my_cost = first['heat_gj_t'] * (coal_part * first['coal_price_krw_gj'] + waste_part * first['waste_price_krw_gj'])
print('직접 계산한 연료비:', round(my_cost), '원/톤')
print('표에 적힌 연료비  :', round(first['fuel_cost_krw_t']), '원/톤')
```

실행 결과

```text
직접 계산한 연료비: 22662 원/톤
표에 적힌 연료비  : 22660 원/톤
```

몇 원 차이는 표의 열량을 소수 셋째 자리까지만 적었기 때문입니다. 식이 맞는 것을 확인했습니다.

## 2단계 · 데이터 특징을 본다

**코드 6**

```python
# 주마다 연료 가격이 얼마였는지 모읍니다 (한 주 안에서는 가격이 같습니다)
price = df.groupby('week')[['coal_price_krw_gj', 'waste_price_krw_gj']].first()
plt.figure(figsize=(11, 4))
plt.plot(price['coal_price_krw_gj'], marker='o', color='gray', label='Coal')
plt.plot(price['waste_price_krw_gj'], marker='o', color='teal', label='Waste fuel')
plt.title('Fuel price by week')
plt.xlabel('Week')
plt.ylabel('Price (KRW/GJ)')
plt.legend()
plt.show()
```

실행 결과

![Fuel price by week](img/lab3_1.png)

**코드 7**

```python
plt.figure(figsize=(11, 4.5))
plt.subplot(1, 2, 1)
plt.scatter(df['kiln_temp'], df['quality_index'], s=6, color='teal')
plt.axhline(70, color='red', linestyle='--')
plt.title('Quality vs temperature')
plt.xlabel('Temperature (C)')
plt.ylabel('Quality (points)')
plt.subplot(1, 2, 2)
plt.scatter(df['waste_ratio'], df['quality_index'], s=6, color='darkorange')
plt.axhline(70, color='red', linestyle='--')
plt.title('Quality vs waste fuel ratio')
plt.xlabel('Waste fuel ratio (%)')
plt.ylabel('Quality (points)')
plt.tight_layout()
plt.show()
```

실행 결과

![Quality vs temperature / Quality vs waste fuel ratio](img/lab3_2.png)

온도가 너무 낮으면 품질이 떨어지고, 폐기물 연료가 너무 많아도 품질이 떨어집니다. 빨간 점선이 합격선 70점입니다.

## 3단계 · 계산기 두 대를 만든다

- **품질 계산기** : 온도와 폐기물 비율을 넣으면 품질 점수가 나온다
- **열량 계산기** : 온도와 폐기물 비율을 넣으면 필요한 열량이 나온다

직선만으로는 올라갔다 내려오는 언덕을 그릴 수 없어서, 제곱한 열과 곱한 열을 더 넣습니다.

**코드 8**

```python
df['t'] = df['kiln_temp'] - 1450          # 1450도에서 얼마나 떨어졌나
df['t2'] = df['t'] * df['t']              # 온도의 제곱 (언덕 모양)
df['w2'] = df['waste_ratio'] * df['waste_ratio']   # 폐기물 비율의 제곱
df['tw'] = df['t'] * df['waste_ratio']    # 온도와 폐기물이 함께 주는 효과
inputs = ['t', 't2', 'waste_ratio', 'w2', 'tw']
# 실습 2처럼 시간 순서로 나눕니다: 1~10주 공부, 11~12주 시험
train = df[df['week'] <= 10]
test = df[df['week'] >= 11]
print('공부용:', len(train), '행 / 시험용:', len(test), '행')
```

실행 결과

```text
공부용: 1680 행 / 시험용: 336 행
```

**코드 9**

```python
quality_model = LinearRegression()
quality_model.fit(train[inputs], train['quality_index'])     # 품질 계산기 공부
heat_model = LinearRegression()
heat_model.fit(train[inputs], train['heat_gj_t'])            # 열량 계산기 공부
# 시험 기간에서 품질 계산기가 얼마나 틀리는지 잽니다
error = test['quality_index'] - quality_model.predict(test[inputs])
rmse = (error ** 2).mean() ** 0.5        # RMSE: 보통 이만큼 틀린다
margin = 1.65 * rmse                     # 여유분 (교안: 1.65 × RMSE)
print('품질 RMSE:', round(rmse, 2), '점')
print('여유분   :', round(margin, 2), '점')
```

실행 결과

```text
품질 RMSE: 0.9 점
여유분   : 1.49 점
```

계산기는 보통 0.9점쯤 틀립니다. 예측이 딱 70점이면 실제로는 절반쯤 70점에 못 미칩니다. 그래서 **70점 + 여유분 약 1.5점**을 지킬 선으로 씁니다.

## 4단계 · 모든 후보를 계산해 가장 싼 조건을 찾는다

온도 64가지(1415~1478°C)와 폐기물 비율 41가지(0~40%)를 모두 짝지어 봅니다. 데이터가 있는 범위 안에서만 찾습니다.

**코드 10**

```python
temps = pd.DataFrame({'kiln_temp': range(1415, 1479)})
wastes = pd.DataFrame({'waste_ratio': range(0, 41)})
cand = temps.merge(wastes, how='cross')      # 모든 짝 만들기
# 공부할 때와 똑같은 열을 만듭니다
cand['t'] = cand['kiln_temp'] - 1450
cand['t2'] = cand['t'] * cand['t']
cand['w2'] = cand['waste_ratio'] * cand['waste_ratio']
cand['tw'] = cand['t'] * cand['waste_ratio']
# 후보마다 품질과 열량을 예측합니다
cand['quality'] = quality_model.predict(cand[inputs])
cand['heat'] = heat_model.predict(cand[inputs])
print('후보의 수:', len(cand))
```

실행 결과

```text
후보의 수: 2624
```

**코드 11**

```python
# 1주 가격으로 후보마다 연료비를 계산합니다
coal_1 = price.loc[1, 'coal_price_krw_gj']
waste_1 = price.loc[1, 'waste_price_krw_gj']
cand['cost_w1'] = cand['heat'] * ((1 - cand['waste_ratio']/100) * coal_1 + cand['waste_ratio']/100 * waste_1)
print('1주 석탄 가격:', coal_1, '원/GJ, 폐기물 연료 가격:', waste_1, '원/GJ')
```

실행 결과

```text
1주 석탄 가격: 7650.0 원/GJ, 폐기물 연료 가격: 1550.0 원/GJ
```

이제 질문을 세 번 바꿔 봅니다. `idxmax`는 가장 큰 행, `idxmin`은 가장 작은 행의 번호를 알려 줍니다.

**코드 12**

```python
# 답 ① 품질만 최대로
best1 = cand.loc[cand['quality'].idxmax()]
# 답 ② 연료비 최소, 예측 품질 70점 이상
pass70 = cand[cand['quality'] >= 70]
best2 = pass70.loc[pass70['cost_w1'].idxmin()]
# 답 ③ 연료비 최소, 예측 품질 70점 + 여유분 이상
safe = cand[cand['quality'] >= 70 + margin]
best3 = safe.loc[safe['cost_w1'].idxmin()]
# 세 답을 한 표에 모읍니다
answer = pd.DataFrame([best1, best2, best3])[['kiln_temp', 'waste_ratio', 'quality', 'cost_w1']]
answer.index = ['1 best quality', '2 min cost, q>=70', '3 min cost, q>=70+margin']
answer.round({'quality': 2, 'cost_w1': 0})
```

실행 결과

```text
                          kiln_temp  waste_ratio  quality  cost_w1
1 best quality               1460.0         11.0    73.30  24497.0
2 min cost, q>=70            1444.0         40.0    70.00  18473.0
3 min cost, q>=70+margin     1452.0         34.0    71.51  20041.0
```

**무엇을 줄일지, 어디에 선을 그을지에 따라 답이 달라집니다.**

- ① 품질만 보면 가장 비싸다.
- ② 가장 싸지만 예측이 70점에 딱 붙어 있어 절반은 불합격할 수 있다.
- ③ 여유분을 두면 ②보다 조금 더 내지만 ①보다는 싸다. **오늘의 추천은 ③**이다.

**코드 13**

```python
# 지도처럼 봅니다. 색 = 연료비, 회색 = 지킬 선에 못 미치는 후보
fail = cand[cand['quality'] < 70 + margin]
plt.figure(figsize=(11, 5.5))
plt.scatter(safe['kiln_temp'], safe['waste_ratio'], c=safe['cost_w1'], cmap='viridis', s=28, marker='s')
plt.colorbar(label='Fuel cost (KRW/t)')
plt.scatter(fail['kiln_temp'], fail['waste_ratio'], color='lightgray', s=28, marker='s', label='Below 70 + margin')
plt.scatter(best1['kiln_temp'], best1['waste_ratio'], color='white', edgecolor='black', s=160, label='1 Best quality')
plt.scatter(best2['kiln_temp'], best2['waste_ratio'], color='darkorange', edgecolor='black', s=160, label='2 Min cost, q>=70')
plt.scatter(best3['kiln_temp'], best3['waste_ratio'], color='red', edgecolor='black', s=160, label='3 Min cost, q>=70+margin')
plt.title('Fuel cost map (week 1 price)')
plt.xlabel('Temperature (C)')
plt.ylabel('Waste fuel ratio (%)')
plt.legend(loc='upper left')
plt.show()
```

실행 결과

![Fuel cost map (week 1 price)](img/lab3_3.png)

색이 어두울수록 연료비가 쌉니다. ③은 색이 있는 구역의 **가장자리**에 붙어 있습니다. AI는 우리가 그은 선까지만 갑니다. 그래서 선을 정한 근거를 적어 두어야 합니다.

## 5단계 · 가격을 바꿔 본다

**코드 14**

```python
# 12주 가격으로 연료비를 다시 계산합니다
coal_12 = price.loc[12, 'coal_price_krw_gj']
waste_12 = price.loc[12, 'waste_price_krw_gj']
cand['cost_w12'] = cand['heat'] * ((1 - cand['waste_ratio']/100) * coal_12 + cand['waste_ratio']/100 * waste_12)
safe = cand[cand['quality'] >= 70 + margin]       # 지킬 선을 넘는 후보
coal_only = safe[safe['waste_ratio'] == 0]        # 그 가운데 석탄만 쓰는 후보
# 주마다 '석탄만'의 최소 연료비와 '폐기물도 쓸 때'의 최소 연료비를 비교합니다
compare = pd.DataFrame({'coal_only': [coal_only['cost_w1'].min(), coal_only['cost_w12'].min()], 'with_waste': [safe['cost_w1'].min(), safe['cost_w12'].min()]}, index=['week 1', 'week 12'])
compare['saving'] = compare['coal_only'] - compare['with_waste']
compare.round(0)
```

실행 결과

```text
         coal_only  with_waste  saving
week 1     23522.0     20041.0  3481.0
week 12    35851.0     29086.0  6765.0
```

**코드 15**

```python
compare[['coal_only', 'with_waste']].plot.bar(color=['gray', 'teal'], figsize=(9, 4), rot=0)
plt.title('Minimum fuel cost: coal only vs with waste fuel')
plt.ylabel('Fuel cost (KRW/t)')
plt.show()
# 12주 가격에서 가장 싼 조건
best12 = safe.loc[safe['cost_w12'].idxmin()]
print('1주 추천 :', best3['kiln_temp'], '도, 폐기물', best3['waste_ratio'], '%')
print('12주 추천:', best12['kiln_temp'], '도, 폐기물', best12['waste_ratio'], '%')
```

실행 결과

![Minimum fuel cost: coal only vs with waste fuel](img/lab3_4.png)

실행 결과

```text
1주 추천 : 1452.0 도, 폐기물 34.0 %
12주 추천: 1455.0 도, 폐기물 35.0 %
```

석탄값이 오르자 폐기물 연료를 함께 쓸 때의 절약액이 1톤에 약 3,500원에서 약 6,800원으로 커졌습니다.
추천 조건은 거의 움직이지 않았습니다. 이미 품질 선에 붙어 있어서 더 갈 곳이 없기 때문입니다.

## 정리

- 사람은 값을 매기고 선을 긋는다. AI는 후보를 빠짐없이 계산한다.
- 싼 답이 좋은 답은 아니다. 여유분이 있어야 현장에서 버틴다.
- 계산 결과는 제안이다. 실제로는 배출 규제와 설비 조건을 확인하고 작은 시험 운전부터 한다.

**바꿔 보기** — 3단계의 `1.65`를 `1.0`으로 줄이고 그 셀부터 다시 실행해 보세요. 연료비는 얼마나 줄고, 예측 품질은 합격선에 얼마나 가까워지나요?

**제출물** — 답 ①②③ 비교표, 연료비 지도 1장, 우리 조의 추천 조건과 이유 한 줄
