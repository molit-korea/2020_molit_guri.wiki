곧 9월에 추석이 다가오고 있습니다. 코로나의 확산을 막기 위해서는 사람들 간의 접촉을 줄이고 좁은 공간에 밀집하지 않는 것이 중요합니다. 또한, 코로나로 인한 중증환자의 발생을 막기 위해서는 고령자 코로나 확진비율을 줄이는 것이 중요하다고 판단하였습니다. 만약 고령자층의 코로나 발생 비율이 높아졌을 경우 중증 환자의 비율도 높아지기 때문에 그에 대한 대비책이 강구되어져야하는 상황입니다.

코로나 확산 및 중증자의 악화를 막기 위해 정부는 여러 지역에 음압병동을 설치하거나 의사를 추가로 파견하는 등의 대비책을 세우고 있습니다. 음압병동 뿐만 아니라 종합병원, 보건소의 지역별 분포를 바탕으로, 지방에서 다량의 확진자가 발생했을 경우 코로나에 취약한 지역을 선정하여 어느 지역을 중심으로 방역체계를 확충해야하는지를 알려줍니다. 

'본 저작물의 저작권은 Apache License v2.0을 따릅니다'

---

# 코로나 데이터 시각화를 통한 추석기간 동안의 위험 지역 파악
## 1. 개요
곧 9월에 추석이 다가오고 있습니다. 코로나의 확산을 막기 위해서는 사람들 간의 접촉을 줄이고 좁은 공간에 밀집하지 않는 것이 중요합니다. 또한, 코로나로 인한 중증환자의 발생을 막기 위해서는 고령자 코로나 확진비율을 줄이는 것이 중요하다고 판단하였습니다. 만약 고령자층의 코로나 발생 비율이 높아졌을 경우 중증 환자의 비율도 높아지기 때문에 그에 대한 대비책이 강구되어져야하는 상황입니다.

코로나 확산 및 중증자의 악화를 막기 위해 정부는 여러 지역에 음압병동을 설치하거나 의사를 추가로 파견하는 등의 대비책을 세우고 있습니다. **음압병동 뿐만 아니라 종합병원, 보건소의 지역별 분포를 바탕으로, 지방에서 다량의 확진자가 발생했을 경우 코로나에 취약한 지역을 선정하여 어느 지역을 중심으로 방역체계를 확충해야하는지를 알려줍니다.**

### 1-1. 분석목표
코로나와 관련된 위험요소와 예방요소를 분석해서 위험한 지역을 도출해내는 것!

### 1-2. 예상변수 요인
### 코로나와 관련된 위험요소
* 고령화인구 분포 (근거: 나이대에 따른 노인의 사망률 높음)
* 유동인구
* 인구밀집도
* 요양원 분포
### 코로나와 관련된 예방요소
* 종합병원, 음압병동
* 보건소 분포
## 1-3. 데이터 목록 및 출처
[제공 데이터]

* COVID-19 Region
* COVID-19 city
* COVID-19 patient info
* 한국철도공사 여객·광역 일별·역별 승하차 데이터(2020.01.23-2020.01.27)
[외부데이터]

* 전국 병의원 및 약국 현황 2020.6
https://opendata.hira.or.kr/op/opc/selectOpenData.do?sno=10600&publDataTpCd=&searchCnd=&searchWrd=&pageIndex=4

* 인구 밀집도
http://kosis.kr/statHtml/statHtml.do?orgId=110&tblId=DT_11001N_2013_A001&vw_cd=MT_ZTITLE&list_id=110_11001_006_01&seqNo=&lang_mode=ko&language=kor&obj_var_id=&itm_id=&conn_path=MT_ZTITLE

## 2. 결론
이번 시각화를 통해서 ‘코로나 데이터와 대중교통 데이터를 어떻게 잘 혼합할 수 있는지’에 대한 방법에 대해 고민을 해봤습니다. 저희는 python을 활용하여 데이터 전처리를 하였고 **pandas, 패키지의 matplotlib, folium, seaborn**을 활용하여 데이터를 시각화 하였습니다. 특히, 코로나와 관련된 위험요소 수치는 높고 예방요소 수치는 낮은 곳을 중심으로 주목하였습니다. 위험요소와 예방요소를 종합하여 분석한 결과 **(경남 부근) 광역시**가 코로나에 노출될 가능성이 가장 높다는 결론을 내렸습니다.

<pre>
<code>
from PIL import Image
from IPython.display import IFrame, HTML
im=Image.open('광역시.png')
size=(500,500)
im.thumbnail(size)
im
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452207-45894680-5cc1-11eb-82ce-63144a6156a4.png)

**따라서 광역시(경남 부근)를 중심으로 음압병동, 종합병원, 의사 수 등 예방요소를 많이 확충할 필요가 있습니다.**
# 3. 시각화 설명
# 3-1. 위험요소 시각화
# 노인인구분포비율 시각화
## 분석내용
Region데이터를 활용해 노인 인구 비율이 높은 지역 분포를 살펴봤습니다. 그 결과 경남(광역시), 호남 지역에서 노인인구가 높은 비중을 차지하고 있다는 것을 알 수 있었습니다

## 사용한 데이터
* 코로나 데이터 중 Region 데이터

<pre>
<code>
import pandas as pd
import numpy as np
</code>
</pre>

<pre>
<code>
def describe (table):
    for i in table.columns:
        print(i, '\n')
        print(table[i].isnull().count(), '\n')
        print(table[i].describe(), '\n')
</code>
</pre>

<pre>
<code>
covidRegion = pd.read_csv('Region.csv')
covidRegion.head()
</code>
</pre>

num | code | province | city | latitude | longitude | elementary_school_count | kindergarten_count | university_count | academy_ratio | elderly_population_ratio | elderly_alone_ratio | nursing_home_count
---| ---| ---| ---| ---| ---| ---| ---| ---| ---| ---| ---| ---|
0 | 10000 | 서울 | 서울 | 37.566953 | 126.977977 | 607 | 830 | 48 | 1.44 | 15.38 | 5.8 | 22739
1 | 10010 | 서울 | 강남구 | 37.518421 | 127.047222 | 33 | 38 | 0 | 4.18 | 13.17 | 4.3 | 3088
2 | 10020 | 서울 | 강동구 | 37.530492 | 127.123837 | 27 | 32 | 0 | 1.54 | 14.55 | 5.4 | 1023
3 | 10030 | 서울 | 강북구 | 37.639938 | 127.025508 | 14 | 21 | 0 | 0.67 | 19.49 | 8.5 | 628
4 | 10040 | 서울 | 강서구 | 37.551166 | 126.849506 | 36 | 56 | 1 | 1.17 | 14.39 | 5.7 | 1080

## 데이터 전처리
<pre>
<code>
elder = covidRegion.loc[:, ['latitude', 'longitude', 'elderly_population_ratio']]
elder.head(10)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105452695-17f0cd00-5cc2-11eb-8ee7-0a5ae177b991.png)

## matplotlib을 활용한 노인인구 분포 시각화

<pre>
<code>
%matplotlib inline
import matplotlib
import matplotlib.pyplot as plt
import seaborn as sns
</code>
</pre>

<pre>
<code>
ax = elder.plot(kind="scatter", x="longitude", y="latitude")
ax.set(xlabel="longitude", ylabel="latitude")
</code>
</pre>
[Text(0, 0.5, 'latitude'), Text(0.5, 0, 'longitude')]
![](https://user-images.githubusercontent.com/38639197/105452745-322aab00-5cc2-11eb-944f-b79a65043ae2.png)

<pre>
<code>
ax = elder.plot(kind="scatter", x="longitude", y="latitude", alpha=0.9)
ax.set(xlabel="longitude", ylabel="latitude")
</code>
</pre>
[Text(0, 0.5, 'latitude'), Text(0.5, 0, 'longitude')]
![](https://user-images.githubusercontent.com/38639197/105452780-41115d80-5cc2-11eb-9bce-e4bf807bf5e8.png)

<pre>
<code>
ax = elder.plot(kind="scatter", x="longitude", y="latitude", alpha=0.8,
               s=elder['elderly_population_ratio'], label="노인인구비율", figsize=(10,7),
               c="elderly_population_ratio", cmap=plt.get_cmap("jet"), colorbar=True,
               sharex=False)
ax.set(xlabel='longitude', ylabel='latitude')
plt.legend()
</code>
</pre>
&lt;matplotlib.legend.Legend at 0x245fd74d748&gt;
<pre>
<code>
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:211: RuntimeWarning: Glyph 45432 missing from current font.
  font.set_text(s, 0.0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:211: RuntimeWarning: Glyph 51064 missing from current font.
  font.set_text(s, 0.0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:211: RuntimeWarning: Glyph 44396 missing from current font.
  font.set_text(s, 0.0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:211: RuntimeWarning: Glyph 48708 missing from current font.
  font.set_text(s, 0.0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:211: RuntimeWarning: Glyph 50984 missing from current font.
  font.set_text(s, 0.0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:180: RuntimeWarning: Glyph 45432 missing from current font.
  font.set_text(s, 0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:180: RuntimeWarning: Glyph 51064 missing from current font.
  font.set_text(s, 0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:180: RuntimeWarning: Glyph 44396 missing from current font.
  font.set_text(s, 0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:180: RuntimeWarning: Glyph 48708 missing from current font.
  font.set_text(s, 0, flags=flags)
C:\Users\user\anaconda3\lib\site-packages\matplotlib\backends\backend_agg.py:180: RuntimeWarning: Glyph 50984 missing from current font.
  font.set_text(s, 0, flags=flags)
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105452860-63a37680-5cc2-11eb-9cd2-994b3afe30d1.png)

## 나이에 따른 사망률
### 분석내용
PatientInfo 데이터를 활용해 확진자 수를 각 나이대 별로 확진자 및 사망자 수를 모았고 이를 시각화하였습니다. 10대에서 100대까지의 확진자 및 사망자를 비교한 그래프를 통해 나이가 점점 증가할 수록 사망률이 60대 5%에서 90대 30%까지 증가함을 알 수 있다.

### 사용한 데이터
* 코로나 데이터 중 PatientInfo 데이터

<pre>
<code>
import random as rnd
from sklearn.linear_model import LinearRegression
</code>
</pre>

<pre>
<code>
data = pd.read_csv('PatientInfo.csv')

data.head()
</code>
</pre>

num | patient_id | sex | age | country | province | city | infection_case | infected_by | contact_number | symptom_onset_date | confirmed_date | released_date | deceased_date | state
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
0 | 1000000001 | male | 50s | Korea | 서울 | 강서구 | overseas inflow | NaN | 75 | 2020-01-22 | 2020-01-23 | 2020-02-05 | NaN | released
1 | 1000000002 | male | 30s | Korea | 서울 | 중랑구 | overseas inflow | NaN | 31 | NaN | 2020-01-30 | 2020-03-02 | NaN | released
2 | 1000000003 | male | 50s | Korea | 서울 | 종로구 | contact with patient | 2002000001 | 17 | NaN | 2020-01-30 | 2020-02-19 | NaN | released
3 | 1000000004 | male | 20s | Korea | 서울 | 마포구 | overseas inflow | NaN | 9 | 2020-01-26 | 2020-01-30 | 2020-02-15 | NaN | released
4 | 1000000005 | female | 20s | Korea | 서울 | 성북구 | contact with patient | 1000000002 | 2 | NaN | 2020-01-31 | 2020-02-24 | NaN | released

### 데이터 전처리

<pre>
<code>
data.columns.values
</code>
</pre>
array(['patient_id', 'sex', 'age', 'country', 'province', 'city',
       'infection_case', 'infected_by', 'contact_number',
       'symptom_onset_date', 'confirmed_date', 'released_date',
       'deceased_date', 'state'], dtype=object)
### age와 state 변수만 추출
<pre>
<code>
train_df = pd.DataFrame(data, columns = ['age', 'state'])

train_df.head()
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105453923-669f6680-5cc4-11eb-97ac-8b287c680c31.png)
<pre>
<code>
train_df.describe()
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105453948-7323bf00-5cc4-11eb-8a41-4671a622c366.png)
<pre>
<code>
train_df['state'].unique()
</code>
</pre>
array(['released', 'deceased', 'isolated'], dtype=object)
### 각 세대 별 released 값, isolated 값 도출
<pre>
<code>
df = train_df.groupby(['age']).state.value_counts()
df.head()
</code>
</pre>
<pre>
age   state   
0s    released     36
      isolated     30
100s  released      1
10s   released    115
      isolated     63
Name: state, dtype: int64
</pre>
<pre>
<code>
train_df.isnull().sum()
</code>
</pre>
<pre>
age      1380
state       0
dtype: int64
</pre>
### 나이에 따른 확진자 대비 사망자 수 시각화
<pre>
<code>
train_df.dropna(inplace = True)

ages = ['0s', '10s', '20s', '30s', '40s', '50s', '60s', '70s', '80s', 
        '90s', '100s']
plt.figure(figsize=(15,15))

def TheCountByAge(train):
    i=0
    for age in ages:
        df = train[train['age']==age]
        released = df[df['state']=='released'].state.count()
        deceased = df[df['state']=='deceased'].state.count()
        plt.title(age)
        plt.subplot(3, 4, i+1)
        plt.bar(['released', 'deceased'], [released, deceased])
        i = i+1
    plt.show()

TheCountByAge(train_df)
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105454073-a9613e80-5cc4-11eb-9926-d5cae0b1ff4a.png)
<pre>
<code>
def TheRateByAge(train):
    ages = ['0s', '10s', '20s', '30s', '40s', '50s', '60s', '70s', '80s', 
        '90s', '100s']
    rate = []
    for age in ages:
        df = train[train['age']==age]
        released = df[df['state']=='released'].state.count()
        deceased = df[df['state']=='deceased'].state.count()
        rate.append(deceased/(released+deceased))
    plt.figure(figsize=(7,7))
    plt.title('The Deceased Rate By Age')
    plt.xlabel('Age')
    plt.ylabel('Rate of Deceased')
    plt.plot(ages, rate)
    plt.show()

TheRateByAge(train_df)
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105454111-b5e59700-5cc4-11eb-8e82-4cf7365a3ec4.png)
## 지역에 따른 사망률 시각화
### 분석내용
지역을 기준으로 사망률을 시각화했습니다. 그 결과, 사망률은 중심 지역보다는 중심에 근접한 위성지역에서 높다는 것을 발견했습니다.
<pre>
<code>
import io
%matplotlib inline
import matplotlib
import matplotlib.pyplot as plt
import seaborn as sns

data = pd.read_csv("deceasedRateRegion.csv", encoding = "euc-kr")

data.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454224-da417380-5cc4-11eb-9673-4f6f5677f9e2.png)

### 데이터 전처리
<pre>
<code>
data = data.fillna(value="0")

data = pd.DataFrame (data, columns = ["city", "사망률"])

filename2 = "Region.csv"

data2 = pd.read_csv(filename2)
</code>
</pre>
<pre>
<code>
data2 = pd.read_csv(filename2)

data2.head()
</code>
</pre>


num | code | province | city | latitude | longitude | elementary_school_count | kindergarten_count | university_count | academy_ratio | elderly_population_ratio | elderly_alone_ratio | nursing_home_count
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
0 | 10000 | 서울 | 서울 | 37.566953 | 126.977977 | 607 | 830 | 48 | 1.44 | 15.38 | 5.8 | 22739
1 | 10010 | 서울 | 강남구 | 37.518421 | 127.047222 | 33 | 38 | 0 | 4.18 | 13.17 | 4.3 | 3088
2 | 10020 | 서울 | 강동구 | 37.530492 | 127.123837 | 27 | 32 | 0 | 1.54 | 14.55 | 5.4 | 1023
3 | 10030 | 서울 | 강북구 | 37.639938 | 127.025508 | 14 | 21 | 0 | 0.67 | 19.49 | 8.5 | 628
4 | 10040 | 서울 | 강서구 | 37.551166 | 126.849506 | 36 | 56 | 1 | 1.17 | 14.39 | 5.7 | 1080

<pre>
<code>
data2 = pd.DataFrame(data2, columns = ["city", "latitude", "longitude"])
</code>
</pre>

<pre>
<code>
real_Data = pd.merge(data, data2, on="city")
</code>
</pre>

<pre>
<code>
idx = real_Data[real_Data['사망률']==1].index
print(idx)
real_Data=real_Data.drop(idx)
</code>
</pre>
Int64Index([163], dtype='int64')
<pre>
<code>
import folium
map_1 = folium.Map(location=[37.4962, 127.303800])
for n in real_Data.index:
    folium.CircleMarker([real_Data["latitude"][n], real_Data["longitude"][n]],
                        radius = real_Data["사망률"][n]*400,
                        color='blue',fill_color='blue').add_to(map_1)
    folium.CircleMarker([real_Data['latitude'][n], real_Data['longitude'][n]],
                        radius = real_Data['사망률'][n]*400,
                        color='red', fill_color='red').add_to(map_1) 
map_1
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105454595-79ff0180-5cc5-11eb-9c22-ae6f31b1d289.png)

## 인구 밀집도 시각화
### 분석내용
인구밀집도 통계를 활용해 인구가 많이 몰려있는 지역 분포를 살펴봤습니다. 그 결과, 특별시와 광역시를 중심으로 더 많은 인구가 몰려있는 것을 볼 수 있었습니다. 이를 통해 광역시에 더 많은 대비가 필요하다는 것을 알 수 있었습니다.

### 사용한 데이터
* 통계청에서 가져온 행정구역별 인구밀집도

<pre>
<code>
data = pd.read_csv("Populationdensity.csv", encoding = "euc-kr" )

data.head()
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105454717-af0b5400-5cc5-11eb-8532-e12bd86e5335.png)

### 데이터 전처리

<pre>
<code>
data = pd.DataFrame (data, columns = ["행정구역별(2)", "인구밀도 (명/㎢)"])

data.isnull().sum()

filename2 = "Region.csv"

data2 = pd.read_csv(filename2)

data2.head()
</code>
</pre>

num | code | province | city | latitude | longitude | elementary_school_count | kindergarten_count | university_count | academy_ratio | elderly_population_ratio | elderly_alone_ratio | nursing_home_count
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
0 | 10000 | 서울 | 서울 | 37.566953 | 126.977977 | 607 | 830 | 48 | 1.44 | 15.38 | 5.8 | 22739
1 | 10010 | 서울 | 강남구 | 37.518421 | 127.047222 | 33 | 38 | 0 | 4.18 | 13.17 | 4.3 | 3088
2 | 10020 | 서울 | 강동구 | 37.530492 | 127.123837 | 27 | 32 | 0 | 1.54 | 14.55 | 5.4 | 1023
3 | 10030 | 서울 | 강북구 | 37.639938 | 127.025508 | 14 | 21 | 0 | 0.67 | 19.49 | 8.5 | 628
4 | 10040 | 서울 | 강서구 | 37.551166 | 126.849506 | 36 | 56 | 1 | 1.17 | 14.39 | 5.7 | 1080

<pre>
<code>
data2 = pd.DataFrame(data2, columns = ["city", "latitude", "longitude"])
data = data.rename(columns = {"행정구역별(2)" : "city", "인구밀도 (명/㎢)": "PopulationDensity"})
real_Data = pd.merge(data, data2, on="city")
real_Data.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105455302-a1a29980-5cc6-11eb-8586-7cb1df4ad6a3.png)
<pre>
<code>
real_Data['PopulationDensity']=real_Data['PopulationDensity'].astype(float)

map_1 = folium.Map(location=[37.4962, 127.303800])
for n in real_Data.index:
    folium.CircleMarker([real_Data["latitude"][n], real_Data["longitude"][n]],
                        radius = real_Data["PopulationDensity"][n]/1000,
                        color='blue',fill_color='blue').add_to(map_1)
    folium.CircleMarker([real_Data['latitude'][n], real_Data['longitude'][n]],
                        radius = real_Data['PopulationDensity'][n]/1000,
                        color='red', fill_color='red').add_to(map_1) 
map_1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105455366-b41cd300-5cc6-11eb-9474-2e62531b8677.png)

## 유동인구 시각화
### 분석내용
20년도 설날 유동인구 데이터(20.01.23-20.01.27)를 활용하여 20년도 추석 유동인구의 대략적인 추세를 예측해보았습니다. 그 결과 서울-광역시(경남 부근)을 중심으로 인구 유입과 인구 유출이 발생했다는 결론을 내렸습니다.

### 사용한 데이터
* 한국 철도 공사 : 여객 일별,역별 승하차 실적

<pre>
<code>
df = pd.read_excel('city.xlsx',sheet_name = 'Sheet1')

df.head()
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105455576-137ae300-5cc7-11eb-9aff-f8e6be526dcd.png)

### 데이터 전처리
* 형식을 변경해준다.

<pre>
<code>
df = df.astype({'위도': 'float'})

df['승차인원']=df['승차인원'].astype(float)
df['하차인원']=df['하차인원'].astype(float)
</code>
</pre>

### 지도의 위치를 먼저 설정한다.
* 역별 위치에 승차인원의 크기에 따라 원을 형성한다.
* 승차인원은 빨강색, 하차인원은 파란색으로 표시한다.

<pre>
<code>
map_1 = folium.Map(location=[37.4962, 127.303800])
for n in df.index:
    folium.CircleMarker([df['위도'][n], df['경도'][n]],
                        radius = df['승차인원'][n]/10000,
                        color='blue',fill_color='blue').add_to(map_1)
    folium.CircleMarker([df['위도'][n], df['경도'][n]],
                        radius = df['하차인원'][n]/10000,
                        color='red', fill_color='red').add_to(map_1) 
map_1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105455648-2f7e8480-5cc7-11eb-8e5d-d3f2d4ee2af9.png)

## 요양원 시각화
### 사용한 데이터
* 전국 병의원 및 약국 현황 2020.6
* https://opendata.hira.or.kr/op/opc/selectOpenData.do?sno=10600&publDataTpCd=&searchCnd=&searchWrd=&pageIndex=4
### 분석 내용
경기, 경남 지역 중심으로 코로나에 취약한 요양시설이 다수 분포되어져 있습니다. 그만큼 노인 집단감염 발생 확률이 높아지므로 해당지역의 방역체계에 힘을 가할 필요가 있습니다.

### 패캐지 및 csv 파일 불러오기

<pre>
<code>
import seaborn as sns
import pandas as pd
import matplotlib.pyplot as plt

sns.set()
</code>
</pre>

<pre>
<code>
df=pd.read_csv("2020_hospital_data.csv")

df.head()
</code>
</pre>

num | 암호화YKIHO코드 | 요양기관명 | 종별코드 | 종별코드명 | 시도코드 | 시도명 | 시군구코드 | 시군구명 | 읍면동 | 우편번호 | ... | 전화번호 | 병원URL | 개설일자 | X좌표 | Y좌표 | 의사총수 | 일반의의사수 | 인턴의사수 | 레지던트의사수 | 전문의의사수
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
0 | JDQ4MTYyMiM1MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 가톨릭대학교인천성모병원 | 1 | 상급종합병원 | 220000 | 인천 | 220003 | 인천부평구 | NaN | 21431 | ... | 032-1544-9004 | http://www.cmcism.or.kr/ | 19810806.0 | 126.724899 | 37.484831 | 317 | 2 | 20 | 63 | 232
1 | JDQ4MTg4MSM1MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 강북삼성병원 | 1 | 상급종합병원 | 110000 | 서울 | 110016 | 종로구 | NaN | 3181 | ... | 02-2001-2001 | http://www.kbsmc.co.kr | 19790324.0 | 126.967750 | 37.568408 | 388 | 6 | 30 | 131 | 221
2 | JDQ4MTg4MSM1MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 건국대학교병원 | 1 | 상급종합병원 | 110000 | 서울 | 110023 | 광진구 | NaN | 5030 | ... | 1588-1533 | http://www.kuh.ac.kr | 19821116.0 | 127.071828 | 37.540376 | 431 | 4 | 37 | 159 | 231
3 | JDQ4MTYyMiM4MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 경북대학교병원 | 1 | 상급종합병원 | 230000 | 대구 | 230006 | 대구중구 | NaN | 41944 | ... | 200-5114 | http://knumc.knu.ac.kr | 19100907.0 | 128.604125 | 35.866774 | 508 | 5 | 79 | 199 | 225
4 | JDQ4MTYyMiM4MSMkMSMkNCMkODkkMzgxMzUxIzExIyQxIy... | 경상대학교병원 | 1 | 상급종합병원 | 380000 | 경남 | 380500 | 진주시 | NaN | 52727 | ... | 055-750-8000 | http://www.gnuh.co.kr/ | 19861013.0 | 128.095672 | 35.176325 | 314 | 1 | 28 | 97 | 188

### 분석에 필요하지 않는 열 제거한 후 결측값 확인하기

<pre>
<code>
df=df.drop(["암호화YKIHO코드","전화번호","병원URL","개설일자","일반의 의사수","인턴 의사수","레지던트 의사수","전문의 의사수","우편번호"],axis=1)

df.info()
</code>
</pre>

<pre>
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 73097 entries, 0 to 73096
Data columns (total 12 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   요양기관명   73097 non-null  object 
 1   종별코드    73097 non-null  int64  
 2   종별코드명   73097 non-null  object 
 3   시도코드    73097 non-null  int64  
 4   시도명     73097 non-null  object 
 5   시군구코드   73097 non-null  int64  
 6   시군구명    73097 non-null  object 
 7   읍면동     34436 non-null  object 
 8   주소      73097 non-null  object 
 9   X좌표     72875 non-null  float64
 10  Y좌표     72875 non-null  float64
 11  의사총수    73097 non-null  int64  
dtypes: float64(2), int64(4), object(6)
memory usage: 6.7+ MB
</pre>

## 종별코드가 28인 요양원 데이터 셋 새로 생성하기

<pre>
<code>
df3=df[df["종별코드"]==28]
df3
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456360-61dcb180-5cc8-11eb-8658-e5388a3cdb94.png)

<pre>
<code>
df3_num=len(df3)
print(df3_num)
</code>
</pre>

1599

### matplotlib 한글 폰트 활용을 위한 코드 지정
<pre>
<code>
plt.rcParams['font.family'] = 'NanumGothic'
plt.rcParams['font.family'] = 'Malgun Gothic'
</code>
</pre>

### seaborn을 활용한 요양원 밀집도 그리기
<pre>
<code>
# 요양원 밀집도
sns.catplot(data=df3,x="시도명",kind="count",aspect=2)
</code>
</pre>
&lt;seaborn.axisgrid.FacetGrid at 0x245fa54fbc8&gt;

![](https://user-images.githubusercontent.com/38639197/105456462-8b95d880-5cc8-11eb-981c-99f3a3f0e475.png)

## 3-2. 예방요소 시각화
## 종합병원, 읍압병동 및 보건소 시각화
### 분석내용
종합병원의 수는 수도권 중심으로 분포되어져 있고, 보건소는 전국단위로 고르게 분포되어져 있는 양상을 볼 수 있습니다. 즉, 기초적인 공공보건 시스템은 이미 갖춰진 상태임을 확인할 수 있습니다. 다만 코로나 치료와 사망률에 직접적인 영향을 끼치는 음압병동의 분포 측면에서는 수도권 지역에만 몰려있는 추세이므로 지방, 특히 경남 지역의 음압병동 수를 늘릴 필요가 있습니다.

### 사용한 데이터
* 전국 병의원 및 약국 현황 2020.6
* https://opendata.hira.or.kr/op/opc/selectOpenData.do?sno=10600&publDataTpCd=&searchCnd=&searchWrd=&pageIndex=4
### 패키지 및 csv 파일 불러오기

<pre>
<code>
import seaborn as sns
sns.set()
</code>
</pre>

<pre>
<code>

df=pd.read_csv("./2020_hospital_data.csv")

df.head()
</code>
</pre>

num | 암호화YKIHO코드 | 요양기관명 | 종별코드 | 종별코드명 | 시도코드 | 시도명 | 시군구코드 | 시군구명 | 읍면동 | 우편번호 | ... | 전화번호 | 병원URL | 개설일자 | X좌표 | Y좌표 | 의사총수 | 일반의 의사수 | 인턴 의사수 | 레지던트 의사수 | 전문의 의사수
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
0 | JDQ4MTYyMiM1MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 가톨릭대학교인천성모병원 | 1 | 상급종합병원 | 220000 | 인천 | 220003 | 인천부평구 | NaN | 21431 | ... | 032-1544-9004 | http://www.cmcism.or.kr/ | 19810806.0 | 126.724899 | 37.484831 | 317 | 2 | 20 | 63 | 232
1 | JDQ4MTg4MSM1MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 강북삼성병원 | 1 | 상급종합병원 | 110000 | 서울 | 110016 | 종로구 | NaN | 3181 | ... | 02-2001-2001 | http://www.kbsmc.co.kr | 19790324.0 | 126.967750 | 37.568408 | 388 | 6 | 30 | 131 | 221
2 | JDQ4MTg4MSM1MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 건국대학교병원 | 1 | 상급종합병원 | 110000 | 서울 | 110023 | 광진구 | NaN | 5030 | ... | 1588-1533 | http://www.kuh.ac.kr | 19821116.0 | 127.071828 | 37.540376 | 431 | 4 | 37 | 159 | 231
3 | JDQ4MTYyMiM4MSMkMSMkMCMkODkkMzgxMzUxIzExIyQxIy... | 경북대학교병원 | 1 | 상급종합병원 | 230000 | 대구 | 230006 | 대구중구 | NaN | 41944 | ... | 200-5114 | http://knumc.knu.ac.kr | 19100907.0 | 128.604125 | 35.866774 | 508 | 5 | 79 | 199 | 225
4 | JDQ4MTYyMiM4MSMkMSMkNCMkODkkMzgxMzUxIzExIyQxIy... | 경상대학교병원 | 1 | 상급종합병원 | 380000 | 경남 | 380500 | 진주시 | NaN | 52727 | ... | 055-750-8000 | http://www.gnuh.co.kr/ | 19861013.0 | 128.095672 | 35.176325 | 314 | 1 | 28 | 97 | 18

### 분석에 필요하지 않는 열 제거한 후 결측값 확인하기

<pre>
<code>
df=df.drop(["암호화YKIHO코드","전화번호","병원URL","개설일자","일반의 의사수","인턴 의사수","레지던트 의사수","전문의 의사수","우편번호"],axis=1)

df.info()
</code>
</pre>

<pre>
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 73097 entries, 0 to 73096
Data columns (total 12 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   요양기관명   73097 non-null  object 
 1   종별코드    73097 non-null  int64  
 2   종별코드명   73097 non-null  object 
 3   시도코드    73097 non-null  int64  
 4   시도명     73097 non-null  object 
 5   시군구코드   73097 non-null  int64  
 6   시군구명    73097 non-null  object 
 7   읍면동     34436 non-null  object 
 8   주소      73097 non-null  object 
 9   X좌표     72875 non-null  float64
 10  Y좌표     72875 non-null  float64
 11  의사총수    73097 non-null  int64  
dtypes: float64(2), int64(4), object(6)
memory usage: 6.7+ MB
</pre>

### 종별코드가 1, 11인 상급 종합 병원, 종합병원 데이터 셋 새로 생성하기

<pre>
<code>
df1=df[df["종별코드"].isin([1,11])]
df1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456772-14ad0f80-5cc9-11eb-89e4-0df425195ab0.png)

<pre>
<code>
df1_num=len(df1)
print(df1_num)
</code>
</pre>
362

### 종별코드가 71, 72, 73, 75인 보건소 데이터 셋 새로 생성하기
<pre>
<code>
df2=df[df["종별코드"].isin([71,72,73,75])]
df2 
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105456829-2db5c080-5cc9-11eb-9176-e1c1d20280b9.png)
<pre>
<code>
df2_num=len(df2)
print(df2_num)
</code>
</pre>
3479
### 보건소 시도별 분포 수 확인하기
<pre>
<code>
df2["시도명"].unique()
df2_num=df2["시도명"].value_counts()
print(df2_num)
df2_num[4]
</code>
</pre>

<pre>
전남     563
경북     559
경남     415
전북     402
충남     401
경기     333
충북     267
강원     245
제주      64
인천      63
서울      33
부산      32
대구      25
울산      24
대전      19
세종시     18
광주      16
Name: 시도명, dtype: int64
401
</pre>

<pre>
<code>

df2_num1 = pd.DataFrame(df2_num)
df2_num1
df2_num1 = df2_num1.reset_index()
df2_num1.columns = ['시도명', 'counts']
df2_num1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456895-4cb45280-5cc9-11eb-9998-15f19d9e8212.png)

### 음압병동 데이터 셋 새로 생성해내기

<pre>
<code>
# 음압병동 데이터 프레임 만들기
df5=df[df["요양기관명"].isin(["국립중앙의료원","서울대학교병원","서울특별시서울의료원","중앙대학교병원","의료법인한전의료재단 한일병원","국군수도병원","의료법인명지의료재단명지병원","분당서울대학교병원","인하대학교의과대학부속병원","의료법인 길의료재단 길병원","강원도강릉의료원","부산광역시의료원","인천광역시의료원","강원대학교병원","세종충남대학교병원","충북대학교병원","단국대학교의과대학부속병원","전북대학교병원","원광대학교병원","전남대학교병원","조선대학교병원","국립목포병원","동국대학교의과대학경주병원","대구의료원","경북대학교병원","학교법인 울산공업학원 울산대학교병원","경상대학교병원","부산대학교병원","제주대학교병원"])]
df5
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105456951-66559a00-5cc9-11eb-9f9a-8b7e30d2cb70.png)

<pre>
<code>
# 종합병원 지역별 밀집도
plt.rcParams['font.family'] = 'NanumGothic'
plt.rcParams['font.family'] = 'Malgun Gothic'
</code>
</pre>
**seaborn을 활용한 종합병원 밀집도 나타내기**
<pre>
<code>
plt.figure(figsize=(100, 200))
sns.catplot(data=df1,x="시도명",kind="count",aspect=2)
</code>
</pre>
&lt;seaborn.axisgrid.FacetGrid at 0x24587cdf2c8&gt;
&lt;Figure size 7200x14400 with 0 Axes&gt;

![](https://user-images.githubusercontent.com/38639197/105457063-90a75780-5cc9-11eb-956f-eb1caa7542c6.png)

**seaborn을 활용한 보건소 밀집도 나타내기**
<pre>
<code>
# 보건소 밀집도
sns.catplot(data=df2,x="시도명",kind="count",aspect=2)
</code>
</pre>
&lt;seaborn.axisgrid.FacetGrid at 0x24582321948&gt;

![](https://user-images.githubusercontent.com/38639197/105457158-b2a0da00-5cc9-11eb-94f4-1c3aa3636e0c.png)

**seaborn을 활용한 음압병동 밀집도 나타내기**
<pre>
<code>
# 음압병동 밀집도
sns.catplot(data=df5,x="시도명",kind="count",aspect=2)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457213-c9473100-5cc9-11eb-9d97-042134e93d57.png)


### folium 패캐지를 활용하여 종합병원, 보건소, 음압병동 수를 지도에 시각화하기
### folium 패캐지 불러오기
<pre>
<code>
import folium

map_osm1= folium.Map(location=[37.566647,126.978426])
map_osm1
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105457259-db28d400-5cc9-11eb-9e50-08e016d03d50.png)

**종합병원 지도 시각화**
<pre>
<code>
for i in range(0,len(df1)):
    x=df1.loc[i,"X좌표"]
    y=df1.loc[i,"Y좌표"]
    try: 
        marker1 = folium.Marker([y,x],icon=folium.Icon(color='red'))
        marker1.add_to(map_osm1)
    except:
        continue
        
map_osm1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457313-f0056780-5cc9-11eb-8132-5a107cb35ad2.png)


**보건소 밀집도 시각화**
* 기존에는 상단의 종합병원 지도 시각화와 같은 뱡식으로 진행하였으나 보건소 수가 방대하여 시도별 보건소 수를 지도에 시각화함
<pre>
<code>

df2_num1["x좌표"]=[34.988560,36.915393,35.463240,35.735203,36.555894,37.239623,36.702182,37.861203,33.445559,37.491168,
                37.544721, 35.182330, 35.829581,35.551914, 36.337627,36.599418,35.162677]
df2_num1["y좌표"]=[126.958681, 128.889106, 128.159576, 127.127586, 126.807376, 127.216028, 127.637123, 128.203087, 126.500047, 126.704551, 126.980941, 129.069042, 128.56256, 129.241625, 127.386728, 127.255221
, 126.832157]
# 전남     563  34.988560, 126.958681
# 경북     559  36.915393, 128.889106
# 경남     415  35.463240, 128.159576
# 전북     402  35.735203, 127.127586
# 충남     401  36.555894, 126.807376
# 경기     333  37.239623, 127.216028
# 충북     267  36.702182, 127.637123
# 강원     245  37.861203, 128.203087
# 제주      64  33.445559, 126.500047
# 인천      63  37.491168, 126.704551
# 서울      33  37.544721, 126.980941
# 부산      32  35.182330, 129.069042
# 대구      25 35.829581, 128.562568
# 울산      24  35.551914, 129.241625
# 대전      19  36.337627, 127.386728
# 세종시    18  36.599418, 127.255221
# 광주        35.162677, 126.832157
</code>
</pre>

<pre>
<code>
# popup --> 지점에 이름을 표시
# 각 지역별 보건소의 개수 count하고 개수에 비례하게 원형 마커의 크기를 키우기. 원형마커의 중심점은 해당 지역의 중심지.
map_osm3 = folium.Map(location=[37.502549, 127.024867])

for i in range(0,len(df2_num1)):
    x=df2_num1.loc[i,"x좌표"]
    y=df2_num1.loc[i,"y좌표"]
    counts=df2_num1.loc[i,"counts"]
    city=df2_num1.loc[i,"시도명"]
    ran=int(0.1*counts)
    try: 
        marker3 = folium.CircleMarker(location=[x,y],radius=ran,color='#3186cc',fill_color='#3186cc',popup=city)
        marker3.add_to(map_osm3)
    except:
        continue
        

map_osm3
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457436-2e028b80-5cca-11eb-877a-2bfdbf0e2245.png)

**음압병동 지도 시각화하기**
<pre>
<code>
map_osm4= folium.Map(location=[37.566647,126.978426])
for i in df5.index:
    x=df5.loc[i,"X좌표"]
    y=df5.loc[i,"Y좌표"]
    try: 
        marker1 = folium.Marker([y,x],icon=folium.Icon(color='red'))
        marker1.add_to(map_osm4)
    except:
        continue
        
map_osm4
</code>
</pre>
![](https://user-images.githubusercontent.com/38639197/105457495-45da0f80-5cca-11eb-9ff8-2a7b34b598b1.png)


### 시각화 자료 분서 및 결론 도출
<pre>
<code>
from PIL import Image
from IPython.display import IFrame, HTML
im1=Image.open('사진 정리본/슬라이드1.png')
size=(1000,1000)
im1.thumbnail(size)
im1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457561-5c806680-5cca-11eb-983b-251c6c8216f6.png)

<pre>
<code>
im2=Image.open('사진 정리본/슬라이드2.png')
size=(1000,1000)
im2.thumbnail(size)
im2
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457586-6609ce80-5cca-11eb-943c-cede00fcf14d.png)

<pre>
<code>
im3=Image.open('사진 정리본/슬라이드3.png')
size=(1000,1000)
im3.thumbnail(size)
im3
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457619-74f08100-5cca-11eb-9cfd-3a5d224aec3a.png)

<pre>
<code>
im4=Image.open('사진 정리본/슬라이드4.png')
size=(1000,1000)
im4.thumbnail(size)
im4
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457656-83d73380-5cca-11eb-9e8b-399b05477de7.png)

<pre>
<code>
im5=Image.open('사진 정리본/슬라이드5.png')
size=(1000,1000)
im5.thumbnail(size)
im5
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457701-99e4f400-5cca-11eb-96b3-600d630d372c.png)

<pre>
<code>
im6=Image.open('사진 정리본/슬라이드6.png')
size=(1000,1000)
im6.thumbnail(size)
im6
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105457765-aff2b480-5cca-11eb-9ea2-812433c49d39.png)

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>