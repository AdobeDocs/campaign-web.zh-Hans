---
audience: end-user
title: 使用保存受众工作流活动
description: 了解如何使用“分叉工作流”活动
exl-id: 0f7cbc34-0536-493e-bb3b-0b1ac93d1232
TQID: 'https://experienceleague.adobe.com/gYU7Y1zdgGhBqeCrt0UXlMV6F9UKGcDWKUsdQYI7uXU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '475'
ht-degree: 14%
---
# 保存受众 {#save-audience}

>[!CONTEXTUALHELP]
>id="acw_orchestration_save_audience"
>title="保存受众"
>abstract="使用此活动更新现有受众或从工作流中的上游计算得出的群体创建新受众。 创建的受众被添加到受众的列表，并可通过&#x200B;**受众**&#x200B;菜单找到这些受众。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_saveaudience_outbound"
>title="生成出站过渡"
>abstract="如果您想在&#x200B;**保存受众**&#x200B;活动之后添加过渡，请使用此选项。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何保留工作流填充为可重复使用的受众，选择创建或更新设置，并遵循刷新现有受众中的订阅者以供以后营销活动使用的定期示例。

>[!ENDSHADEBOX]

**保存受众**&#x200B;活动是&#x200B;**定位**&#x200B;活动。 利用此活动，可使用工作流上游计算的群体更新现有受众或创建新受众。 创建的受众将添加到应用程序受众列表中，并可通过&#x200B;**受众**&#x200B;菜单使用。

此活动主要用于通过将同一工作流中计算得出的群体组转换为可重复使用的受众来保留这些群体。 将其连接到其他定向活动，如&#x200B;**构建受众**&#x200B;或&#x200B;**合并**&#x200B;活动。

## 配置保存受众活动 {#save-audience-configuration}

按照以下步骤配置&#x200B;**保存受众**&#x200B;活动：

![描述：保存受众活动的工作流配置](../assets/workflow-save-audience.png)

1. 将&#x200B;**保存受众**&#x200B;活动添加到您的工作流。

1. 在&#x200B;**模式**&#x200B;下拉列表中，选择要执行的操作：

   * **创建或更新现有受众**：定义&#x200B;**受众标签**。 如果受众已存在，则会更新受众；否则，将创建新受众。

   * **更新现有受众**：从现有受众列表中选择要更新的&#x200B;**受众**。

1. Select适用于现有受众的&#x200B;**更新模式**：

   * **使用新数据替换受众内容**：所有受众内容都将被替换，旧数据将丢失。 仅保留&#x200B;**保存受众**&#x200B;活动的集客过渡中的数据。 此选项会清除已更新受众的受众类型和定向维度。

   * **使用新数据完成受众**：保留旧受众内容，并将来自&#x200B;**保存受众**&#x200B;活动的集客过渡的数据添加到旧受众内容中。

1. 如果要在&#x200B;**保存受众**&#x200B;活动之后添加过渡，请选中&#x200B;**生成叫客过渡**&#x200B;选项。

随后，受众的详细信息视图中会提供所保存受众的内容，可通过&#x200B;**受众**&#x200B;菜单访问该视图。 此视图中可用的列对应于工作流&#x200B;**保存受众**&#x200B;活动的集客过渡的列。

## 示例 {#save-audience-example}

下方的示例展示了如何通过定位进行简单的受众更新。 计划程序每月运行一次工作流。 查询可检索订阅了不同可用应用程序的所有用户档案。 **保存受众**&#x200B;活动通过删除自上次工作流执行以来取消订阅服务的用户档案并添加新订阅的用户档案来更新受众。