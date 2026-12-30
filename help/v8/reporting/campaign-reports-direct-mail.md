---
audience: end-user
title: 直邮渠道的营销活动报表
description: 了解直邮渠道的营销活动报表
exl-id: 7817d4c5-1f97-4b17-8a5f-f1a5b8701fe9
TQID: 'https://experienceleague.adobe.com/QKxR-bOuqjwx6Rmn0ncEESNE-A1-1yH2bDFPhzfDPXE'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '609'
ht-degree: 18%
---
# 外部投放渠道的营销活动报告 {#campaign-reports-direct-mail}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何通过投放概览量度、初始受众统计和执行结果分析直邮营销活动效果，以及如何对呼叫中心和自定义外部渠道重用同一报告。

>[!ENDSHADEBOX]

每个营销活动报告都分为不同的小组件，其中详细说明了营销活动的成功和错误。 对于外部投放渠道，报告和量度详述如下。 在[此页面](campaign-reports.md)中了解如何访问您的营销活动报告。

直邮上下文中介绍了以下报表。 此外，它还适用于呼叫中心和自定义外部渠道。

## 投放摘要 {#delivery-summary-direct}

### 投放概述 {#delivery-overview-direct}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_delivery_overview_direct_mail"
>title="投放概述"
>abstract="**投放概述**&#x200B;提供了关键绩效指标 (KPI)，可深入洞察访客与每次直邮投放的互动情况。 这些量度概述如下。"

**[!UICONTROL 投放概述]**&#x200B;显示关键绩效指标(KPI)，提供对访客与每个直邮投放交互情况的深入分析。 这些量度概述如下。

![直邮营销活动投放指标概述](assets/direct-mail-campaign-overview.png){zoomable="yes"}{align="center"}

+++了解有关投放概述量度的更多信息。

* **[!UICONTROL 要投放的邮件]**：投放准备期间处理的邮件总数。

* **[!UICONTROL 已投放]**：成功发送的邮件数与已发送的邮件总数相关。

* **[!UICONTROL 错误]**：投放和自动返回处理期间累计的错误总数与已发送消息的总数之比。

* **[!UICONTROL 总点击次数]**：在投放中至少点击一次的不同收件人的总数。

+++

### 初始目标受众统计信息 {#delivery-summary-direct-initial-target}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_target_audience_direct_mail"
>title="初始目标受众统计信息"
>abstract="收件人数据和消息信息会显示在&#x200B;**初始目标受众统计**&#x200B;表中，其反映了投放准备分析。"

**[!UICONTROL 初始目标受众统计信息]**&#x200B;表显示与收件人相关的数据。 在投放准备期间计算指标，并显示初始受众、要发送的消息数和排除的收件人数。

![直邮营销活动的初始目标受众的统计信息](assets/direct-mail-campaign-target-audience.png){zoomable="yes"}

+++了解有关初始目标受众统计量度的更多信息。

* **[!UICONTROL 初始受众]**：目标收件人的总数。

* **[!UICONTROL 要投放的邮件]**：投放准备后要投放的邮件总数。

* **[!UICONTROL 被规则拒绝]**：应用规则时分析期间忽略的地址总数，例如缺少地址、隔离地址或规则上的地址。

+++

### 执行统计信息 {#delivery-summary-direct-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_execution_statistics_direct_mail"
>title="投放统计信息"
>abstract="**执行统计信息**&#x200B;表格详述直邮投放是否成功和发生的错误。"

![直邮营销活动的执行统计信息](assets/direct-mail-campaign-exec.png)

**[!UICONTROL 执行统计信息]**&#x200B;表提供了每个直邮投放成功的明细，详述指标如下。

+++了解有关投放统计量度的更多信息。

* **[!UICONTROL 要投放的邮件]**：投放准备后要投放的邮件总数。

* **[!UICONTROL 成功]**：已成功处理的邮件数与要传递的邮件数相关。

* **[!UICONTROL 错误]**：投放和自动回弹处理期间累计的错误总数，与要投放的消息数相关。

* **[!UICONTROL 新隔离]**：在投放失败后隔离的地址总数（例如，用户未知、无效域），与要投放的消息数相关。

+++

### 生成的点击流 {#click-streams}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_clicks_direct_mail"
>title="生成的点击流"
>abstract="**生成的点击流**&#x200B;表显示有关接收者与投放如何互动的可用数据。"

![直邮营销活动的点击流数据](assets/direct-mail-campaign-clicks.png){zoomable="yes"}{align="center"}

**生成的点击流**&#x200B;表说明了阻止从目标配置文件中排除的用户配置文件接收消息的原因。

+++了解有关生成的点击流度量的详细信息。

* **[!UICONTROL 唯一点击次数]**：在投放中至少点击一次的不同收件人的总数。

* **[!UICONTROL 总点击次数]**：投放中链接的点击总数。

* **[!UICONTROL 反应性]**：点击投放的目标收件人数量与打开投放的目标收件人的预计数量之比。

+++
