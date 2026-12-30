---
audience: end-user
title: 为投放构建一次性受众
description: 了解如何为投放构建一次性受众。
exl-id: 6f2da017-90d6-497d-bbbd-293775da00e9
TQID: 'https://experienceleague.adobe.com/96G-USwsSAOJUSeXTpgpCTgeCNfwgIBHorvcxvObcuw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '289'
ht-degree: 12%
---
# 生成一次性受众 {#one-time}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用查询建模器查询数据库配置文件，确认所得的群体作为您的投放目标，并可以选择定义控制组，以便在不保存可重用受众的情况下定向投放。

>[!ENDSHADEBOX]

本节介绍如何在创建新投放时构建受众。 在此方案中，通过使用查询建模器查询数据库，定向投放受众中包含的用户档案。 生成的受众仅用于此投放一次，不会保存在受众列表中。

定义投放的主要目标时，您还可以：
* 从&#x200B;**[!UICONTROL 受众]**&#x200B;列表中[Select现有受众](add-audience.md)。
* [从外部文件加载受众](file-audience.md)（仅适用于电子邮件）。

要为投放构建一次性新受众，请执行以下步骤：

1. 从投放创建助手的&#x200B;**受众**&#x200B;部分，单击&#x200B;**[!UICONTROL 选择受众]**&#x200B;按钮。

   [屏幕截图，显示选中了Select受众按钮的投放创建助手的“受众”部分](assets/segment-builder0.png){zoomable="yes"}

1. Select **创建您自己的**&#x200B;以打开查询建模器。 查询建模器允许您通过筛选数据库中包含的数据来定义目标群体。 [了解如何使用查询建模器](../query/query-modeler-overview.md)。

   [显示查询建模器界面的屏幕截图](assets/query-modeler.png){zoomable="yes"}

1. 查询准备就绪后，单击&#x200B;**确认**&#x200B;以将生成的受众用作投放的主要目标。

   您还可以设置对照组来衡量营销活动的影响。 控制组未收到消息。 这样，您可以将收到消息的群体的行为与未收到消息的联系人的行为进行比较。 [了解详情](control-group.md)。