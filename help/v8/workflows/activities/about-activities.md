---
audience: end-user
title: 使用工作流活动
description: 了解如何使用工作流活动
exl-id: 6ba3bcfd-84eb-476c-837d-5aa473b820cd
TQID: 'https://experienceleague.adobe.com/Yt-mvqKULJIMshitpuuU03U7Dl2m0DnhWoP8kdBoaUI'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: d1110311-2ca4-442b-be37-088a6db845ee
    internal-label: Data Management activities
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '655'
ht-degree: 17%
---
# 关于工作流活动 {#workflow-activities}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在受众操作的定位活动、处理群体数据的数据管理活动以及消息传递的渠道和流量控制活动之间进行选择，以便您能够为每个工作流选择正确的构建基块。

>[!ENDSHADEBOX]

工作流活动分为三类。 根据具体情况，可用的活动可能会有所不同。

以下各章节详细介绍了所有活动：

* [定位和数据管理活动](#targeting)
* [渠道活动](#channel)
* [流量控制活动](#flow-control)

![工作流活动概述](../assets/workflow-activities.png)

## 目标选择活动 {#targeting}

这些活动特定于定位。 通过定义受众，并使用交集、并集或排除操作拆分或组合这些受众，可构建一个或多个目标受众。

* [构建受众](build-audience.md)：定义目标群体。 Select现有受众，或使用查询建模器定义您自己的查询。 您还可以配置&#x200B;**扩充数据** （可用于查询）。
* [更改数据源](change-data-source.md)：更改工作流工作表的数据源。
* [更改维度](change-dimension.md)：在构建工作流时更改定向维度。
* [合并](combine.md)：对入站群体执行分段。 使用并集、交集或排除项。
* [重复数据删除](deduplication.md)：删除集客活动结果中的重复项。
* [扩充](enrichment.md)：定义要在工作流中处理的附加数据。 配置活动以使用附加数据完成输出过渡。
* [增量查询](incremental-query.md)：按计划查询数据库。 每次运行此活动时，它都会排除以前执行的结果，仅定向新元素。
* [协调](reconciliation.md)：定义Adobe Campaign数据库中的数据与工作表中的数据（如从外部文件加载的数据）之间的链接。
* [保存受众](save-audience.md)：更新现有受众或从工作流上游计算的群体创建新受众。
* [拆分](split.md)：将传入的群体划分为多个子集。

## 数据管理活动 {#data}

这些活动专门用于操纵和丰富人口数据。

* [数据加载(RDBMS)](data-loading-rdbms.md)：将数据直接从外部关系数据库加载到您的工作流中。
* [提取文件](extract-file.md)：将数据从Adobe Campaign作为外部文件导出到另一个系统。
* [加载文件](load-file.md)：使用存储在外部文件中的配置文件和数据。
* [传输文件](transfer-file.md)：接收或发送文件、测试文件是否存在或列出服务器上的文件。 使用的协议可以是服务器到服务器协议，也可以是 HTTP 协议。
* [JavaScript代码](javascript-code.md)：在工作流上下文中执行JavaScript代码片段。
* [订阅服务](subscription-services.md)：在单个操作中订阅或退订多个配置文件来或从中订阅服务。
* [更新数据](update-data.md)：对数据库中的字段执行批量更新。 您可以利用多个选项，以个性化方式更新数据。

## 渠道活动 {#channel}

通过Adobe Campaign Web，您可以跨多个渠道自动执行营销活动。 将渠道活动合并到画布中，以创建根据客户行为触发操作的跨渠道工作流。 以下&#x200B;**渠道**&#x200B;活动可用：电子邮件、短信、Android和iOS推送通知。 [了解如何在工作流的上下文中设置投放](channels.md)。

## 流量控制活动 {#flow-control}

>[!CONTEXTUALHELP]
>id="acw_orchestration_start"
>title="结束活动"
>abstract="您可以使用&#x200B;**开始**&#x200B;活动以图形方式标记工作流的始点。 此活动无功能性影响，因此为可选活动。"

以下活动专用于组织和执行工作流。 这些活动的主要任务是协调其他活动：

* [审批](approval.md)：将任务分配给组或单个操作员，并根据他们的答案路由工作流。
* [外部信号](external-signal.md)：从另一个工作流或API调用触发工作流执行。
* [分支](fork.md)：创建叫客过渡以同时启动多个活动。
* [加入](join.md)：同步工作流的多个执行分支。
* [计划程序](scheduler.md)：工作流启动时进行计划。
* **开始**&#x200B;和结束[结束](end.md)：以图形方式标记工作流的开始和结束。 它们是可选的，不会对其自身产生任何功能影响。

  >[!NOTE]
  >
  >请注意，**开始**&#x200B;活动会自动添加到在26.3版本之前创建的所有工作流。 默认情况下，它不会插入新工作流中。

* [测试](test.md)：根据指定的条件启用转换。
* [等待](wait.md)：暂时暂停执行部分工作流。