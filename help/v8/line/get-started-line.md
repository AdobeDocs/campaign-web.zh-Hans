---
audience: end-user
title: 开始使用 LINE 消息功能
description: 了解如何使用Adobe Campaign Web用户界面创建和发送LINE消息
feature: Line App
topic: Content Management
role: User
level: Beginner
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f4a1136890e690d81132a520fa2cbd957109a225
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 35%
---
# 开始使用 LINE 消息功能 {#get-started-line}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn1"
>title="LINE 渠道"
>abstract="Adobe Campaign 现在支持 LINE 渠道。 您可以将 LINE 与其他渠道并行使用，在独立投放或工作流中创建并发送包含文本、图像或视频内容的 LINE 消息。"
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=zh-hans" text="请参阅发行说明"

LINE 是一款免费即时消息、语音和视频通话应用程序，可在所有移动设备和 PC 上使用。 您可以使用Adobe Campaign发送LINE消息。 在独立投放或工作流中，与其他渠道一起使用LINE。

![在移动设备上接收的LINE消息示例](assets/line-message.png)

* **[!UICONTROL 投放]**：从左边栏上的&#x200B;**[!UICONTROL 投放]**&#x200B;菜单创建一个独立的LINE投放，类似于短信或推送。 [了解详情](send-line.md)。

* **[!UICONTROL 工作流]**：在工作流画布中，添加&#x200B;**[!UICONTROL LINE]**&#x200B;渠道活动，选择投放模板，然后在投放仪表板中定义内容和设置。 在[本节](../workflows/activities/channels.md)中了解有关渠道活动的更多信息。

  >[!NOTE]
  >
  >在馈送您的&#x200B;**[!UICONTROL LINE]**&#x200B;渠道活动的&#x200B;**[!UICONTROL 构建受众]**&#x200B;活动中，将定向维度更改为&#x200B;**[!UICONTROL 访客订阅]**。 确保在侧面板中启用&#x200B;**[!UICONTROL 显示所有架构]**。 只有在设置了此定向维度后，投放模板选择器才可用。
