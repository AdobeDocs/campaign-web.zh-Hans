---
audience: end-user
title: 推送投放报告
description: 了解如何访问和使用推送投放报告
exl-id: 4187b553-8de7-40f4-8f30-f62e43323862
TQID: 'https://experienceleague.adobe.com/guXWmt9-cw6X5O897TQ9iZR4e7QccWG9iI-OK6XEIDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '611'
ht-degree: 37%
---
# 推送投放报告 {#push-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_push"
>title="报告发送"
>abstract="利用报告中的&#x200B;**发送**&#x200B;选项卡，可深入洞察访客与投放之间的交互及访客可能遇到的任何潜在错误。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何读取推送投放概览量度、分析目标群体以及解释总体统计信息，以便您可以跟踪单个投放的成功通知、错误和隔离。

>[!ENDSHADEBOX]

**推送投放报告**&#x200B;提供了推送渠道的全面概述，提供了广泛的见解和特定数据。 它提供关于每次投放的表现、效果和结果的全面信息。

## 推送摘要 {#push-summary}

### 投放概述 {#push-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_push_report_overview"
>title="推送投放概述"
>abstract="**推送投放概述**&#x200B;全面概述推送投放，其中提供大量洞察和具体数据。 它提供有关投放的效果、有效性和结果的全面信息。"

**[!UICONTROL 投放概述]**&#x200B;报告提供了关键绩效指标(KPI)，这些指标提供有关访客如何参与推送消息的详细信息。

![此屏幕截图显示投放概述报告，该报告提供有关访客参与推送消息的KPI。](assets/reporting_push_3.png){zoomable="yes"}

+++了解有关推送投放报表量度的更多信息。

* **[!UICONTROL 发送的总数]**：投放准备期间处理的邮件总数。
* **[!UICONTROL 已投放]**：成功发送的邮件数与已发送的邮件总数相关。
* **[!UICONTROL 点击次数]**：与推送消息交互的收件人总数。
* **[!UICONTROL 错误]**：投放期间发生的阻止将投放发送到用户档案的错误总数。

+++

### 目标群体 {#push-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_targeted_population"
>title="推送目标群体"
>abstract="**目标群体**&#x200B;图表显示与推送消息受众相关的数据：要投放的消息和排除项。"

**目标群体**&#x200B;图形和表格显示与受众相关的数据：要投放的消息和排除项。 指标详见下文。

![此屏幕截图显示目标群体图和表，其中显示有关要投放的消息和排除项的数据。](assets/reporting_push_4.png){zoomable="yes"}

+++了解有关推送投放报表量度的更多信息。

* **[!UICONTROL 要投放的邮件]**：投放准备期间处理的邮件总数。
* **[!UICONTROL 排除项]**：已从分析中排除的用户档案数。

+++

### 整体统计信息 {#push-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_overall_stats"
>title="推送整体统计信息"
>abstract="**整体统计信息**&#x200B;报告显示已发送的推送通知的数据：成功次数、错误次数和隔离次数。"

**总体统计信息**&#x200B;报告显示已发送推送通知的数据：成功、错误和隔离。 指标详见下文。

![此屏幕截图显示“总体统计信息”报告，其中显示有关发送的推送通知的成功、错误和隔离的数据。](assets/reporting_push_5.png){zoomable="yes"}

+++了解有关推送投放报表量度的更多信息。

* **[!UICONTROL 成功]**：已成功处理的邮件数。
* **[!UICONTROL 错误]**：在传递期间发生的总错误数，使邮件无法发送到某些用户档案。
* **[!UICONTROL 新隔离]**：已排除并添加到隔离的用户档案数。

+++

### 排除项 {#push-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_exclusions"
>title="推送排除项"
>abstract="**排除项**&#x200B;图表显示阻止（从目标轮廓中排除的）用户轮廓接收消息的各种原因。"

**[!UICONTROL 排除项]**&#x200B;图表显示阻止（从目标轮廓中排除的）用户轮廓接收消息的各种原因。 有关排除规则的详情，请参见[Campaign v8 （控制台）文档](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=zh-Hans#push-error-types){_blank}。

![此屏幕快照显示排除项图形和表，其中显示阻止排除的用户配置文件接收消息的原因。](assets/reporting_push_6.png){zoomable="yes"}

## 投放吞吐量 {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_push"
>title="投放吞吐量报告"
>abstract="投放吞吐量报告提供有关指定时间范围内整个 Platform 的投放吞吐量的详细信息。"

**投放吞吐量**&#x200B;报告提供有关指定时间范围内整个 Platform 的投放吞吐量的详细信息。 用于衡量消息投放速度的主要量度是每小时发送的消息数。

![此屏幕截图显示“投放吞吐量”报告，该报告提供有关平台在指定时间范围内的消息投放速度的详细信息。](assets/reporting_push_2.png){zoomable="yes"}