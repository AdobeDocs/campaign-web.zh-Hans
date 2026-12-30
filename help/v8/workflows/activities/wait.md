---
audience: end-user
title: 使用“等待工作流”活动
description: 了解如何使用“等待工作流”活动
exl-id: 970953a1-0091-477c-9f52-596af3a8857d
TQID: 'https://experienceleague.adobe.com/pe-T3-3w5HaS0pNOZITNC1YS5hiJpj3H3P1eM0GmXb8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 38%
---
# 等待 {#wait}

>[!CONTEXTUALHELP]
>id="acw_orchestration_wait"
>title="等待活动"
>abstract="**等待**&#x200B;活动用于推迟从一个活动到另一个活动的过渡。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在具有等待的工作流活动之间插入延迟，设置其持续时间和时间单位，并遵循在电子邮件邀请后发送短信的示例，以便消息在正确的时间到达收件人。

>[!ENDSHADEBOX]

**等待**&#x200B;活动是&#x200B;**流量控制**&#x200B;活动。 它允许在执行两个活动之间经过一定的时间。 例如，它可以用于在电子邮件投放活动后等待几天，然后分析这期间生成的打开次数和点击次数，然后再执行后续操作，如发送提醒电子邮件或创建受众。

## 配置 {#wait-configuration}

请按照以下步骤操作，配置&#x200B;**等待**&#x200B;活动：

1. 向您的工作流添加一个&#x200B;**等待**&#x200B;活动。

1. 指定集客过渡和叫客过渡之间等待的&#x200B;**持续时间**。

1. 在&#x200B;**期间**&#x200B;字段中Select时间单位：秒、分钟、小时或天。

## 示例 {#wait-example}

下面的示例展示了典型用例中的&#x200B;**等待**&#x200B;活动。 发送某个活动的电子邮件邀请。 24小时后，会将短信投放发送到同一群体。

![使用等待活动在电子邮件邀请后24小时发送短信的工作流示例。](../assets/workflow-wait-example.png)