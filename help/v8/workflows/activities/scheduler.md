---
audience: end-user
title: 使用调度程序工作流活动
description: 了解如何使用调度程序工作流活动
exl-id: 84142fbe-fd8a-4329-88a5-cf7a8f4e8b8f
TQID: 'https://experienceleague.adobe.com/4-dEr9D64-Lu7eo9M5I937JHRUO5cdKvzXHpTJ1ceKg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 22%
---
# 调度程序 {#scheduler}

>[!CONTEXTUALHELP]
>id="acw_orchestration_scheduler"
>title="调度程序活动"
>abstract="通过&#x200B;**调度程序**&#x200B;活动，可计划何时开始工作流。 应将此活动视为已计划的一次开始。 只能将它用作工作流的第一个活动。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何遵循计划最佳实践，将调度程序活动配置为第一个工作流活动，并通过定期的每日示例定义执行频率，以便在需要时自动启动工作流。

>[!ENDSHADEBOX]

**调度程序**&#x200B;活动是&#x200B;**流控制**&#x200B;活动。 它允许您安排何时启动工作流。 应将此活动视为已计划的一次开始。 只能将它用作工作流的第一个活动。

## 最佳实践 {#scheduler-best-practices}

* 请勿将工作流计划为每15分钟运行一次以上，因为它可能会影响整体系统性能，并在数据库中创建块。
* 要在工作流中发送一次性投放，请添加调度程序活动，并将其设置为运行&#x200B;**一次**。 在投放设置中定义&#x200B;**计划**。
* 要在工作流中发送循环投放，请使用&#x200B;**调度程序**&#x200B;活动并设置执行频率。 循环投放活动不允许您定义计划。

## 配置调度程序活动 {#scheduler-configuration}

>[!CONTEXTUALHELP]
>id="acw_orchestration_schedule_validity"
>title="调度程序有效期"
>abstract="可定义调度程序的有效期。 它可为永久（默认），也可一直有效至特定日期。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_schedule_options"
>title="调度程序选项"
>abstract="定义调度程序的频率。 可在特定时刻执行它、每天、每周或每月执行它一次或多次。"

按照以下步骤配置&#x200B;**调度程序**&#x200B;活动：

![调度程序活动配置接口](../assets/workflow-scheduler.png)

1. 将&#x200B;**调度程序**&#x200B;活动添加到您的工作流。

1. 配置&#x200B;**执行频率**：

   * **一次**：该工作流只执行一次。
   * **每日**：工作流在特定时间执行，每天执行一次。
   * **一天多次**：工作流每天定期执行多次。 设置在特定时间执行或定期执行。
   * **每周**：工作流在指定的时间执行，每周执行一次或多次。
   * **每月**：工作流在指定的时间执行，每月执行一次或多次。 Select中需要执行工作流的月份。 您还可以设置在月份的指定工作日（如每月的第二个星期二）执行。

1. 根据所选频率定义执行详情。 详情字段可能会因所使用的频率（时间、重复频率、指定天数及类似选项）而有所不同。

1. 单击&#x200B;**预览启动时间**&#x200B;以检查工作流接下来十次执行的计划。

1. 定义计划程序的有效期：

   * **永久（永不过期）**：根据指定的频率执行工作流，对时间范围或迭代次数没有任何限制。
   * **有效期**：根据指定的频率执行工作流，直到达到特定日期为止。 指定开始日期和结束日期。

>[!NOTE]
>如果要立即启动工作流，请单击计划程序顶部操作栏中的&#x200B;**执行挂起任务**。 此按钮仅在工作流启动后可用。

## 示例 {#scheduler-example}

在下方的示例中，将活动配置为工作流在2023年10月1日至2024年1月1日的一周中每天早上9点和12点运行多次。

![调度程序活动示例配置](../assets/workflow-scheduler2.png)
