---
audience: end-user
title: 短信投放报告
description: 了解如何访问和使用短信投放报告
exl-id: 153d3a85-0d39-42db-9906-1e7f2d1d5bae
TQID: 'https://experienceleague.adobe.com/C-KNGxZ2YfM6sHQVJARzemPJ0ltBtmrG7Ps2y5K-jx0'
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
source-wordcount: '652'
ht-degree: 30%
---
# 短信投放报告 {#sms-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_sms"
>title="报告发送"
>abstract="利用报告中的&#x200B;**发送**&#x200B;选项卡，可深入洞察访客与投放之间的交互及访客可能遇到的任何潜在错误。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何读取SMS投放概览量度、分析目标群体和解读总体统计信息，以跟踪单个投放的已发送消息、成功投放、错误和隔离。

>[!ENDSHADEBOX]

**SMS投放概述**&#x200B;提供您的SMS投放的详细摘要，提供广泛的见解和特定数据。 它包括有关投放的性能、效果和结果的全面信息。

## 投放摘要 {#delivery-summary}

### 投放概述 {#sms-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_sms_report_overview"
>title="短信投放概述"
>abstract="**短信投放概述**&#x200B;全面概述短信投放，其中提供大量洞察和具体数据。 它提供有关投放的效果、有效性和结果的全面信息。"

**[!UICONTROL 投放概述]**&#x200B;报告提供了关键绩效指标(KPI)，这些指标提供关于成功率和错误率以及访客如何参与短信消息的详细信息。

![描述：该图像显示了投放概述报告，其中包括成功率、错误率和访客参与度等KPI。](assets/reporting_sms_3.png){zoomable="yes"}

+++了解有关短信投放报告量度的更多信息。

* **[!UICONTROL 发送的总数]**：投放准备期间处理的消息百分比和总数。

* **[!UICONTROL 成功]**：成功发送的邮件数占已发送邮件总数的百分比和数目。

* **[!UICONTROL 点进率]**：与短信投放中包含的链接进行交互的用户百分比和数量。

* **[!UICONTROL 错误]**：投放期间发生的错误百分比和错误总数，导致无法将其发送到用户档案。

+++

### 目标群体 {#sms-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sms_targeted_population"
>title="短信目标群体"
>abstract="**目标群体**&#x200B;图表显示与短信受众相关的数据：要投放的消息和排除项。"

**目标群体**&#x200B;图形和表格显示与受众相关的数据。 指标详见下文。

![描述：该图像显示了目标人口图和表，其中包含要投放的消息和排除项等量度。](assets/reporting_sms_4.png){zoomable="yes"}

+++了解有关短信投放报告量度的更多信息。

* **[!UICONTROL 要投放的邮件]**：投放准备期间处理的邮件总数和百分比率。

* **[!UICONTROL 排除项]**：已从分析中排除的用户档案的数量和百分比率。
+++

### 整体统计信息 {#sms-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sms_overall_stats"
>title="短信整体统计信息"
>abstract="**整体统计信息**&#x200B;报告显示已发送的短信的数据：成功次数、错误次数和隔离次数。"

**总体统计信息**&#x200B;报告显示已发送SMS消息的数据。 指标详见下文。

![描述：该图像显示了“总体统计信息”报告，其中包括成功率、错误和隔离等度量。](assets/reporting_sms_5.png){zoomable="yes"}

+++了解有关短信投放报告量度的更多信息。

* **[!UICONTROL 成功]**：成功处理的邮件数量和百分比率。

* **[!UICONTROL 错误]**：传递期间发生的错误总数和百分比，阻止将消息发送到特定用户档案。

* **[!UICONTROL 新隔离]**：已排除并添加到隔离的用户档案的数量和百分比比率。
+++

### 排除项 {#sms-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sms_exclusions"
>title="短信排除项"
>abstract="**排除项**&#x200B;图表显示阻止（从目标轮廓中排除的）用户轮廓接收消息的各种原因。"

**[!UICONTROL 排除项]**&#x200B;图形和表格显示了阻止用户配置文件（已从目标配置文件中排除）接收消息的原因。 有关排除规则的详情，请参见[Campaign v8 （控制台）文档](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=zh-Hans#sms-quarantines){_blank}。

![描述：该图像显示了“排除项”图形和表，其中详细说明了将用户配置文件排除在接收消息之外的原因。](assets/reporting_sms_6.png){zoomable="yes"}

## 投放吞吐量 {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_sms"
>title="短信投放吞吐量"
>abstract="**投放吞吐量**&#x200B;报告展示有关指定时间范围内的投放吞吐量的详细信息。 用于衡量消息投放速度的主要量度是每小时发送的消息数。"

此报表提供有关指定时间范围内的投放吞吐量的详细信息。 用于衡量消息投放速度的主要量度是每小时发送的消息数。

![描述：此图像显示“投放吞吐量”报告，其中包括指定时间范围内每小时发送的消息数等量度。](assets/reporting_sms_2.png){zoomable="yes"}