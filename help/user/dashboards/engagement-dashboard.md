---
title: 참여 개요 대시보드
description: 활동 및 필터가 참여 개요 대시보드에서 계정, 구매 그룹 및 사람에 대한 참여 및 미참여 수를 결정하는 방법을 이해합니다.
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# 참여 개요 대시보드

[!DNL Adobe Journey Optimizer B2B Edition]의 참여 개요 대시보드를 사용하여 계정, 구매 그룹 및 사람 간의 참여를 모니터링합니다. 도넛 차트는 참여 상태를 요약하고 선 차트는 시간에 따른 변경 사항을 보여 줍니다.

_참여 대시보드_&#x200B;에 액세스하려면 왼쪽 탐색에서 **[!UICONTROL 대시보드]** 항목을 선택하십시오. 그런 다음 페이지 상단의 **[!UICONTROL 참여]** 탭을 선택합니다.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![참여 대시보드](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## 대시보드 모집단 규칙 {#dashboard-population}

대시보드는 선택된 날짜 범위 및 속성 필터와 일치하는 활동을 가진 사람, 구매 그룹 및 개별 계정을 계산합니다. 카운트는 삭제된 레코드를 제외하며 관련 활성 관계가 필요합니다.

일치하는 레코드는 다음과 같이 분류됩니다.

* **[!UICONTROL 참여]**: 선택한 보고 기간 동안 적어도 하나 이상의 자격 있는 인바운드 참여 활동을 포함하는 레코드
* **[!UICONTROL 참여 안 함]**: 해당 기간 동안 일치하는 활동은 있지만 자격 있는 인바운드 참여 활동은 없는 레코드입니다.

[!UICONTROL 미참여] 횟수에는 데이터베이스에 있는 모든 비활성 레코드가 포함되지 않습니다. 레코드에는 선택한 날짜 범위와 일치하는 활동 및 필터가 있어야 두 범주 중 하나에 표시됩니다.

이러한 분류는 가중 활동 및 역할을 사용하여 숫자 점수를 계산하는 [참여 점수](../buying-groups/engagement-scores.md)와 별개입니다. 대시보드에서는 숫자 점수 임계값이 아닌 보고 기간 동안의 자격 활동을 사용합니다.

페이지 보기 수를 계산하는 [웹 참여 대시보드](./web-engagement-dashboard.md)와 달리 이 대시보드는 일치하는 활동을 통해 개별 레코드를 계산합니다. 두 대시보드는 참여의 다양한 측면을 측정하므로 그 합계를 직접 비교할 수 없습니다.

## 계정/구매 그룹/사람별 참여 {#engagement-accounts-buying-groups-people}

원 차트는 일치하는 계정, 구매 그룹 또는 사람을 [!UICONTROL 참여]와 [!UICONTROL 미참여] 범주로 나눕니다. 중앙 그림은 해당 차트에 대해 일치하는 레코드의 총 수를 표시합니다.

계정 및 사용자별 ![참여](assets/engagement-accounts.png){width="500"}

## 계정/구매 그룹/시간이 지남에 따라 참여하는 사람 {#engagement-over-time}

이 라인 차트는 시간이 지남에 따라 일치하는 계정, 구매 그룹 또는 사용자의 수를 표시합니다. 별도의 줄에 [!UICONTROL 참여] 및 [!UICONTROL 미참여] 레코드가 표시됩니다. 라인에 마우스를 가져다 대면 주어진 날짜에 대한 카운트를 볼 수 있습니다.

![일정별 계정 및 사용자별 참여](assets/engagement-accounts-over-time.png){width="500"}

## 데이터 필터링 {#filter-data}

날짜 범위 및 특성별로 표시된 데이터를 필터링할 수 있습니다.

### 날짜 범위 필터 {#date-range-filter}

오른쪽 상단의 _[!UICONTROL 날짜 범위 필터]_&#x200B;를 사용하여 날짜 범위에 따라 데이터를 필터링합니다.

![날짜 범위별로 표시된 데이터를 필터링합니다](./assets/engagement-date-filter.png){width="380"}

**[!UICONTROL Custom]** 범위의 경우 _달력_( ![달력 아이콘](../assets/do-not-localize/icon-calendar.svg) ) 아이콘을 클릭하여 시작 날짜와 종료 날짜를 지정하십시오. 종료 일자는 기본적으로 현재 일자로 설정됩니다.

![특성별로 표시된 데이터를 필터링합니다](./assets/engagement-date-filter-custom.png){width="380"}

### 속성 필터 {#attribute-filter}

다음 특성 중 하나를 사용하여 표시된 데이터를 필터링하려면 왼쪽 상단의 _필터_( ![필터 아이콘](../assets/do-not-localize/icon-filter.svg)) 아이콘을 클릭하십시오.

* 솔루션 관심 분야
* 참여 유형
* 지역
* 업종
* 구매 그룹 멤버 역할

![특성별로 표시된 데이터를 필터링합니다](./assets/engagement-dashboard-filters.png){width="500"}

데이터를 필터링하는 데 사용할 각 특성의 값을 원하는 만큼 선택하고 **[!UICONTROL 적용]**&#x200B;을 클릭합니다.

## 데이터 활용 {#engage-with-data}

데이터에 참여하려면 각 차트의 오른쪽 상단에 있는 _자세히_( **...** ) 메뉴를 사용하십시오.

![참여 대시보드 데이터 - 작업 메뉴](assets/engagement-action-menu.png){width="300"}

### 드릴스루 {#drill-through}

원 차트의 경우 개별 그룹 참여 데이터를 자세히 분석하려면 **[!UICONTROL 드릴스루]**&#x200B;를 선택하십시오.

대시보드에 적용된 전역 필터(날짜 범위 및 속성)가 이월됩니다. 드릴스루 보기에 대해 왼쪽 상단의 _필터_( ![필터 아이콘](../assets/do-not-localize/icon-filter.svg)) 아이콘을 클릭하여 [특성 필터를 변경](#filter-data)합니다. 드릴스루 보기에 대해 [날짜 범위를 변경](#date-range-filter)하려면 오른쪽 상단의 날짜 범위 선택기를 사용하십시오.

![그래프 데이터에 액세스하기 위해 드릴스루](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| 계정별 참여 | 구매 그룹별 참여 | 사용자별 참여 |
| ---------------------- | --------------------------- | -------------------- |
| <li>계정 이름 <li>상태 <li>참여 중인 사람(숫자)<li>참여 활동(숫자) <li>마지막 참여(날짜) | <li>구매 그룹 <li>계정 <li>솔루션 관심 분야 <li>상태 <li>참여 활동(숫자) | <li>이름 <li>상태 <li>이메일(주소) <li>참여 활동(숫자) <li>마지막 참여(날짜) |

오른쪽 상단의 _자세히_ 메뉴 아이콘( **...** )을 클릭하고 **[!UICONTROL 자세히 보기]**&#x200B;를 선택하여 [확장 데이터 및 인사이트 보기](#view-more)를 선택할 수 있습니다.

### 더 보기 {#view-more}

확장 데이터 및 인사이트를 보려면 **[!UICONTROL 자세히 보기]**&#x200B;를 선택하세요.

계정 및 사용자별 ![참여](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

차트에 따라 다음에 대한 확장 데이터가 있습니다.

| 계정/구매 그룹/사람별 참여 | 계정/구매 그룹/시간이 지남에 따라 참여하는 사람 |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>참여 <li>참여 안 함 | <li>일자 <li>계정 / 구매 그룹 / 인력 (숫자) <li>참여/미참여 |

확장 데이터를 복사하려면 오른쪽 상단의 **[!UICONTROL CSV 다운로드]**&#x200B;를 클릭합니다.
