---
audience: end-user
title: 使用 Adobe Experience Manager 创建多语言电子邮件
description: 了解如何使用Campaign Web中的Adobe Experience Manager语言副本创建多语言电子邮件投放。
feature: Email
topic: Content Management
role: User
level: Intermediate
exl-id: 6fc6ff43-ac7f-46c7-aa1a-9489ffc45423
TQID: 'https://experienceleague.adobe.com/t7jTgugTG9NOGwqQ9OMcRCrLcr83sTI5cu-O-iYQsRk'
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
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# 使用 Adobe Experience Manager 创建多语言电子邮件 {#aem-multilingual}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何满足Adobe Experience Manager语言副本的先决条件、启用多语言交付、在Campaign Web中创建内容变体以及管理默认语言，以便您可以发送包含其他语言内容的电子邮件。

>[!ENDSHADEBOX]

通过Adobe Experience Manager集成，您可以使用Adobe Experience Manager语言副本创建多语言电子邮件投放。 这允许您管理不同语言的内容变体，并根据收件人语言偏好提供个性化电子邮件。

## 先决条件 {#prerequisites}

在创建多语言电子邮件投放之前，请确保您已：

* 访问为Adobe Campaign Web界面集成配置的Adobe Experience Manager实例。
* 已创建和批准带有语言副本的Adobe Experience Manager内容。 在[Adobe Experience Manager文档](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/sites/administering/reusing-content/translation/wizard)中了解有关语言复制向导的更多信息
* 配置为接收Adobe Experience Manager内容的电子邮件投放模板。 请参阅[启用多语言模式](#enable-multilingual)部分中详述的步骤。

## 创建多语言投放

要创建多语言电子邮件投放，您首先需要在投放设置中启用多语言选项。 系统会自动检测可用的语言副本，并允许您选择要添加的语言副本。

### 启用多语言模式 {#enable-multilingual}

创建新投放并在高级设置中启用多语言选项。

1. 从&#x200B;**[!UICONTROL 投放]**&#x200B;菜单中，单击&#x200B;**[!UICONTROL 创建投放]**。

   ![](assets/lg-copy-1.png)

1. Select包含AEM内容的&#x200B;**[!UICONTROL 电子邮件投放]**&#x200B;模板，然后单击&#x200B;**[!UICONTROL 创建投放]**。

   ![](assets/lg-copy-2.png)

1. 输入投放标签并配置受众。 [了解详情](../email/create-email.md)

1. 访问您的投放&#x200B;**[!UICONTROL 设置]**，然后导航到&#x200B;**[!UICONTROL 高级]**&#x200B;部分。

1. 启用&#x200B;**[!UICONTROL 启用AEM多语言]**&#x200B;选项。

   ![](assets/lg-copy-3.png)

1. 确保：

   * **[!UICONTROL 内容编辑模式]**&#x200B;设置为&#x200B;**[!UICONTROL AEM]**。
   * 选择了正确的Adobe Experience Manager **[!UICONTROL 外部帐户]**。

1. 单击&#x200B;**[!UICONTROL 保存并关闭]**。

### 创建内容变体 {#create-variants}

Select您的Adobe Experience Manager内容，并选择要包含在投放中的语言变体。

1. 单击&#x200B;**[!UICONTROL 编辑内容]**。

1. Select **[!UICONTROL 创建内容变体]**。

   ![](assets/lg-copy-4.png)

1. 从列表中Select您的Adobe Experience Manager内容。

   ![](assets/lg-copy-5.png)

1. 系统检测与选定内容（父子关系）关联的所有语言副本，例如，如果您的Adobe Experience Manager内容具有法语、德语和意大利语的变体，则所有变体都可供选择。

   Select要包含在投放中的语言变体。

   ![](assets/lg-copy-6.png)

1. 单击&#x200B;**[!UICONTROL 保存]**。

1. 在内容编辑器中查看您的语言变体。 您现在可以[单独管理每个变体](#manage-variants)或继续[发送投放](../monitor/prepare-send.md)。

   ![](assets/lg-copy-7.png)

## 管理语言变体 {#manage-variants}

创建内容变体后，您可以直接在投放中管理它们：

1. 要设置默认语言，请访问所选变体的高级菜单，然后选择&#x200B;**[!UICONTROL 设置为默认语言]**。 如果未设置用户档案的语言首选项或与任何可用变体不匹配，则使用默认语言。

   单击&#x200B;**[!UICONTROL 删除]**&#x200B;以从投放中删除任何变体。

   ![](assets/lg-copy-8.png)

1. 从“内容变体”高级菜单中，单击&#x200B;**[!UICONTROL 管理区域设置]**&#x200B;以将其他区域设置添加到您的投放中。

   ![](assets/lg-copy-9.png)

1. Select要包含更多变体的其他语言副本，请单击&#x200B;**[!UICONTROL 保存]**。

   ![](assets/lg-copy-11.png)

1. 如果在Adobe Experience Manager中更新了内容，请单击&#x200B;**[!UICONTROL 刷新AEM内容]**&#x200B;以将所有变体与最新版本同步。

   ![](assets/lg-copy-10.png)

1. 如果要直接在Campaign中编辑内容或断开与AEM的链接，请单击&#x200B;**[!UICONTROL 取消链接Adobe Experience Manager内容]**。

   >[!CAUTION]
   >
   >取消链接后，无法从Adobe Experience Manager刷新内容或创建新变体。 该内容将独立于Adobe Experience Manager。
