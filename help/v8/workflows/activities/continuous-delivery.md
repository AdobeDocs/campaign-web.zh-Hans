---
audience: end-user
title: 使用连续投放工作流活动
description: 了解如何使用连续投放工作流活动
exl-id: 659bddcb-280c-4623-8115-6f975515d1a2
TQID: 'https://experienceleague.adobe.com/uWGhvUmHdS0ixFI4d-uEPgpxSnZoOwNRMbn8aZfqA98'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '277'
ht-degree: 21%
---
# 持续投放 {#continuous-delivery}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用连续投放将收件人添加到单个现有投放并选择投放模板，以便发送和跟踪日志保持与一个投放实例关联，从而简化报告。

>[!ENDSHADEBOX]

**连续投放**&#x200B;活动允许您向现有投放添加新收件人。 此类投放无需每次都创建新投放，更适用于按需发送的小规模提醒或通知，可提升效率。

一次持续投放会创建一个投放实例。 所有投放日志（broadLog）和跟踪日志均指向此次投放，从而简化了监控和报告。

## 配置连续投放活动 {#configure}

1. 将&#x200B;**连续投放**&#x200B;活动添加到您的工作流画布。

   ![显示连续投放活动的屏幕截图](../assets/continuous-delivery.png){zoomable="yes"}

1. 为活动输入自定义&#x200B;**[!UICONTROL 标签]**（可选）。 默认情况下，它标记为“持续交付”。

1. 在&#x200B;**[!UICONTROL 模板]**&#x200B;字段旁边，单击搜索图标以选择投放模板。 只能选择模板（而非标准投放）。 模板定义投放渠道、内容和配置。

1. 在&#x200B;**[!UICONTROL 定位选项]**&#x200B;中，选择如何定义目标群体：

   * **[!UICONTROL 由入站事件指定]**：目标来自入站过渡（来自上游活动，如生成受众或增量查询）。 这是最常见的选项。

   * 在投放模板&#x200B;]**中指定**[!UICONTROL ：目标在模板本身中定义。

   * **[!UICONTROL 在输入事件中指定的文件]**：目标是通过工作流传递的文件提供的。

连续投放活动会自动生成叫客过渡以继续您的工作流。

## 相关主题 {#related}

* [关于工作流活动](about-activities.md)
* [自动投放](automated-delivery.md)
* [电子邮件、短信、推送、直邮活动](channels.md)
* [投放模板](../../msg/delivery-template.md)
