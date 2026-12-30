---
audience: end-user
title: 使用“生成受众”工作流活动
description: 了解如何使用“生成受众”工作流活动
exl-id: c07bb025-51b7-428e-ba00-cd552f0db9d4
TQID: https://experienceleague.adobe.com/6CerJ1hOBDDc3gAN-AQFuxkiBpbcxH-2YLPAXaBpanE
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '566'
ht-degree: 46%
---
# 生成受众 {#build-audience}

>[!CONTEXTUALHELP]
>id="acw_orchestration_build_audience"
>title="生成受众活动"
>abstract="通过&#x200B;**生成受众**&#x200B;活动，可定义将进入工作流的受众。 在工作流的上下文中发送消息时，不在渠道活动中，而是在&#x200B;**生成受众**&#x200B;活动中定义消息受众。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用“构建”受众定义进入工作流的群体，选择现有受众或基于查询的选择，并查看将受众与渠道投放相结合的示例以得到正确的用户档案。

>[!ENDSHADEBOX]

**生成受众**&#x200B;活动是一个&#x200B;**定位**&#x200B;活动。 此活动允许您定义将输入工作流的受众。 在工作流的上下文中发送消息时，不在渠道活动中，而是在&#x200B;**生成受众**&#x200B;活动中定义消息受众。

要定义受众群体，您可以：

* 选择现有受众，并在客户端控制台中将其创建为列表。
* 选择 Adobe Experience Platform 受众。
* 通过定义和组合筛选条件，使用查询建模器构建新受众。

>[!NOTE]
>
>无法使用构建受众活动定位从文件加载的受众。 为此，您需要先使用&#x200B;**加载文件**&#x200B;活动，然后再使用&#x200B;**协调**&#x200B;活动。 [了解详情](../../audience/about-recipients.md)

<!--
The **Build audience** activity can be placed at the beginning of the workflow or after any other activity. Any activity can be placed after the **Build audience**.
-->

## 配置生成受众活动 {#build-audience-configuration}

>[!CONTEXTUALHELP]
>id="acw_orchestration_build_audience_audienceselector"
>title="受众"
>abstract="选择您的受众，就像设计新投放时使用受众一样。"

请按照以下步骤配置&#x200B;**生成受众**&#x200B;活动：

![显示工作流受众配置界面的屏幕截图。](../assets/workflow-audience.png)

1. 添加一个&#x200B;**生成受众**&#x200B;活动。
1. 定义一个标签。
1. 定义受众类型：**创建您自己的**&#x200B;或&#x200B;**读取受众**。
1. 按照以下选项卡中详述的步骤配置受众。

>[!BEGINTABS]

>[!TAB 创建您自己的（查询）]

要创建自己的查询，请执行以下步骤：

1. 选择&#x200B;**创建您自己的（查询）**。
1. 选择&#x200B;**定位维度**。 利用定向维度，可定义操作定向的群体，如收件人、合同受益人、操作员或订阅者。 默认情况下，目标是收件人维度。 [了解有关定向维度的更多信息](../../audience/targeting-dimensions.md#targeting)
1. 单击定向维度旁边的图标以选择&#x200B;**过滤维度**。 利用筛选维度，您可以通过引用相关标准将筛选器应用到目标群体，而无需更改主要定向维度。 [了解有关定向维度的更多信息](../../audience/targeting-dimensions.md#filtering)
1. 单击&#x200B;**继续**。
1. 使用查询建模器定义查询，与设计新电子邮件时创建受众的方式相同。 [了解如何使用查询建模器](../../query/query-modeler-overview.md)
1. 使用&#x200B;**扩充数据**&#x200B;部分通过数据库中的附加信息（例如合同参考或新闻稿订阅）增强目标数据。 该数据将与受众一起存储在工作流&#x200B;**工作台**&#x200B;中，并且可用于后续的活动。 您可以从外部数据库添加单个扩充属性、集合链接、表达式或字段，并访问高级选项。 有关详细步骤和示例，请参阅[添加扩充数据](enrichment.md#enrichment-add)和[使用外部数据库数据进行扩充](enrichment.md#external-data)。

>[!TAB 读取受众]

要选择现有受众，请执行以下步骤：

1. 选择&#x200B;**读取受众**。
1. 单击&#x200B;**继续**。
1. 选择您的受众，就像设计新投放时使用受众一样。 请参阅此[章节](../../audience/add-audience.md)。

>[!ENDTABS]

## 示例 {#build-audience-examples}

此工作流程示例包含两个&#x200B;**生成受众**&#x200B;活动。 第一个示例针对扑克玩家受众，然后是电子邮件投放。 第二个示例针对 VIP 客户受众，然后是短信投放。

![屏幕截图显示了一个示例工作流，该工作流具有两个针对不同受众的生成受众活动。](../assets/workflow-audience-example.png)