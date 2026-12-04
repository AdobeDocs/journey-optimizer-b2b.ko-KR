---
title: 이메일 옵트아웃을 [!DNL Marketo Engage] (으)로 정렬
description: '[!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] 및 프로덕션 [!DNL Marketo Engage] 인스턴스 간에 이메일 구독 취소를 정렬하는 방법을 알아봅니다.'
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# 이메일 옵트아웃을 [!DNL Marketo Engage]&#x200B;(으)로 정렬 {#align-opt-outs}

프로덕션 [!DNL Marketo Engage] 인스턴스도 사용하는 경우 [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] 및 [!DNL Marketo Engage]에 걸쳐 이메일 옵트아웃(구독 취소)을 정렬할 수 있습니다. 한 시스템에서 가입 해지하는 사람은 그 후 모든 시스템에서 억제됩니다. 프로덕션 [!DNL Marketo Engage] 인스턴스는 선택 사항이므로 이 페이지는 하나를 사용하는 경우에만 적용됩니다. 보낼 때 [!DNL Journey Optimizer B2B Edition]이(가) 동의를 평가하는 방법에 대한 자세한 내용은 [동의 환경 설정](./channels-consent-preferences.md)을 참조하세요.

## 관련 시스템 {#align-systems}

| 시스템 | 옵트아웃 정렬의 역할 |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | [!DNL Journey Optimizer B2B Edition]에 대한 프로필 저장소 및 신뢰할 수 있는 원본. 모든 소스가 업데이트하는 동의 속성을 보유합니다. |
| [!DNL Journey Optimizer B2B Edition] | 이메일을 전송하고 이메일 구독 취소 이벤트를 통해 구독 취소를 캡처합니다. |
| [!DNL Journey Optimizer B2B Edition]에 대해 [!DNL Marketo Engage] 인스턴스가 프로비저닝됨 | [!DNL Journey Optimizer B2B Edition]의 전자 메일 게재 및 워크플로를 지원하는 백그라운드 인스턴스입니다. 고객용 제품이 아니며, 직접 사용하지 않습니다. |
| 프로덕션 [!DNL Marketo Engage] 인스턴스 | 기본 [!DNL Marketo Engage] 인스턴스입니다. [!DNL Journey Optimizer B2B Edition]에서 트리거된 작업을 실행할 수 있지만 [!DNL Journey Optimizer B2B Edition]과(와) 데이터를 공유하지 않습니다. 원본 연결로 설정한 경우에만 해당 데이터가 [!DNL Experience Platform]에 도달합니다. |

다음 다이어그램은 이 페이지에서 나중에 설명하는 각 정렬 옵션에 대해 이러한 시스템 간에 옵트아웃이 이동하는 방식을 보여 줍니다.

![여정 전자 메일 간에 전자 메일 동의를 정렬하는 세 가지 옵션, [!DNL Marketo Engage] 및 [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## 동의 저장 방법 {#align-consent-storage}

모든 원본은 [!DNL Experience Platform] 프로필에서 단일 동의 특성(옵트인 또는 옵트아웃)을 업데이트합니다. [!DNL Journey Optimizer B2B Edition]과(와) [!DNL Marketo Engage]이(가) 모두 동일한 특성에 씁니다. 별도로 구독 취소 이벤트는 사용자가 이메일을 통해 옵트아웃할 때 [!DNL Journey Optimizer B2B Edition]과(와) [!DNL Marketo Engage] 모두에서 생성됩니다.

| 시스템 | 필드 | 값 |
| --- | --- | --- |
| [!DNL Experience Platform]&#x200B;([!DNL Journey Optimizer B2B Edition]에 대한 진실의 원본) | `consents.marketing.email.val` | `n`(옵트아웃) 또는 값 없음 |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

[!DNL Marketo Engage] 원본 연결은 `unsubscribed`을(를) `consents.marketing.email.val`에 매핑합니다. `TRUE`이(가) `n`이(가) 됩니다. `FALSE`은(는) 값을 생성하지 않으며, [!DNL Journey Optimizer B2B Edition]은(는) 옵트인된 것으로 처리합니다.

>[!CAUTION]
>
>필드에는 다양한 값 형식과 의미가 사용됩니다. 예를 들어 [!DNL Marketo Engage]에서 `unsubscribed = TRUE`은(는) 개인이 옵트아웃했음을 의미하고 [!DNL Experience Platform]에서 `val = n`은(는) 개인이 옵트아웃되었음을 의미합니다. 값을 주의 깊게 매핑합니다.
>
>[!DNL Journey Optimizer B2B Edition]과(와) [!DNL Marketo Engage]이(가) 동일한 동의 특성에 쓰기 때문에 특성에서만 동기화하면 마지막 업데이트가 이전 특성을 덮어쓰고 피드백 루프를 만들 수 있습니다. 다음 옵션은 구독 취소 이벤트 또는 단일 원본에서 동기화하여 이 문제를 방지합니다.

## 동기화 일정 {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition]과(와) [!DNL Experience Platform]은(는) 비대칭 일정에 따라 백그라운드에서 동의를 동기화합니다.

* [!DNL Journey Optimizer B2B Edition] ~ [!DNL Experience Platform]: 약 4시간마다
* [!DNL Experience Platform] ~ [!DNL Journey Optimizer B2B Edition]: 약 24시간마다

소스 연결을 통해 [!DNL Experience Platform]에 들어가는 [!DNL Marketo Engage] 데이터가 약 15분마다 스트리밍됩니다.

>[!NOTE]
>
>이 페이지의 대기 시간은 테스트 중에 관찰된 대략적인 값입니다. 서비스 수준 약정이 아닙니다.

## 정렬 옵션 {#align-options}

다음 옵션은 동기화의 양방향을 다룹니다. 옵션 1과 2는 [!DNL Journey Optimizer B2B Edition]에서 [!DNL Marketo Engage]&#x200B;(으)로 옵트아웃을 보냅니다. 옵션 3은 [!DNL Marketo Engage]에서 [!DNL Journey Optimizer B2B Edition]&#x200B;(으)로 옵트아웃을 전송하며 옵트인도 지원합니다.

| | 옵션 1: 여정 작업 | 옵션 2: Audience 활성화 | 옵션 3: [!DNL Marketo Engage] 구독 취소 페이지 |
| --- | --- | --- | --- |
| 방향 | [!DNL Journey Optimizer B2B Edition] - [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] - [!DNL Marketo Engage] | [!DNL Marketo Engage] - [!DNL Journey Optimizer B2B Edition] |
| 구독 취소가 캡처되는 위치 | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| 대략적인 지연 시간 | 약 30분 | 약 24-48시간 | 약 24시간 |

### 옵션 1: 여정 작업 {#align-option-journey}

[!DNL Journey Optimizer B2B Edition]명의 사용자 여정은 구독 취소 이벤트를 수신하고 [!DNL Marketo Engage] 캠페인을 직접 호출합니다. 이 옵션이 가장 빠르며 거의 실시간으로 비표시 가능합니다. 기존 [!DNL Marketo Engage] 원본 연결을 통해 변경 내용이 [!DNL Experience Platform]&#x200B;(으)로 돌아갑니다.

![개인 여정이 [!DNL Marketo Engage] 캠페인에 이메일 구독 취소 및 동기화 동의를 기록하도록 요청합니다.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**데이터 흐름:**

1. 사용자가 [!DNL Journey Optimizer B2B Edition] 이메일을 통해 구독을 취소합니다. `mailingKey.sourceType`에 의해 범위가 지정된 `directMarketing.emailUnsubscribed` 이벤트가 생성됩니다.
1. 사용자 여정은 이벤트를 수신하고 **캠페인 요청** 작업을 실행합니다.
1. 프로덕션 [!DNL Marketo Engage] 인스턴스의 트리거 캠페인이 `unsubscribed`을(를) `TRUE`(으)로 설정하는 **데이터 값 변경** 흐름 단계를 실행합니다.
1. [!DNL Marketo Engage] 원본 연결을 통해 [!DNL Experience Platform]&#x200B;(으)로 업데이트가 반환됩니다.

[!DNL Journey Optimizer B2B Edition]에서 백그라운드 동기화를 통해 [!DNL Experience Platform]에 바로 구독 취소가 전달됩니다(약 4시간).

**대기 시간:** 약 30분. 여기에는 [!DNL Journey Optimizer B2B Edition]에서 [!DNL Marketo Engage]&#x200B;(실시간에 가까움), [!DNL Marketo Engage] 스마트 캠페인 및 [!DNL Marketo Engage]에서 [!DNL Experience Platform]&#x200B;(약 15분)이 포함됩니다.

**설정한 항목:**

* [!DNL Journey Optimizer B2B Edition]에서: 프로덕션 [!DNL Marketo Engage] 인스턴스, `emailUnsubscribed`에 대한 XDM 여정 구성(`mailingKey.sourceType` 포함) 및 **캠페인 요청** 작업이 있는 사용자 인스턴스와의 통합.
* [!DNL Marketo Engage]에서: **데이터 값 변경**&#x200B;을 실행하는 **캠페인 요청**&#x200B;에 트리거 캠페인이 있는 운영 프로그램

**이점:**

* 세 가지 옵션 중 가장 빠릅니다.
* `sourceType`에 의해 범위가 지정되었으므로 [!DNL Journey Optimizer B2B Edition]에서 시작된 구독 취소만 전파됩니다.

**고려 사항:** 여정 작업과 수신 스마트 캠페인을 빌드하고 유지 관리해야 합니다.

### 옵션 2: Audience 활성화 {#align-option-audience}

[!DNL Experience Platform]이(가) 구독 취소 이벤트에서 대상을 빌드하고 [!DNL Marketo Engage]에 대해 활성화합니다. 논리는 [!DNL Experience Platform]에 있습니다. 옵트인을 지원하려면 시간 기반 기준이 필요합니다.

![[!DNL Experience Platform]은(는) 캠페인이 옵트아웃을 기록하는 [!DNL Marketo Engage]에 대한 구독 취소 대상을 활성화합니다.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**데이터 흐름:**

1. 사용자가 [!DNL Journey Optimizer B2B Edition] 이메일을 통해 구독을 취소하고 구독 취소 이벤트가 [!DNL Experience Platform]&#x200B;(으)로 전송됩니다.
1. [!DNL Experience Platform]에서 옵트인에 대한 시간 기반 기준을 사용하여 구독 취소 이벤트에 대상이 만들어집니다.
1. 대상은 [!DNL Marketo Engage] 대상을 통해 [!DNL Marketo Engage]에 대해 활성화됩니다.
1. [!DNL Marketo Engage] 스마트 캠페인이 대상 멤버십을 읽고 `unsubscribed`을(를) `TRUE`(으)로 설정합니다.

**대기 시간:** 약 24-48시간. 여기에는 [!DNL Journey Optimizer B2B Edition] - [!DNL Experience Platform]&#x200B;(약 4시간), [!DNL Experience Platform] 일괄 처리 세분화(24시간마다), 활성화(약 2시간), [!DNL Marketo Engage] 스마트 캠페인 및 [!DNL Marketo Engage] - [!DNL Experience Platform]&#x200B;(약 15분)이 포함됩니다.

**설정한 항목:**

* [!DNL Experience Platform]에서: 구독 취소 이벤트(공유 동의 특성 아님), 옵트인에 대한 시간 기반 기준 및 활성화가 있는 [!DNL Marketo Engage] 대상을 기반으로 하는 대상입니다.
* [!DNL Marketo Engage]에서 대상 멤버십을 읽고 **데이터 값 변경**&#x200B;을 실행하는 스마트 캠페인입니다.

**이점:**

* 피드백 루프를 방지하는 공유 속성이 아닌 이벤트를 기반으로 합니다.
* 시간 기반 기준은 사람들이 다시 옵트인할 때 구독 취소 대상에서 제거합니다.

**고려 사항:**

* 배치 세분화 일정에 따라 달라지므로 다른 옵션보다 느립니다.
* 조정할 추가 시스템([!DNL Journey Optimizer B2B Edition]에서 [!DNL Experience Platform], [!DNL Experience Platform]에서 [!DNL Marketo Engage], [!DNL Marketo Engage]에서 [!DNL Experience Platform]).

### 옵션 3: [!DNL Marketo Engage] 구독 취소 페이지 {#align-option-marketo-page}

[!DNL Journey Optimizer B2B Edition] 구독 취소 페이지를 사용하는 대신 프로덕션 인스턴스의 [!DNL Marketo Engage] 구독 취소 페이지를 사용하십시오. 사용자가 가입 해지하면 [!DNL Marketo Engage]이(가) 해당 사용자의 `unsubscribed` 필드를 `TRUE`(으)로 설정합니다. [!DNL Marketo Engage] 원본 연결은 개인 레코드를 [!DNL Experience Platform]에 동기화하고 필드를 동의 특성에 매핑합니다. 그런 다음 백그라운드 동기화가 변경 사항을 [!DNL Journey Optimizer B2B Edition]에 전달합니다.

![[!DNL Marketo Engage]은(는) [!DNL Experience Platform]개의 프로필 업데이트를 구독 취소하여 여정 이메일을 표시하지 않습니다.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**데이터 흐름:**

1. 사용자가 [!DNL Marketo Engage] 구독 취소 페이지(또는 웹 폼 또는 CRM 업데이트)를 통해 구독을 취소합니다. [!DNL Marketo Engage]이(가) 개인 레코드에서 `unsubscribed`을(를) `TRUE`(으)로 설정합니다.
1. [!DNL Marketo Engage] 원본 연결은 개인 레코드를 [!DNL Experience Platform]에 동기화하고 `unsubscribed`을(를) `consents.marketing.email.val`에 매핑(`n`(으)로 설정)합니다.
1. 백그라운드 동기화가 업데이트된 동의 특성을 [!DNL Experience Platform]에서 [!DNL Journey Optimizer B2B Edition]&#x200B;(으)로 전달합니다.
1. [!DNL Journey Optimizer B2B Edition]에서 제외된 사용자입니다.

**대기 시간:** 약 24시간. 여기에는 [!DNL Marketo Engage]에서 [!DNL Experience Platform]까지(약 15분) 및 [!DNL Experience Platform]에서 [!DNL Journey Optimizer B2B Edition]까지(약 24시간)가 포함됩니다.

**설정한 항목:** 기존 [!DNL Marketo Engage] 구독 취소 옵션(전자 메일, 웹 양식 또는 CRM) 및 [!DNL Experience Platform]의 기존 [!DNL Marketo Engage] 원본 연결입니다.

**이점:**

* 기존 소스 연결을 재사용하므로 새 설정이 거의 필요하지 않습니다.
* 구독 취소와 옵트인 모두에 대해 하나의 경로를 제공합니다.

**고려 사항:**

* [!DNL Marketo Engage] 구독 취소 페이지에서 발생하는 구독 취소는 [!DNL Journey Optimizer B2B Edition] 전자 메일 보고서에 포함되지 않습니다.
* [!DNL Experience Platform]의 백그라운드 동기화로 인해 [!DNL Journey Optimizer B2B Edition]의 적용은 약 24시간 정도 걸립니다.

## 옵트인 권장 사항 {#align-opt-in}

[!DNL Marketo Engage] 경로에서 옵트인을 유지합니다. 재동의는 [!DNL Marketo Engage]에서 시작되며 [!DNL Journey Optimizer B2B Edition]에 빌드된 별도의 기본 설정 센터가 아닌 옵션 3과 동일한 소스 연결 경로를 통해 흐릅니다.

![[!DNL Marketo Engage] 옵트인은 [!DNL Experience Platform] 프로필을 업데이트하여 여정 전자 메일의 자격을 복원합니다.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. 사용자가 [!DNL Marketo Engage] 웹 양식을 통해 다시 옵트인하거나 영업 담당자가 CRM의 레코드를 업데이트합니다.
1. [!DNL Marketo Engage] 원본 연결이 개인 레코드를 [!DNL Experience Platform]에 동기화합니다. `unsubscribed`을(를) `FALSE`(으)로 설정하면 동의 특성이 지워지고 해당 사용자가 옵트인된 것으로 처리됩니다.
1. 해당 사용자는 [!DNL Journey Optimizer B2B Edition]에서 다시 전자 메일을 받을 수 있습니다.

이 경로는 기존 설정을 재사용하고, 재동의를 위해 단일 원본을 유지하며, 덮어쓰기 및 피드백 루프 위험이 발생하는 여러 시스템의 공유 동의 속성 작성을 방지합니다. 옵션 2를 사용하는 경우, 또한 대상자의 시간 기반 기준을 사용하여 다시 옵트인하는 사람들이 구독 취소 대상자에서 탈퇴하도록 합니다.
