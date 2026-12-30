---
title: 浏览和访问架构
description: 了解如何在界面中浏览和访问架构。
exl-id: deafd171-0a3f-4ba2-8fa4-09661d8cdb3e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# 访问和配置架构 {#access}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Adobe Campaign中浏览架构、检查其概述和数据库记录并打开屏幕定义，以便您可以自定义架构数据在界面中的显示方式。

>[!ENDSHADEBOX]

可从&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 架构]**&#x200B;菜单访问架构。

![架构列表屏幕显示可用的架构和筛选器](assets/schemas-list.png)

在此屏幕中，可以查看所有现有架构。 过滤器可用于帮助细化列表，例如仅显示可编辑的架构。

要打开架构，请选择其名称。 将显示一个详细的架构视图。

![架构详细信息屏幕，显示架构属性和内容](assets/schema-details.png)

## 架构概述 {#overview}

**[!UICONTROL 概述]**&#x200B;选项卡提供了架构的一般视图：

* **[!UICONTROL 属性]**&#x200B;部分显示关键信息，如架构名称、命名空间和相关联的表名。

* **[!UICONTROL 架构定义]**&#x200B;部分显示有关架构定义的详细信息，包括用于数据协调的主键及其与其他表的链接。

  单击&#x200B;**[!UICONTROL 架构预览]**&#x200B;按钮可查看构成架构的不同字段和链接。 这允许您检查架构的完整结构。 如果架构已使用自定义字段进行扩展，则可以可视化其所有扩展。

* **[!UICONTROL Content]**&#x200B;部分显示架构的XML内容，允许您在源和生成的语法之间进行切换。

## 架构数据 {#data}

**[!UICONTROL 数据]**&#x200B;选项卡提供有关架构数据的信息。

![显示数据结构和属性的架构数据选项卡](assets/schemas-data.png)

## 自定义屏幕显示 {#screen-def}

利用屏幕定义，可配置架构字段在界面中的显示和编辑方式。 您可以为列表视图配置默认列，自定义在详细信息屏幕中显示的自定义字段，添加收藏集列表以显示相关数据，以及用分隔符和可见性条件将字段整理到多个部分中。

要访问屏幕定义，请执行以下操作：

1. 浏览到&#x200B;**[!UICONTROL 架构]**&#x200B;菜单，并使用筛选器找到可编辑的架构。

   ![架构列表屏幕显示可用的架构和筛选器](assets/schemas-list2.png)

1. Select列表中的架构名称以将其打开，然后单击架构详细信息视图中的&#x200B;**[!UICONTROL 屏幕版本]**&#x200B;按钮以访问屏幕定义。

   ![架构列表屏幕显示可用的架构和筛选器](assets/schemas-list3.png)

   不同的列表允许您使用向上和向下箭头图标或拖放它们来重新排列元素。 要删除项目，请单击特定行上的垃圾桶图标，或从省略号图标中选择&#x200B;**[!UICONTROL 全部删除]**。

   ![屏幕定义常规部分](assets/schemas-general.png)

从屏幕定义中，您可以：

* [配置默认列表列](schemas-list-columns.md) — 配置在列表视图中默认显示的列。
* [添加自定义筛选器](schemas-custom-filters.md) — 在列表视图的筛选器窗格中添加快速访问筛选器字段。
* [编辑自定义字段](schemas-custom-fields.md) — 配置哪些自定义字段在详细信息屏幕中显示并将它们整理到多个部分中。
* [添加收藏集列表](schemas-collection-lists.md) — 添加收藏集列表以在配置文件屏幕中显示相关数据。
* [控制对数据的操作](schemas-action-data.md) — 限制自定义架构的创建、编辑和删除操作。

对于支持左侧导航中一个或多个条目的架构，如&#x200B;**nms:delivery**&#x200B;或&#x200B;**xtk:workflow**，屏幕定义还显示&#x200B;**[!UICONTROL 侧导航访问]**&#x200B;部分。 Select与菜单项对应的&#x200B;**[!UICONTROL 删除]**&#x200B;菜单访问权限复选框，可在左侧导航中隐藏该复选框，适用于实例上的所有用户，无论其个人访问权限如何。 某些架构支持多个菜单条目：例如，**nms:delivery**&#x200B;由&#x200B;**[!UICONTROL 投放]**&#x200B;和&#x200B;**[!UICONTROL 事务性消息]**&#x200B;条目共享，因此会为每个条目显示一个复选框。
