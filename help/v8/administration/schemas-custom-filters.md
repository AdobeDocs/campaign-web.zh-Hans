---
title: 添加自定义过滤器
description: 了解如何在列表视图的筛选器窗格中将自定义筛选器添加为快速访问字段。
exl-id: 2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 3%
---
# 添加自定义过滤器 {#custom-filters}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在列表筛选器窗格中选择架构属性作为快速访问字段并限制链接类型自定义筛选器的值，以便用户更快地查找记录。

>[!ENDSHADEBOX]

**[!UICONTROL 清单列表配置]** > **[!UICONTROL 自定义筛选器]**&#x200B;部分允许您选择在架构列表视图的[筛选器窗格](../query/filter.md)中，在&#x200B;**[!UICONTROL 高级筛选器]**&#x200B;规则生成器上方将哪些属性显示为快速访问字段。

有关屏幕定义屏幕以及如何对其进行访问的更多信息，请参阅[访问屏幕定义](schemas-browse-access.md#screen-def)部分。

## 添加自定义过滤器 {#add}

1. 浏览到&#x200B;**[!UICONTROL 架构]**&#x200B;菜单，并使用筛选器找到可编辑的架构。

1. Select列表中的架构名称以将其打开，然后单击架构详细信息视图中的&#x200B;**[!UICONTROL 屏幕版本]**&#x200B;按钮以访问屏幕定义。

1. 转到&#x200B;**[!UICONTROL 清单列表配置]**&#x200B;部分并单击&#x200B;**[!UICONTROL 自定义筛选器]**&#x200B;表上方的省略号图标，然后选择&#x200B;**[!UICONTROL Select属性]**。

   ![自定义筛选器选择](assets/schemas-custom-filters1.png)

1. Select一个或多个属性，然后进行确认。

   您可以选择：

   * 模式的直接属性，例如代码或类别。
   * 链接属性，例如链接到产品的品牌。 在这种情况下，过滤器使用仅限于链接架构的搜索选取器。
   * 链接的子属性，例如链接文件夹的全名或链接收件人的电子邮件。

   ![属性选取器显示直接属性和链接子属性](assets/schemas-custom-filters2.png)

1. 单击&#x200B;**[!UICONTROL 保存]**。 您可以使用上下箭头或通过拖动自定义筛选器来重新排列它们。 要删除筛选器，请单击其行上的省略号图标，然后选择&#x200B;**[!UICONTROL 删除]**。

1. 浏览到此架构的记录列表，并打开筛选器窗格。 在&#x200B;**[!UICONTROL 高级筛选器]**&#x200B;规则生成器的上方，您选择的属性显示为&#x200B;**[!UICONTROL 自定义筛选器]**。

   ![自定义筛选器显示在筛选器窗格中](assets/schemas-custom-filters3.png)

   >[!NOTE]
   >
   >基于日期或日期和时间属性的自定义筛选器将显示为日期范围选取器。

1. 在其中一个自定义筛选器中输入或选择一个值以优化列表。

## 限制链接类型自定义筛选器的值 {#settings}

对于基于链接属性的自定义过滤器，您可以限制选取器中可用的值。

>[!NOTE]
>
>下面描述的&#x200B;**[!UICONTROL 编辑]**&#x200B;选项仅适用于基于链接属性的自定义筛选器。 基于其他属性类型的自定义筛选器只能重新排序或删除。

1. 在链接类型自定义筛选器的行上，单击省略号图标并选择&#x200B;**[!UICONTROL 编辑]**。

   链接类型自定义筛选器上的![编辑选项](assets/schemas-custom-filters4.png)

1. 在&#x200B;**[!UICONTROL 筛选器设置]**&#x200B;选项卡中，单击&#x200B;**[!UICONTROL 编辑筛选器]**，然后使用查询建模器定义一个条件，以限制选取器中可用的值。 例如，使用电子邮件渠道将投放过滤器限制为投放。

   ![链接设置对话框中的筛选器设置选项卡](assets/schemas-custom-filters5.png)

1. 确认更改。
