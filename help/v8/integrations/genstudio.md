---
title: 在Adobe Campaign中使用GenStudio for Performance Marketing
description: 了解如何在Adobe Campaign中使用GenStudio for Performance Marketing
feature: Email Design
topic: Content Management, Artificial Intelligence
role: User
level: Beginner, Intermediate
exl-id: c22a44a8-e4e2-453a-9ca2-b80f7c0edc19
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '596'
ht-degree: 6%
---
# 使用 GenStudio for Performance Marketing {#genstudio}

>[!CONTEXTUALHELP]
>id="ac_genstudio_button"
>title="使用 GenStudio 构建的模板"
>abstract="得益于与 Adobe GenStudio for Performance Marketing 的无缝集成，您可以轻松导入使用 Adobe AI 技术优化的 GenStudio 模板。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何与[!DNL GenStudio for Performance Marketing]集成、从[!DNL Adobe Campaign]导出HTML模板以及将生成的电子邮件变体导入到投放中，以便技术和性能营销人员可以协作处理品牌电子邮件。

>[!ENDSHADEBOX]

## GenStudio入门 {#gs-genstudio}

[Adobe GenStudio for Performance Marketing](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/home){target="_blank"}是一个创新型人工智能优先应用程序，它允许营销团队创建自己的广告和电子邮件，以推动符合您的品牌标准并遵守企业政策的有影响力的个性化营销活动。 通过利用Adobe AI技术，它提供了一套全面的工具，可简化内容创建和管理的复杂性，以便创意人员可以专注于创新。

>[!AVAILABILITY]
>
>此功能仅适用于电子邮件渠道。

为了提高营销效率并维护品牌一致性，您可以将&#x200B;[!DNL **GenStudio for Performance Marketing**]&#x200B;体验与&#x200B;[!DNL **Adobe Campaign**]&#x200B;无缝集成。 这使您能够利用[!DNL GenStudio]的AI功能内容创建以及[!DNL Adobe Campaign]的高级编排功能。

>[!INFO]
>
>若要继续，请查看此[概述](https://business.adobe.com/cn/products/genstudio-for-performance-marketing.html#watch-overview){target="_blank"}和[!DNL Adobe GenStudio for Performance Marketing]的[演示](https://business.adobe.com/cn/products/genstudio-for-performance-marketing.html#demo){target="_blank"}。

## 在Adobe Campaign中使用GenStudio功能 {#use-genstudio}

通过[!DNL GenStudio for Performance Marketing]和[!DNL Adobe Campaign]集成，您可以让公司中的营销人员更好地协作以简化流程。

例如，使用[!DNL Adobe Campaign]开发和自动化电子邮件营销活动的技术营销人员可以与使用[!DNL GenStudio]创建内容的性能营销人员协作。

通过此集成，双方可以共同轻松地将[!DNL GenStudio]中的品牌上内容集成到[!DNL Adobe Campaign]中，从而提供针对特定客户细分并促进销售的引人入胜的电子邮件。

### 将HTML模板从Adobe Campaign导出到GenStudio {#export-from-campaign-to-genstudio}

首先，您可以将包含品牌准则的[!DNL Adobe Campaign] HTML模板导出到[!DNL GenStudio for Performance Marketing]。 请按照以下步骤操作。

1. 在[!DNL Adobe Campaign]中，访问电子邮件的内容。 [了解如何操作](../email/create-email.md#create-content)

1. 在电子邮件Designer中，从&#x200B;**[!UICONTROL 更多]**&#x200B;按钮中选择&#x200B;**[!UICONTROL 导出HTML]**。

   ![](assets/genstudio-export-template.png){zoomable="yes"}

1. 将此HTML导出模板上载到[!DNL GenStudio for Performance Marketing]。<!--Make sure you detect the fields that the generative AI uses to insert content in order to create an actionable template.-->

   >[!NOTE]
   >
   >在[HTML用户指南](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/content/templates/use-templates#templates-from-ajo-and-marketo){target="_blank"}专用部分中了解如何将Adobe GenStudio for Performance Marketing模板上载到[!DNL GenStudio]。<!--GenStudio doc to be updated with Campaign-->

1. 在GenStudio中，使用此模板创建多个具有AI提示的电子邮件变体并保存它们。

   >[!NOTE]
   >
   >了解如何在GenStudio专用的[部分](https://experienceleague.adobe.com/zh-hans/docs/genstudio-for-performance-marketing/user-guide/create/create-email-experience){target="_blank"}中创建电子邮件体验。

### 在Adobe Campaign中利用GenStudio体验 {#leverage-genstudio-experiences}

要利用您刚刚通过将变体导入到[!DNL Adobe Campaign]中而创建的[!DNL GenStudio]电子邮件变体，请执行以下步骤。

1. 在[!DNL Adobe Campaign]中，[创建电子邮件投放](../email/create-email.md)。

1. 在电子邮件投放仪表板中，单击&#x200B;**[!UICONTROL 编辑内容]**&#x200B;按钮。 [了解详情](../email/create-email.md#create-content)

1. 在电子邮件Designer主页上，选择&#x200B;**[!UICONTROL 导入HTML]**，然后单击&#x200B;**[!UICONTROL Adobe GenStudio for Performance Marketing]**&#x200B;按钮。

   ![](assets/genstudio-pem-import-email.png){zoomable="yes"}

1. 浏览GenStudio体验以开始构建您的内容。 您可以根据多个标准筛选体验，例如产品、角色、品牌甚至颜色。

   <!--![](assets/genstudio-filter-experiences.png){zoomable="yes"}-->

1. Select一个体验，然后单击&#x200B;**[!UICONTROL 使用]**。

   ![](assets/genstudio-use-experience.png){zoomable="yes"}

1. 在要导入GenStudio体验的文件夹Select。

   ![](assets/genstudio-choose-destination.png){zoomable="yes"}

1. 选定的内容显示在电子邮件Designer中。

   ![](assets/genstudio-email-content.png){zoomable="yes"}

   >[!NOTE]
   >
   >从 [!DNL Adobe Campaign] 模板[&#128279;](#export-from-ajo-to-genstudio)创建的GenStudio体验将直接导入电子邮件Designer。 未使用[!DNL Adobe Campaign]模板创建的GenStudio体验已导入到[兼容模式](../email/existing-content.md)中。

   使用[电子邮件内容编辑工具](../email/create-email-content.md)和[个性化字段](../personalization/personalize.md)根据需要编辑电子邮件。 保存您的内容。

<!--Detail a use case with A/B testing to import other GenStudio variations and track how your tratments are performing.-->


<!--
## How-to video {#video}

Discover the process of exporting an email template from Adobe Campaign to GenStudio for Performance Marketing, crafting brand-compliant emails using the template in GenStudio, and importing them seamlessly back into Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3456059/?captions=chi_hans&quality=12)
TO REPLACE WITH CAMPAIGN VIDEO WHEN/IF RELEASED
-->