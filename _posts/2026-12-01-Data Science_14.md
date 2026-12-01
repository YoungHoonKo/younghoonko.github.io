---
title: 14. Data Science_Superstore Sales Dashboard (Plotly Dash Assignment)
description: "과제 5: Kaggle Superstore 판매 데이터(9,800행, 2015 ~ 2018)를 정제하고 Plotly Dash로 KPI 3개와 차트 7개짜리 대시보드 만들기. DD/MM/YYYY 날짜를 형식 없이 읽으면 5,841행이 NaT가 되는 문제, 차원과 측정값 정리, 드롭다운 6개를 유일한 선택 상태로 둔 교차 필터 설계, 자기 차원만 빼고 거르는 강조 방식, 범주 색 고정, pytest 42개. 인사이트 5개를 다시 계산해 검증하고, 필터 시 평균 주문 금액의 의미가 바뀌는 문제와 개선점 정리"
Author: YoungHoon Ko
date: 2026-12-01 11:45:00 +0900
categories: [University(2026-Second-Semester), Data Science]
tags: [python, data, plotly, dash]
math: true
mermaid: true
image: /assets/img/lang/data.png
---

## 학습 목표

- 원본 CSV를 대시보드용으로 정제하는 과정 (날짜 형식, 중복, 필요한 컬럼만)
- 차원(Dimension)과 측정값(Measure)을 나누고 KPI 정하기
- 메시지(추세, 비교, 구성, 순위, 관계, 분포)에 맞는 차트 고르기
- Dash 콜백으로 드롭다운, 차트 클릭, 드래그를 하나의 필터 상태로 묶기
- 계산 로직을 Dash에서 떼어 내 pytest로 검증하기
- 대시보드에서 뽑은 인사이트를 숫자로 다시 확인하기

13주차에 배운 대시보드 설계 원칙과 권장 폴더 구조([13. Advanced Visualization](/posts/Data-Science_13/))를 실제 데이터에 적용한 과제다.

---

## 1. 데이터와 정제

| 항목 | 내용 |
| --- | --- |
| 출처 | Kaggle Superstore Sales Dataset (Rohit Sahoo) |
| 원본 | 9,800행, 18열, 주문일 2015-01-03 ~ 2018-12-30 |
| 차원 | 주문 월, Region, State, Category, Sub-Category, Segment, Order ID |
| 측정값 | Sales |

과제 안내에는 `Profit`, `Quantity`도 있었는데, 안내받은 데이터 파일에는 이 두 열이 **없었다.** 값을 지어내 채우지 않고 `Sales`만 썼다. 그래서 매출 규모는 볼 수 있지만 수익성은 볼 수 없다. 수량 대신 `Order ID`의 고유 개수로 주문 수를 센다.

### 날짜 형식 함정

`Order Date`는 `08/11/2017`처럼 **일/월/연** 순서다. 처음에 형식을 지정하지 않고 읽었더니 월 필터에 `NaT`가 나왔다.

```python
raw = pd.read_csv("data/raw/super_store_sales.csv")
pd.to_datetime(raw["Order Date"], errors="coerce").isna().sum()           # 5841
pd.to_datetime(raw["Order Date"], format="%d/%m/%Y").isna().sum()        # 0
```

다시 확인해 보니 9,800행 중 **5,841행이 NaT**였다. pandas가 첫 값 `08/11/2017`을 보고 월/일 순서로 추측했기 때문에, 일이 12를 넘는 행은 변환에 실패했다. 더 무서운 건 **실패하지 않은 3,959행도 틀렸다**는 점이다. `08/11/2017`이 11월 8일이 아니라 8월 11일로 들어간다. 에러가 나지 않는 오류라서, `format`을 명시하지 않았다면 월별 추세 전체가 잘못됐을 것이다.

### 정제 규칙 (prepare_data.py)

1. `format="%d/%m/%Y"`로 날짜 변환, 연-월(`Order Month`) 컬럼 생성
2. `Row ID` 중복 행, 날짜나 매출을 읽지 못한 행 제거 (이번 데이터에서는 0행)
3. 문자열 앞뒤 공백 제거
4. 분석에 쓰는 9개 컬럼만 남김. 고객 이름 같은 **개인 식별 컬럼은 제외**

```text
raw   : 9,800 rows, 18 columns
clean : 9,800 rows, 9 columns -> data/super_store_sales_clean.csv
period: 2015-01-03 ~ 2018-12-30
note  : 원본에 없는 컬럼은 건너뜀 -> Profit, Quantity, Discount
```

---

## 2. 대시보드 구성

### KPI 3개

| KPI | 계산 | 전체 값 |
| --- | --- | --- |
| 총 매출 | `Sales` 합계 | 2,261,537 |
| 주문 수 | `Order ID` 고유 개수 | 4,922건 |
| 평균 주문 금액 | 총 매출 ÷ 주문 수 | 459.48 |

한 주문에 평균 1.99행(품목)이 있어서, 행 수(9,800)로 나누면 평균 주문 금액이 절반으로 잘못 나온다. 13주차에 정리한 "평균 단가를 무엇으로 나누느냐" 문제와 같은 이야기다.

### 차트 7개: 메시지에 맞춰 고르기

| 차트 | 종류 | 메시지 |
| --- | --- | --- |
| 월별 매출 추이 | 선 (9 ~ 12월 회색 띠) | 추세 |
| 카테고리별 매출 | 세로 막대 | 비교 |
| 지역별 매출 비중 | 가로 막대 | 구성 |
| 상위 10개 주 | 가로 막대 | 순위 |
| 카테고리 > 서브카테고리 | 트리맵 | 계층 구성 |
| 주문 수 vs 주문당 평균 금액 | 산점도 (y축 로그) | 관계 |
| 주문 1건 금액 분포 | 히스토그램 (중앙값, 평균 선) | 분포 |

![a](/assets/img/data/ds_14/a.png)
_블로그를 쓰면서 다시 실행한 화면 (필터 없음)_

### 색 규칙

- 카테고리 색은 **엔티티에 고정**: Technology 파랑, Furniture 주황, Office Supplies 청록. 필터를 바꿔도 색이 바뀌지 않는다 (13주차에 발견한 "필터를 바꾸면 색이 바뀐다" 문제의 해결)
- 합계 하나만 보여 주는 차트(추이, 지역, 주, 분포)는 보라 한 색. 범주 색과 겹치지 않게 분리
- 청록은 흰 배경 대비가 2.74:1로 낮아서, 카테고리 막대에는 값 라벨을 항상 붙였다

---

## 3. 상호작용 설계

```mermaid
flowchart LR
    A["차트 클릭<br/>(카테고리, 지역, 주, 산점도)"] --> D["드롭다운 6개<br/>= 유일한 선택 상태"]
    B["추세 차트 드래그"] --> D
    C["드롭다운 직접 선택"] --> D
    D --> E["render_dashboard<br/>(데이터, 선택값)"]
    E --> F["KPI 3개 + 차트 7개<br/>한 번에 다시 그림"]
```

핵심 결정은 **선택 상태를 드롭다운 6개 한 곳에만 두는 것**이었다. 차트를 클릭하면 필터를 직접 거는 대신 해당 드롭다운 값을 바꾸고, 드롭다운이 바뀌면 콜백 하나가 모든 것을 다시 그린다. 상태가 한 곳에만 있으니 "드롭다운은 Technology인데 차트는 전체" 같은 어긋남이 생기지 않고, 필터 초기화도 드롭다운만 비우면 된다.

### 자기 차원만 빼고 거르기

```python
def cross(exclude: str) -> pd.DataFrame:
    """자기 차원의 필터만 빼고 거른다. (선택 항목을 거르지 않고 강조만 하기 위해)"""
    return apply_filters(frame, selections, exclude=exclude)

category=figures.fig_category(analytics.category_sales(cross("category")), selections.get("category"))
```

카테고리 막대에서 Technology를 클릭했을 때 카테고리 차트까지 Technology로 거르면 막대가 하나만 남아 비교가 사라진다. 그래서 각 차트는 **자기 차원의 필터만 빼고** 거르고, 선택한 항목은 진하게, 나머지는 투명도 0.3으로 흐리게 그린다.

![b](/assets/img/data/ds_14/b.png)
_Technology 막대를 클릭한 상태: 카테고리 차트는 세 막대를 유지한 채 강조만 하고, 나머지 차트와 KPI는 Technology로 걸러진다_

### 같은 막대를 두 번 클릭하기

Dash의 `clickData`는 같은 점을 다시 클릭하면 값이 바뀌지 않아 콜백이 안 불린다. 그래서 선택이 바뀔 때마다 모든 차트의 `clickData`와 `selectedData`를 `None`으로 비우는 콜백을 따로 두었다. 이렇게 해야 같은 막대를 다시 클릭해 해제하는 토글이 동작한다.

---

## 4. 코드 구조

13주차에 배운 권장 구조대로 화면(layout), 그림(figures), 계산(analytics), 연결(callbacks)을 나눴다.

```text
과제5(plotly)/
├── app.py               # Dash 앱 생성, 데이터 로드, 콜백 등록 (실행 진입점)
├── config.py            # 경로, 색, 필터 목록 같은 설정값
├── prepare_data.py      # 원본 CSV → 정제 CSV (한 번만 실행)
├── services/
│   ├── data_loader.py   # 정제 CSV 읽기, 필수 컬럼 검사
│   ├── analytics.py     # 필터·KPI·집계 (pandas만 사용)
│   ├── figures.py       # 집계 결과 → Plotly Figure
│   ├── layout.py        # 화면 배치
│   └── callbacks.py     # 이벤트 해석 + render_dashboard + Dash 연결
└── tests/               # pytest 42개
```

### 필터: 차원끼리는 AND, 한 차원 안은 OR

```python
DIMENSION_COLUMNS = {"month": "Order Month", "region": "Region", "category": "Category",
                     "segment": "Segment", "state": "State", "subcategory": "Sub-Category"}

def apply_filters(frame, selections, exclude=None):
    result = frame
    for key, column_name in DIMENSION_COLUMNS.items():
        if key == exclude:          # 자기 차원은 건너뛰기 (강조용)
            continue
        values = selections.get(key)
        if values:                  # None, []는 "필터 없음"
            result = result[result[column_name].isin(values)]
    return result
```

"West 또는 East 지역" **그리고** "Technology"처럼 읽힌다. `isin`이 한 차원 안의 OR을, 반복해서 거르는 것이 차원 간 AND를 만든다.

### 클릭은 토글로

```python
def toggle_selection(current, clicked):
    selected = list(current or [])
    if clicked in selected:
        selected.remove(clicked)    # 이미 있으면 해제
    else:
        selected.append(clicked)    # 없으면 추가
    return selected
```

차트 클릭 콜백은 이 함수의 결과를 **드롭다운 값으로** 돌려줄 뿐 필터를 직접 걸지 않는다. 그래서 드롭다운 6개의 `value`가 유일한 선택 상태가 되고, 드롭다운이 바뀔 때 `render_dashboard()` 한 번이 KPI 3개와 차트 7개를 모두 다시 만든다.

### 렌더링을 순수 함수로

```python
def render_dashboard(frame, selections) -> DashboardView:
    filtered = apply_filters(frame, selections)
    kpis = compute_kpis(filtered)
    ...
    return DashboardView(kpis=kpis, category=figures.fig_category(
        analytics.category_sales(cross("category")), selections.get("category")), ...)
```

입력(데이터, 선택값)이 같으면 출력이 항상 같고 Dash 객체에 의존하지 않는다. 이 덕분에 다음 절의 테스트가 브라우저 없이 가능하다.

### 작은 배려들

| 위치 | 처리 |
| --- | --- |
| 상위 10개 주 | 선택한 주가 순위 밖으로 밀려도 `include`로 차트에 남김 (선택했는데 사라지는 혼란 방지) |
| 히스토그램 | 상위 5% 대형 주문은 x축 범위 밖으로 두고 축 이름에 명시. 꼬리 때문에 대부분의 막대가 납작해지는 것 방지 |
| 빈 결과 | 필터 조합에 데이터가 없으면 "선택한 조건에 해당하는 데이터가 없습니다" 빈 그림 |
| KPI 보조 문구 | 필터가 걸리면 "전체의 x%", "전체 평균 459.48"을 함께 표시 |
| 필터 요약 | "현재 필터 · 카테고리: Technology"처럼 지금 걸린 조건을 문장으로 표시 |

---

## 5. 테스트

계산(`analytics.py`)과 렌더링(`render_dashboard`)을 Dash에 의존하지 않는 순수 함수로 만든 덕분에 브라우저 없이 테스트할 수 있다. 테스트 데이터는 일부러 **한 주문에 두 품목이 든 행**을 넣어, 행 수(5)와 주문 수(4)가 다르게 만들었다.

```python
@pytest.fixture
def frame():
    """주문 4건, 행 5개. O1은 한 주문에 두 품목이 들어 있다. 총 매출 400."""
    rows = [("O1", "2017-01", "West", "California", "Technology", "Phones", "Consumer", 100.0),
            ("O1", "2017-01", "West", "California", "Furniture", "Chairs", "Consumer", 50.0),
            ("O2", "2017-01", "East", "New York", "Furniture", "Chairs", "Corporate", 200.0),
            ("O3", "2017-02", "East", "New York", "Office Supplies", "Paper", "Corporate", 10.0),
            ("O4", "2017-02", "West", "Washington", "Technology", "Phones", "Consumer", 40.0)]
    ...

def test_no_selection_returns_all_rows(frame):
    assert len(apply_filters(frame, {})) == 5
```

다만 이 데이터로 7절 (1)의 문제(Technology 필터 시 70 vs 95)를 잡아내는 테스트는 없었다. 테스트는 **내가 의도한 동작**을 고정할 뿐, 의도 자체가 맞는지는 확인해 주지 않는다.

```bash
python -m pytest -q
# 42 passed in 1.76s
```

| 파일 | 확인하는 것 |
| --- | --- |
| `test_prepare_data.py` | 날짜 형식, 중복 제거, 컬럼 선택 |
| `test_data_loader.py` | 파일 없음, 필수 컬럼 누락 시 에러 |
| `test_analytics.py` | 필터 AND/OR, 토글, KPI, 집계 |
| `test_callbacks.py` | 클릭·드래그 해석, 렌더링 결과 |

---

## 6. 인사이트 다시 검증하기

제출한 인사이트 5개를 정제 데이터에서 pandas로 다시 계산했다. 모두 일치했다.

| # | 인사이트 | 다시 계산한 값 |
| --- | --- | --- |
| 1 | 2016년 -4.3% 이후 2017년 +30.6%, 2018년 +20.3%(약 72만), 9 ~ 12월이 연 매출의 약 52% | 연매출 479,856 → 459,436 → 600,193 → 722,052, 9 ~ 12월 비중 51.8% |
| 2 | Technology 36.6%, Furniture 32.2%, Office Supplies 31.2%, Phones 14.5%와 Chairs 14.3%에 집중 | 같음 |
| 3 | West 31.4% + East 29.6% ≈ 61%, California와 New York만 약 33% | California 19.7% + New York 13.5% = 33.3% |
| 4 | 주문 1건 금액 중앙값 152, 평균 459, 상위 10% 주문이 매출의 약 53% | 중앙값 151.9, 평균 459.5, 상위 493건이 53.1% |
| 5 | Binders, Paper는 주문이 많고 금액이 낮고, Copiers 약 2,216, Machines 약 1,690 | Binders 1,291건·154.9, Paper 1,163건·66.1, Copiers 66건·2,215.9, Machines 112건·1,689.6 |

```python
orders = df.groupby("Order ID")["Sales"].sum().sort_values(ascending=False)
top = orders.head(int(np.ceil(len(orders) * 0.1)))
print(orders.median(), orders.mean(), top.sum() / orders.sum())   # 151.9  459.5  0.531
```

9 ~ 12월은 4개월이라 고르게 팔렸다면 33%여야 하는데 52%다. 연말 4개월에 1.5배 이상 몰린다는 뜻이다. 평균(459)이 중앙값(152)의 3배인 것도 큰 주문 몇 건이 매출을 끌어올리는 오른쪽 꼬리 분포라는 신호다.

---

## 7. 다시 보니 보인 문제와 개선점

### (1) 필터를 걸면 "평균 주문 금액"의 뜻이 바뀐다

위 Technology 화면에서 평균 주문 금액이 544.74로 나온다. 이 값은 "Technology 품목이 들어 있는 주문 1,519건의 **Technology 매출**만 더해 나눈 것"이다. 그 주문에 함께 담긴 의자나 종이 값은 빠진다. 그런데 카드 이름은 "평균 주문 금액"이라 **주문 1건 전체의 금액**처럼 읽힌다. 아래 히스토그램 "주문 1건의 합계 금액"도 같은 문제다.

얼마나 다른지 직접 계산해 봤다.

| Technology 필터 | 계산 | 값 |
| --- | --- | --- |
| 지금 KPI | Technology 매출 ÷ 주문 1,519건 | **544.74** |
| 주문 전체 금액 | 그 1,519건에 담긴 모든 품목의 매출 ÷ 1,519 | **824.29** |

같은 주문인데 50% 넘게 차이 난다. 테스트용 작은 데이터로 보면 원인이 바로 보인다. 주문 O1에 Technology 100과 Furniture 50이 함께 있고, O4는 Technology 40만 있을 때

$$\text{지금 KPI} = \frac{100 + 40}{2} = 70, \qquad \text{주문 전체 금액 평균} = \frac{(100 + 50) + 40}{2} = 95$$

필터가 없을 때는 둘이 같아서 드러나지 않다가, 카테고리나 서브카테고리 필터를 걸 때만 의미가 달라진다. 개선 방법은 둘 중 하나다.

- 이름을 "주문당 (필터한 품목의) 평균 매출"처럼 정확히 바꾸거나
- 필터로 **주문을 고른 뒤**, 그 주문의 전체 금액을 원본에서 다시 합산

```python
def order_level_kpi(frame, filtered):
    ids = filtered["Order ID"].unique()
    totals = frame[frame["Order ID"].isin(ids)].groupby("Order ID")["Sales"].sum()
    return totals.mean()            # Technology 필터에서 824.29
```

어느 쪽이 맞는지는 질문에 달렸다. "Technology가 주문당 얼마를 버나"라면 지금 값(544.74)이, "Technology를 사는 고객의 장바구니는 얼마나 큰가"라면 824.29가 답이다. 어느 질문에 답하는 카드인지 **이름에 드러나야** 한다.

지역, 주, 세그먼트, 월 필터는 한 주문이 하나의 값만 가지므로(다시 확인해 보니 여러 지역이나 여러 달에 걸친 주문은 0건) 문제가 없다. 품목 차원(카테고리, 서브카테고리)에서만 생긴다.

### (2) 수익성을 볼 수 없다

Profit이 없어서 "Copiers는 단가가 높으니 단가 중심으로 관리하자"는 결론도 반쪽이다. 단가가 높아도 마진이 낮을 수 있다. 같은 Kaggle에 Profit, Quantity, Discount가 들어 있는 다른 버전의 Superstore 데이터가 있으니, 과제 조건이 허락하면 그쪽으로 확장하는 게 좋다. 정제 스크립트는 이미 `OPTIONAL_MEASURES`로 이 컬럼이 있으면 남기게 만들어 두었다.

### (3) 산점도의 "주문 수"는 품목이 들어간 주문 수다

산점도 x축 `Orders`는 그 서브카테고리가 **포함된** 주문 수라서, 한 주문에 여러 품목이 있으면 여러 점에 중복으로 세어진다. 서브카테고리별 주문 수를 모두 더하면 4,922보다 크다. 축 이름에 "(해당 품목이 포함된 주문)"을 적어 두었지만, 합계를 기대하는 사람이 오해하지 않게 차트 설명에도 "주문 수의 합은 전체 주문 수보다 크다"를 적어 두면 좋겠다.

### 개선 사항 한눈에 보기

| 위치 | 문제 | 개선 |
| --- | --- | --- |
| KPI, 히스토그램 | 품목 필터 시 "주문 금액"이 품목 매출로 바뀜 (544.74 vs 824.29) | 이름 변경 또는 주문 단위로 재합산, 테스트 추가 |
| 데이터 | Profit, Quantity 없음 | 컬럼이 있는 데이터로 확장 (코드는 준비됨) |
| 산점도 | 주문 수가 품목 간 중복 | 차트 설명에 명시 |
| 날짜 | (해결) 형식 미지정 시 5,841행 NaT, 나머지는 월/일 뒤바뀜 | `format` 명시와 테스트로 고정 |

---

## 8. 느낀 점

가장 크게 배운 건 **에러가 안 나는 오류**의 무서움이다. 날짜를 형식 없이 읽었을 때 NaT만 생겼다면 바로 알아챘겠지만, 나머지 3,959행은 아무 경고 없이 월과 일이 바뀌어 들어갔다. 월 필터에 `NaT`가 보인 덕분에 발견했지, 아니었다면 틀린 추세 그래프로 인사이트를 썼을 것이다. 날짜 형식은 항상 명시하고, 테스트로 고정해 두는 습관을 들였다.

두 번째는 **상태를 한 곳에 두는 설계**다. 드롭다운을 유일한 선택 상태로 정하니 클릭, 드래그, 초기화가 모두 "드롭다운 값 바꾸기"로 통일되어 콜백 구조가 단순해지고, `render_dashboard`를 순수 함수로 테스트할 수 있게 됐다. 상태를 여러 곳에 나눠 두지 않는다는 원칙이 대시보드에서도 그대로 통했다.

세 번째로, 인사이트를 쓸 때 숫자를 하나하나 다시 계산하면서 **대시보드는 질문을 찾는 도구이고 답은 숫자로 확인해야 한다**는 걸 느꼈다. 그래프로 보면 "연말에 많다"지만, 계산하면 "균등할 때의 1.5배"라는 구체적인 말을 할 수 있다.

---

## 최종 핵심 정리

1. 대시보드는 정제 → 차원·측정값 정리 → KPI → 메시지별 차트 → 상호작용 순서로 만든다
2. DD/MM/YYYY 날짜를 형식 없이 읽으면 5,841행이 NaT가 되고, 나머지는 경고 없이 월과 일이 뒤바뀐다. `format`을 꼭 명시한다
3. 없는 컬럼(Profit, Quantity)은 만들어 넣지 않고 한계로 밝힌다
4. 주문 수는 행 수가 아니라 `Order ID` 고유 개수로 세고, 평균 주문 금액은 그걸로 나눈다
5. 선택 상태를 드롭다운 한 곳에 두면 클릭, 드래그, 초기화가 하나의 콜백으로 정리된다
6. 각 차트는 자기 차원의 필터만 빼고 걸러야 선택 항목을 강조하면서 비교를 유지한다
7. 계산을 Dash에서 분리한 순수 함수로 만들면 pytest로 42개 동작을 브라우저 없이 검증할 수 있다
8. 품목 차원으로 필터하면 "주문 금액"이 품목 매출로 의미가 바뀌므로 이름이나 계산을 맞춰야 한다

---

End.
