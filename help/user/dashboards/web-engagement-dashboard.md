---
title: 웹 참여 대시보드
description: 페이지 보기 분석, 지역별 통찰력 및 업계 세분화를 통해 웹 방문자 행동을 분석하여 컨텐츠 전략에 알려줍니다.
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 9%
---
# 웹 참여 대시보드

방문자가 웹 페이지와 상호 작용하는 방법을 이해하려면 [!DNL Adobe Journey Optimizer B2B Edition]의 웹 참여 대시보드를 사용하십시오. 페이지 보기 수, 알려진 방문자와 알 수 없는 방문자의 보기 수 및 계정 지역 및 업종별 활동을 검토합니다.

_웹 참여 대시보드_&#x200B;에 액세스하려면 왼쪽 탐색에서 **[!UICONTROL 대시보드]** 항목을 선택하십시오. 그런 다음 페이지 상단의 **[!UICONTROL 웹 참여]** 탭을 선택합니다.

![웹 참여 대시보드](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## 대시보드 모집단 {#dashboard-population}

대시보드는 동일한 방문자에 의한 반복 보기를 포함하여 페이지 보기를 계산합니다. 페이지 보기 합계는 고유 방문자 수가 아니라 활동 수입니다. 알려진 방문자와 알 수 없는 방문자 비율은 페이지 조회수에 대한 각 그룹의 점유율을 나타냅니다.

계정 지역 및 업계 차트에는 활성 계정 연결이 필요합니다. [상위 페이지 보기](#top-page-views)에 표시된 모든 보기가 포함되지 않을 수 있습니다.

서로 다른 계정, 구매 그룹 및 활동이 일치하는 사람을 계산하는 [참여 개요 대시보드](./engagement-dashboard.md)와 달리 이 대시보드는 웹 활동 거래량을 측정합니다. 두 대시보드는 참여의 다양한 측면을 측정하므로 그 합계를 직접 비교할 수 없습니다.

## 데이터 필터링 {#filter-data}

다음 특성을 사용하여 표시된 데이터를 필터링하려면 왼쪽 상단의 _필터_( ![필터 아이콘](../assets/do-not-localize/icon-filter.svg)) 아이콘을 클릭하십시오.

* **[!UICONTROL 계정 영역]** - 계정과 연결된 하나 이상의 선택된 지리적 영역별로 데이터를 필터링합니다.
* **[!UICONTROL 계정 업종]** - 계정과 연결된 하나 이상의 선택한 산업 분류별로 데이터를 필터링합니다.
* **[!UICONTROL 날짜 범위]** - 선택한 날짜 범위별로 데이터를 필터링합니다. 기본 범위는 현재 날짜입니다.

![특성별로 표시된 데이터를 필터링합니다](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

데이터를 필터링하는 데 사용할 각 특성의 값을 원하는 만큼 선택하고 **[!UICONTROL 적용]**&#x200B;을 클릭합니다.

## [!UICONTROL 상위 페이지 조회수] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="상위 페이지 조회수"
>abstract="웹 사이트에서 가장 자주 조회되는 페이지로, 어떤 콘텐츠가 가장 많은 트래픽을 유발하는지 파악하는 데 도움이 됩니다."

이 표에는 가장 많이 본 상위 10개의 웹 페이지가 표시되어 방문자에게 가장 인기 있는 콘텐츠를 식별하는 데 도움이 됩니다. 이 데이터에는 다음이 포함됩니다.

| 열 | 설명 |
| ------ | ----------- |
| 페이지 이름 | 웹 페이지의 이름 또는 제목입니다. |
| 총 보기 수 | 동일한 방문자의 반복 보기를 포함하여 페이지를 본 총 횟수입니다. |
| 알려진 방문자 수 (%) | 알려진(확인된) 방문자에 기인한 페이지 보기 횟수의 비율입니다. |
| 알 수 없는 방문자 수 (%) | 알 수 없는(익명) 방문자로 인한 페이지 보기의 비율입니다. |

![상위 페이지 보기 횟수 테이블](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL 계정 지역별 페이지 조회수] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="계정 지역별 페이지 조회수"
>abstract="활성 연결된 계정의 지리적 영역별 페이지 보기 수입니다."

이 시각화는 활성 계정 연결이 있는 보기에 대한 계정 영역별 페이지 보기 횟수를 표시합니다. 이를 사용하여 지역 간 웹 활동을 비교할 수 있습니다. 다음 세부 정보를 보려면 차트의 막대 위로 마우스를 가져갑니다.

* 계정 영역 이름
* 페이지 보기 수

![계정 지역별 페이지 조회수](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL 계정 산업별 페이지 조회수] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="계정 산업별 페이지 조회수"
>abstract="활성 연결 계정의 산업 분류별 페이지 보기 개수."

이 시각화는 활성 계정 연결이 있는 보기에 대한 계정 산업별 페이지 보기 횟수를 표시합니다. 이를 사용하여 업계 간 웹 활동을 비교할 수 있습니다. 다음 세부 정보를 보려면 차트의 막대 위로 마우스를 가져갑니다.

* 계정 업계 이름
* 페이지 보기 수

![계정 산업별 페이지 조회수](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## 데이터 활용 {#engage-with-data}

데이터에 참여하려면 _자세히_(**...**)을(를) 사용하세요. 각 차트의 오른쪽 상단에 있는 메뉴를 선택하고 **[!UICONTROL 자세히 보기]**&#x200B;를 선택하여 확장된 데이터와 통찰력을 봅니다.

표시되는 팝업에는 데이터 분류를 보여 주는 차트와 테이블이 포함됩니다.

데이터를 다운로드하려면 데이터 테이블 오른쪽 상단의 **[!UICONTROL CSV 다운로드]**&#x200B;를 클릭합니다.

![상위 페이지 보기 테이블 추가 팝업 보기 - CSV 다운로드 클릭](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
