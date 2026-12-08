---
title: XDM 필드 관리
description: XDM 필드 관리를 사용하여 Journey Optimizer B2B Edition에서 사용할 수 있는 데이터를 제어합니다.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# XDM 필드 관리

XDM(경험 데이터 모델) 필드는 [!DNL Journey Optimizer B2B Edition] 응용 프로그램에 데이터를 제공하는 스키마 요소입니다. 여정 노드와 구매 그룹에서 필터 및 제약 조건으로, 그리고 이메일 개인화 및 조건부 콘텐츠와 같은 콘텐츠 기능에 XDM 필드를 사용합니다.

스키마는 표준 XDM 프로필을 기반으로 필드를 정의합니다. 표준 XDM 구성에는 개인 프로필, 비즈니스 계정 및 경험 이벤트가 포함됩니다. 또한 관계형 스키마는 기존의 관계형 데이터베이스와 유사하게 구조화된 데이터를 모델링할 수 있는 필드를 정의합니다.

Adobe Experience Platform(AEP) 스키마에는 일반적으로 복잡한 계층의 많은 필드가 포함됩니다. XDM 스키마 트리를 탐색하는 데는 시간이 걸립니다. XDM 필드 관리는 여정, 구매 그룹 및 개인화와 관련된 필드만 표시하여 필드 선택을 간소화합니다.  관리자는 이러한 필드를 Journey Optimizer B2B Edition에서 사용할 수 있도록 활성화하며, 어떤 필드가 읽기 전용인지 또는 편집 가능한지도 지정합니다.

XDM을 이해하고 데이터 엔지니어 또는 B2B 고객 데이터 플랫폼(CDP) 데이터 모델링 이해 당사자와 공동 작업하는 관리자는 다음 단계를 사용하여 [!DNL Journey Optimizer B2B Edition]에 대한 XDM 필드를 구성합니다.

## XDM 구성 액세스

1. 왼쪽 탐색에서 **[!UICONTROL 관리]** > **[!UICONTROL 구성]**&#x200B;을 선택합니다.

1. 중간 패널에서 **[!UICONTROL XDM 구성]**&#x200B;을 클릭합니다.

   * **[!UICONTROL 표준]** 및 **[!UICONTROL 관계형]** 탭을 사용하여 새 필드를 추가하고 Journey Optimizer B2B edition에서 사용할 수 있도록 설정하십시오.

   * **[!UICONTROL 이벤트]** 탭을 사용하여 [특정 AEP Experience 이벤트 및 관련 필드를 선택](./configure-aep-events.md)하여 여정 이벤트 노드에 사용하십시오.

## 지원되는 필드 유형 및 제한 {#field-types-limits}

[!DNL Journey Optimizer B2B Edition]은(는) 선택한 각 XDM 필드를 호환되는 필드 형식에 매핑합니다. 대상 유형은 XDM 스키마보다 엄격한 제한을 가질 수 있습니다. 예를 들어 XDM 문자열 필드에는 기본 길이 제한이 없지만 [!DNL Journey Optimizer B2B Edition]은(는) 문자열 값을 255자 또는 2,000자로 제한합니다.

다음 표에는 지원되는 XDM 유형과 해당 값에 적용되는 제한이 나와 있습니다.

| XDM 유형 | Journey Optimizer B2B Edition 유형 | 제한 |
| --- | --- | --- |
| 문자열 | 문자열 | [기본 XDM 필드](./field-mapping.md)의 경우 255자. 기타 관리되는 필드의 경우 2,000자. |
| 숫자(더블) | 부동 | 소수점 값은 반올림될 수 있습니다. |
| 정수, 긴, 짧은, 바이트 | 정수 | -2,147,483,648~2,147,483,647 |
| 부울 | 부울 | `true` 또는 `false` |
| 일자 | 일자 | 1000년~9999년 |
| 날짜/시간 | 날짜/시간 | 1000년~9999년 |

개체, 맵 및 배열 유형은 지원되지 않습니다. 열거형 필드는 해당 기본 형식의 제한을 사용합니다. 예를 들어 문자열 열거형 필드는 문자열 제한을 사용합니다.

사용자 지정 문자열 속성의 경우 2,000자가 넘는 값이 트리밍됩니다. 계정 및 영업 기회 동기화가 한도 초과 값을 거부합니다(오류 610).

## 필드 선택

>[!IMPORTANT]
>
>언제든지 새 필드를 선택하거나 더 이상 필요하지 않은 필드를 선택 취소하여 필드 선택을 업데이트할 수 있습니다. 이 스키마를 사용하여 여정을 게시하면 스키마 구조를 잠급니다. 스키마 삭제 또는 이름 변경, 새 필드 추가 또는 필드 유형 변경은 지원되지 않으며 여정 오류가 발생할 수 있습니다.

필드를 선택하려면 다음 지침을 사용하십시오.

* [지원되는 필드 형식](#field-types-limits)이 있는 필드만 선택하고 해당 값이 각 형식에 대한 제한 내에 있는지 확인하십시오.
* 스키마가 여정에서 사용된 후에만 새 필드를 추가할 수 있습니다.
* 필드를 삭제하거나 이름을 바꾸거나 필드 유형을 변경하면 여정 기능에 문제가 발생할 수 있습니다. 스키마를 조작할 때 주의하십시오.
* 스키마 이름을 바꾸거나 삭제하거나 관계형 스키마의 키를 수정하지 마십시오.

### 표준 스키마

_[!UICONTROL 표준]_ 탭에서 표준 클래스에 대한 _관리되는 필드_ 및 _업데이트할 수 있는 필드_&#x200B;를 편집할 수 있습니다.

* 관리 필드는 여정, 구매 그룹 및 개인화 기능에 표시됩니다.
* 업데이트할 수 있는 필드는 _계정 프로필 업데이트_ 및 _개인 프로필 업데이트_ 여정 노드에 대한 제약 조건 역할을 합니다.

![XDM 구성을 보여주는 표준 클래스 탭](./assets/xdm-standard.png){width="600" zoomable="yes"}

이 목록에는 두 개의 클래스가 포함됩니다.

* **[!UICONTROL XDM 개별 프로필]**
* **[!UICONTROL XDM 비즈니스 계정]**

표시되는 클래스 정보는 다음과 같습니다.

* 관리되는 필드 수
* 업데이트할 수 있는 필드 수
* 마지막 업데이트 시간

유니온 스키마에서 필드를 선택하려면 클래스 이름을 클릭하여 관리되는 필드 선택 대화 상자를 엽니다. 또는 _추가 메뉴_(**...**)를 클릭하세요. 아이콘을 클릭하고 관리 필드와 업데이트 가능 필드 중에서 선택합니다.

![관리 필드와 업데이트할 수 있는 필드 중에서 선택하려면 기타 메뉴 아이콘을 클릭하세요](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>필드는 먼저 _관리_&#x200B;되어야 _업데이트할 수 있음_&#x200B;이 됩니다. 선택한 _업데이트할 수 있는 필드_&#x200B;은(는) 사용자 제공 스키마에 있어야 합니다. 스키마에는 시스템 정의 필드를 제외한 필수 필드가 포함되지 않을 수 있습니다.

#### 관리되는 필드

**[!UICONTROL 관리되는 필드]**&#x200B;를 선택하면 _필드 선택_ 대화 상자에 구성 가능한 모든 필드가 나열됩니다.

1. 각 XDM 스키마에 대해 최대 100개의 필드를 선택합니다.

   _[!UICONTROL 검색]_ 필드를 사용하여 표시된 목록을 이름별로 필터링하십시오. **[!UICONTROL 선택한 필드만 표시]** 슬라이더를 사용하여 현재 선택 항목을 검토하십시오.

   구성 가능한 필드 옵션을 표시하는 표준 XDM 스키마에 대한 ![관리 필드 선택 대화 상자](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. 선택 내용을 확인하려면 **[!UICONTROL 저장]**&#x200B;을 클릭하세요.

#### 업데이트할 수 있는 필드

**[!UICONTROL 계정 프로필 업데이트]** 또는 **[!UICONTROL 개인 프로필 업데이트]** 여정 작업을 통해 수정할 필드를 선택하려면 업데이트할 수 있는 필드를 설정하십시오.

업데이트할 수 있는 필드를 구성하려면 먼저 해당 필드가 사용자 지정 데이터 세트에 있어야 합니다. 사용자 지정 데이터 집합 워크플로에 대한 설명은 [데이터 집합 만들기 및 데이터 수집](https://experienceleague.adobe.com/ko/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"}을 참조하고 **[!UICONTROL 스키마에서 데이터 집합 만들기]** 옵션을 사용하십시오. 이 데이터 세트는 업데이트할 수 있는 필드를 분리하는 데 사용됩니다. 업데이트할 수 있는 모든 필드는 이 데이터 세트에 있어야 합니다.

>[!IMPORTANT]
>
>업데이트 가능한 필드 보호:
>
>* 스키마 - 스키마는 B2B 개인 기본 ID(`b2b.personKey.sourceKey`)를 사용해야 합니다. XDM 개별 프로필 클래스에서 스키마의 필수 필드는 `identityMap` 또는 `personID`과(와) 같이 시스템에서 정의되어야 합니다.
>* 데이터 세트 - 이미 사용 중인 데이터 세트를 다른 용도로 사용하지 마십시오. 업데이트할 수 있는 필드를 저장하기 위한 전용 데이터 세트를 만드는 것이 좋습니다. 각 XDM 스키마에 대해 별도의 데이터 세트를 사용합니다.

개별 프로필에 대한 데이터 세트를 만들고 비즈니스 계정에 대한 데이터 세트를 만듭니다. 구성 프로세스 중에 각 새 데이터 세트를 선택합니다.

1. **[!UICONTROL 데이터 세트]**&#x200B;에 대해 만든 새 데이터 원본을 선택하십시오.

1. 선택한 데이터 세트에서 필드를 선택합니다.

   ![XDM 스키마 구성의 데이터 세트에서 업데이트할 수 있는 필드를 선택하는 대화 상자](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. 변경 내용을 적용하려면 **[!UICONTROL 저장]**&#x200B;을 클릭하세요.

### 관계형 스키마

관계형 스키마를 사용하면 사용자 정의 데이터 클래스를 생성할 수 있습니다. 여러 데이터 세트에 액세스하여 데이터 요구 사항에 맞게 클래스를 만들 수 있습니다. 여정 결정 및 전자 메일 개인화에서 구매, 라이선스 및 이벤트 등록과 같은 비즈니스 엔터티에 대해 [관계형 스키마](https://experienceleague.adobe.com/ko/docs/experience-platform/xdm/schema/relational#)를 사용하십시오. 스키마당 최대 20개의 스키마와 최대 50개의 필드를 선택할 수 있습니다.

구성된 관계형 스키마 및 필드의 사용을 지원하는 여러 기능이 있습니다.

* [콘텐츠 개인화](../content/personalization.md#custom-datasets)
* [여정 의사 결정(경로 분할)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [그룹 역할 구매](../buying-groups/buying-groups-role-templates.md#add-the-template-roles)(B2B 개인용 전용)

>[!NOTE]
>
>이 기능은 현재 계정 관련 및 사용자 관련 사용자 지정 개체 사용 사례를 지원하며, 향후 더 많은 표준 개체 사용 사례를 지원할 계획입니다.

스키마 편집기를 사용하여 관계형 스키마를 만들 수 있습니다(왼쪽 탐색 영역에서 **[!UICONTROL 데이터 관리]** > **[!UICONTROL 스키마]**(으)로 이동).

>[!BEGINSHADEBOX]

**스키마 요구 사항**

[과(와) 함께 사용할 스키마를 만드는 경우 [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/ko/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data), 다음 구성 값이 필요합니다.

* 동작: 레코드
* 세그먼테이션: 활성화됨
* 관계 유형: 다대일
* 참조 스키마: B2B 계정 또는 B2B 개인
* 필수 필드: 기본 키, 외래 키 및 버전 설명자
* 관련 데이터 세트: 스키마에 정의 및 매핑됨

>[!ENDSHADEBOX]

[!DNL Journey Optimizer B2B Edition]에서 사용할 관계형 스키마 필드를 선택하려면 다음을 수행하십시오.

1. 스키마를 보려면 **[!UICONTROL 관계형]** 탭을 선택하십시오.

   Adobe Journey Optimizer B2B edition에 대한 비즈니스 엔터티 필드를 표시하는 스키마 편집기의 ![관계형 스키마 탭](assets/xdm-relational.png){width="600" zoomable="yes"}

1. **[!UICONTROL 관계형 XDM 스키마 선택]**&#x200B;을 클릭합니다.

   >[!NOTE]
   >
   >이 Beta 기능 릴리스에서는 _계정 및 People Many-to-One 사용자 지정 개체_&#x200B;만 지원됩니다.

1. 관계형 스키마를 선택하고 **[!UICONTROL 다음]**&#x200B;을 클릭합니다.

   ![대화 상자에서 관계형 스키마 선택](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. 네임스페이스를 입력하거나 기본 네임스페이스를 사용하십시오. **[!UICONTROL 다음]**&#x200B;을 클릭합니다.

   네임스페이스는 한 번만 설정할 수 있으며 이 작업을 되돌릴 수 없습니다.

   ![네임스페이스 만들기 대화 상자의 기본 네임스페이스](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. 관계형 스키마 필드를 검토합니다.

   필드 메타데이터를 보려면 _정보_ ![정보 아이콘](../assets/do-not-localize/icon-info-light.svg) 아이콘을 클릭하십시오.

1. 여정 및 개인화에 대해 활성화할 필드를 선택합니다.

   플랫폼은 다음 필수 필드를 자동으로 선택합니다.

   * 외래 키
   * 기본 키
   * 버전 설명자

   _[!UICONTROL 검색]_ 필드를 사용하여 표시된 목록을 이름별로 필터링하십시오. **[!UICONTROL 선택한 필드만 표시]** 슬라이더를 사용하여 현재 선택 항목을 검토하십시오.

   ![대화 상자에서 관계형 스키마의 필드 선택](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.
