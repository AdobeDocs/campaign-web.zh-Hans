---
audience: end-user
title: 过滤器列表
description: 了解如何使用内置和自定义筛选器来筛选Adobe Campaign Web列表。
exl-id: 41c3c4c3-5991-4223-ad02-e2531d76fdda
TQID: 'https://experienceleague.adobe.com/a683b5CBnXIK41ltJJeX9cBgMh2drsjlzoAicypOLzA'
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
source-wordcount: '487'
ht-degree: 0%
---
# 过滤器列表 {#filter-lists}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将上下文筛选器应用于Adobe Campaign Web列表，然后使用查询建模器创建自定义筛选规则，以便您可以使用自己的条件来优化列表中显示的信息。

>[!ENDSHADEBOX]

Adobe Campaign Web在每个对象列表中提供过滤器，使您能够根据特定的上下文条件过滤信息。 例如，您可以根据投放的状态、渠道、联系日期或文件夹来筛选投放。 您还可以隐藏校样。

>[!IMPORTANT]
>
>提供了全新的查询建模器界面。 新的规则生成器简化了界面，让您能够更轻松地构建查询。 要切换到此体验，请按右上角的切换按钮。 您可以随时返回经典查询建模器，只需返回切换开关以禁用新界面即可。 您可以应用与这个新界面中的查询建模器相同的原则。
>![显示新规则生成器界面](assets/query-modeler-toggle.png){zoomable="yes"}切换的图像

## 应用过滤器 {#apply}

要将筛选器应用到列表，请单击位于列表左上角、搜索栏旁边的&#x200B;**[!UICONTROL 显示筛选器]**&#x200B;按钮。

过滤器窗格随即打开，显示选定列表的可用过滤器。 例如，您可以根据促销活动的状态、开始和结束日期或存储文件夹来筛选促销活动，可以根据其渠道和存储文件夹来筛选订阅服务列表。

显示列表可用筛选器的![筛选器窗格](assets/filters-pane.png){zoomable="yes"}{width="70%" zoomable="yes"}

要根据您自己的条件筛选列表，请创建自定义筛选条件。 为此，请浏览到筛选器窗格的底部，然后单击&#x200B;**添加规则**&#x200B;按钮。 [了解如何创建自定义筛选器](#custom)。

>[!NOTE]
>
>对于自定义架构，管理员可以将自己的快速访问字段添加到&#x200B;**添加规则**&#x200B;按钮上方的筛选器窗格中。 有关详细信息，请参阅[添加自定义筛选器](../administration/schemas-custom-filters.md)。

筛选器应用于列表后，即可在搜索栏下方可见。 您可以随时删除单个筛选器，也可以通过单击&#x200B;**全部清除**&#x200B;按钮删除所有筛选器。

## 创建自定义筛选条件 {#custom}

自定义筛选条件允许您根据自己的特定条件优化列表。 它们使用Campaign查询建模器设计。 要创建自定义过滤器，请执行以下步骤：

1. 打开筛选器窗格，然后单击窗格底部的&#x200B;**添加规则**&#x200B;按钮。

1. 此时将打开查询建模器。 根据需要，定义并组合过滤器标准。 有关如何使用查询建模器的详细信息，请参阅[此部分](../query/query-modeler-overview.md)。

   以下示例显示了一个自定义过滤器，该过滤器设计为在营销活动列表中显示由运行部门或瑜伽部门的操作员运行的短信营销活动。

   ![显示按部门过滤的SMS营销活动的自定义过滤器示例](assets/filters-sample.png){zoomable="yes"}{width="70%" zoomable="yes"}

1. 配置自定义筛选器后，单击&#x200B;**[!UICONTROL 确认]**&#x200B;以将其应用于列表。