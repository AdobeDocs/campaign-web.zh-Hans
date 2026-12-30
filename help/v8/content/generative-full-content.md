---
audience: end-user
title: 创新型内容
description: 了解如何使用Journey Optimizer中的AI生成完整的内容体验。
exl-id: d9d35c1d-13db-4d2c-82f8-1629fd1e5848
TQID: 'https://experienceleague.adobe.com/nXCZiZL0nd7Jso0wMFrBCEZCzzcx83-c0BdI-PxCOp4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1660'
ht-degree: 2%
---
# 生成完整内容 {#generative-full-content}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Adobe Campaign Web中为电子邮件和登陆页生成文本和图像，优化生成的变体，并为推送通知创建标题、消息和图像，从而跨渠道提供完整的品牌内内容体验。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>在开始使用此功能之前，请阅读相关的[护栏和限制](generative-gs.md#generative-guardrails)。
></br>
>
>在使用AI在Adobe Campaign Web中生成内容之前，您必须同意[用户协议](https://www.adobe.com/cn/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"}。 有关更多信息，请与您的 Adobe 代表联系。

在Adobe Campaign Web中使用AI，跨电子邮件、登陆页和推送通知渠道生成完整的内容体验。 AI通过创建与受众产生共鸣的全面内容，帮助您优化投放的影响。

## 用于电子邮件和登陆页面 {#email-web-channels}

使用AI为您的电子邮件投放和登陆页面生成完整的内容体验，并生成文本和图像。 这项强大的功能可帮助您创建引人注目的品牌内内容，这些内容可通过所有数字接触点与您的受众连接。

### 访问和配置 {#access-configure}

在开始使用AI创建内容之前，您需要设置投放并打开内容编辑器。 使用以下步骤准备工作区并访问生成内容面板。

1. 创建和配置投放：

   * **电子邮件**：创建和配置电子邮件投放后，单击&#x200B;**[!UICONTROL 编辑内容]**。 [了解详情](../email/create-email-content.md)
   * **登陆页面**：创建和配置登陆页面后，单击&#x200B;**[!UICONTROL 编辑内容]**。 [了解详情](../landing-pages/create-lp.md)

1. 根据需要个性化您的布局，并访问&#x200B;**[!UICONTROL 生成内容]**&#x200B;菜单。

   ![显示品牌选择和提示字段的“生成内容”面板](assets/full-email-1.png){zoomable="yes"}

### 生成完整内容 {#generate-content}

打开“生成内容”后，您现在可以配置生成设置，以创建与您的品牌和营销活动目标相匹配的内容。 自定义文本和图像参数、添加品牌资产并提供提示，以指导AI为您的受众生成相关变体。

1. Select您的&#x200B;**[!UICONTROL Brand]**，以确保AI生成的内容符合您的品牌规范。 [了解有关Brands的更多信息](brands.md)。

1. 通过描述要在&#x200B;**[!UICONTROL 提示]**&#x200B;字段中生成的内容，优化内容。

   如果您在编写提示时需要帮助，请访问&#x200B;**[!UICONTROL 提示库]**，该库提供了多种提示想法以改进投放。 [了解有关提示最佳实践的更多信息](ai-assistant-prompting-guide.md)

   ![显示Adobe Campaign Web中的提示库的屏幕截图](assets/full-email-2.png){zoomable="yes"}

1. **对于电子邮件**，您可以切换&#x200B;**[!UICONTROL 主题行]**&#x200B;和&#x200B;**[!UICONTROL 预编译标头]**&#x200B;选项以将其包含在变量生成中。

1. 使用&#x200B;**[!UICONTROL 文本设置]**&#x200B;选项定制提示：

   * **[!UICONTROL 通信策略]**：为生成的文本选择最合适的通信样式。
   * **[!UICONTROL 语言]**：选择所生成内容的语言。
   * **[!UICONTROL 音调]**：确保您的电子邮件音调可与您的受众引起共鸣。 无论您想听起信息性、娱乐性还是说服力，AI都会相应地调整消息。

     ![显示Adobe Campaign Web中的文本设置选项的屏幕截图](assets/full-email-4.png){zoomable="yes"}

1. 选择您的&#x200B;**[!UICONTROL 图像设置]**：

   * **[!UICONTROL 内容类型]**：对可视元素的性质进行分类，区分不同的可视表示形式，如照片、图形或艺术品。
   * **[!UICONTROL 视觉强度]**：通过调整图像的强度来控制其影响。 较低的设置(2)产生更柔和的外观，而较高的设置(10)使图像更生动。
   * **[!UICONTROL 颜色和色调]**：调整颜色的总体外观以及传达的气氛或气氛。
   * **[!UICONTROL 光源]**：修改图像中的光源，以调整其大气形状并突出显示特定元素。
   * **[!UICONTROL 合成]**：在图像的框架中排列元素。

1. 从&#x200B;**[!UICONTROL 引用内容]**&#x200B;菜单中，单击&#x200B;**[!UICONTROL 上载文件]**&#x200B;以添加任何品牌资产，这些品牌资产包含可以提供其他上下文人工智能的内容或选择以前上载的内容。

   以前上载的文件在&#x200B;**[!UICONTROL 上载的引用内容]**&#x200B;下拉列表中可用。 只需切换您想要包含到层代中的资产。

   ![显示Adobe Campaign Web中的品牌设置选项的屏幕截图](assets/full-email-3.png){zoomable="yes"}

1. 提示就绪后，单击&#x200B;**[!UICONTROL 生成]**。

### 优化并完成 {#refine-finalize}

生成内容变体后，您可以优化结果以确保它们满足您的确切要求。 审查品牌定位、调整语调和语言，并准备内容以在投放中激活。

1. 生成后，浏览&#x200B;**[!UICONTROL 变体]**。

1. 单击百分比图标可查看您的&#x200B;**[!UICONTROL 品牌一致性得分]**&#x200B;并识别与您的品牌的所有不一致性。

   了解有关[品牌一致性分数](brands-score.md)的更多信息。

   ![](assets/full-email-7.png){zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 预览]**&#x200B;以查看所选变体的全屏版本，或单击&#x200B;**[!UICONTROL 应用]**&#x200B;以替换当前内容。

1. 导航到&#x200B;**[!UICONTROL 预览]**&#x200B;窗口中的&#x200B;**[!UICONTROL 优化]**&#x200B;选项以访问其他自定义功能：

   * **[!UICONTROL 重写]**：重写邮件，同时保留其含义。 此选项可帮助您在不更改核心消息的情况下生成替代措辞、改善流量或调整词语。

   * **[!UICONTROL 使用更简单的语言]**：使用AI编辑/优化您的语言，确保更广大的受众拥有清晰易懂的语言。

   * **[!UICONTROL 翻译]**：简化您的语言，确保更广大的受众能够清晰地访问这些内容。

   * **[!UICONTROL 更改语调]**：调整消息语调以更好地匹配您的沟通风格，即使其更友好、更专业、更紧急或更励志。

   * **[!UICONTROL 更改沟通策略]**：根据您的目标修改消息传送方式，如创建紧急消息或强调令人兴奋的吸引力。

     ![显示选项的细化菜单](assets/full-email-5.png){zoomable="yes"}

1. 打开&#x200B;**[!UICONTROL 品牌一致性]**&#x200B;选项卡，查看内容如何与[品牌指南](brands.md)保持一致。

1. 找到相应的内容后，请单击&#x200B;**[!UICONTROL Select]**。

1. 插入个性化字段以根据用户档案数据自定义您的内容。 然后，单击&#x200B;**[!UICONTROL 模拟内容]**&#x200B;按钮以控制渲染，并使用测试配置文件检查个性化设置。 [了解详情](../preview-test/preview-content.md)

1. 查看并激活您的内容：
   * **电子邮件**：定义内容、受众和计划后，您就可以准备电子邮件投放了。 [了解详情](../monitor/prepare-send.md)
   * **登陆页面**：登陆页面准备就绪后，您可以发布该登陆页面，以供在消息中使用。 [了解详情](../landing-pages/create-lp.md)

## 适用于移动渠道 {#mobile-channels}

“生成内容”还支持为移动推送通知生成内容，从而允许您为移动应用程序创建引人入胜的标题、消息和图像。 这有助于您在所有客户接触点（包括移动设备）之间保持一致、高质量的通信。

### 访问和配置 {#mobile-access-configure}

要使用AI生成推送通知内容，请首先设置推送投放并打开内容编辑器。 以下步骤将指导您准备投放并访问生成内容工具。

1. 创建和配置推送通知投放后，单击&#x200B;**[!UICONTROL 编辑内容]**。

   有关配置推送投放的详细信息，请参阅[此页面](../push/create-push.md)。

1. 根据需要个性化您的推送通知。 [了解详情](../push/content-push.md)

1. 访问&#x200B;**[!UICONTROL 显示生成内容]**&#x200B;菜单。

   ![显示“显示生成内容”菜单的屏幕快照](assets/push-genai-1.png){zoomable="yes"}

### 生成完整内容 {#mobile-generate-content}

访问为推送通知生成内容后，您可以配置生成设置以创建引人注目的移动内容。 定义文本和图像偏好设置，选择品牌资产，并使用提示生成吸引移动用户的推送通知变体。

1. Select您的&#x200B;**[!UICONTROL Brand]**，以确保AI生成的内容符合您的品牌规范。 [了解有关Brands的更多信息](brands.md)。

1. 通过描述要在&#x200B;**[!UICONTROL 提示]**&#x200B;字段中生成的内容，优化内容。

   如果您在制作提示时寻求帮助，请访问&#x200B;**[!UICONTROL 提示库]**，该库提供各种提示想法以改进您的投放。 [了解有关提示最佳实践的更多信息](ai-assistant-prompting-guide.md)

   ![生成包含提示字段和选项的内容](assets/push-genai-2.png){zoomable="yes"}

1. 选择要生成的字段：**[!UICONTROL 标题]**、**[!UICONTROL 子标题]**、**[!UICONTROL 消息]**&#x200B;和/或&#x200B;**[!UICONTROL 图像]**。

1. 使用&#x200B;**[!UICONTROL 文本设置]**&#x200B;选项定制提示：

   * **[!UICONTROL 通信策略]**：为生成的文本选择最合适的通信样式。
   * **[!UICONTROL 语言]**：选择所生成内容的语言。
   * **[!UICONTROL 音调]**：推送通知的音调应该会与受众产生共鸣。 无论您想听起信息性、娱乐性还是说服力，AI都可以相应地调整信息。

     推送通知的![文本设置面板](assets/push-genai-3.png){zoomable="yes"}

1. 选择您的&#x200B;**[!UICONTROL 图像设置]**：

   * **[!UICONTROL 内容类型]**：对可视元素的性质进行分类，区分不同的可视表示形式，如照片、图形或艺术品。
   * **[!UICONTROL 视觉强度]**：通过调整图像的强度来控制其影响。 较低的设置(2)产生更柔和、更受限的外观，而较高的设置(10)使图像更生动且视觉更强大。
   * **[!UICONTROL 光源]**：调整图像中的光源以调整其大气形状并突出显示特定元素。
   * **[!UICONTROL 合成]**：在图像的框架中排列元素。

     ![推送通知的图像设置](assets/push-genai-4.png){zoomable="yes"}

1. 从&#x200B;**[!UICONTROL 引用内容]**&#x200B;菜单中，单击&#x200B;**[!UICONTROL 上载文件]**&#x200B;以添加任何品牌资产，这些品牌资产包含可以提供其他上下文人工智能的内容或选择以前上载的内容。

   以前上载的文件在&#x200B;**[!UICONTROL 上载的引用内容]**&#x200B;下拉列表中可用。 只需切换您想要包含到层代中的资产。

1. 提示就绪后，单击&#x200B;**[!UICONTROL 生成]**。

### 优化并完成 {#mobile-refine-finalize}

查看生成的推送通知变体后，您可以优化内容以使其更加完美。 在激活推送营销活动之前，使用优化工具调整语言和语气、验证品牌一致性及个性化内容。

1. 浏览生成的&#x200B;**[!UICONTROL 变体]**。

1. 单击百分比图标可查看您的&#x200B;**[!UICONTROL 品牌一致性得分]**&#x200B;并识别与您的品牌的所有不一致性。

   了解有关[品牌一致性分数](brands-score.md)的更多信息。

   ![生成的推送通知变体具有品牌一致性分数](assets/push-genai-6.png){zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 预览]**&#x200B;以查看所选变体的全屏版本，或单击&#x200B;**[!UICONTROL 应用]**&#x200B;以替换当前内容。

1. 导航到&#x200B;**[!UICONTROL 预览]**&#x200B;窗口中的&#x200B;**[!UICONTROL 优化]**&#x200B;选项以访问其他自定义功能：

   * **[!UICONTROL 用作引用内容]**：将所选变量用作用于生成其他结果的引用内容。
   * **[!UICONTROL 重述]**：以不同的方式重述您的消息，以使您的写作保持新鲜，并吸引不同的受众。
   * **[!UICONTROL 使用更简单的语言]**：简化您的语言，确保更广大的受众能够清晰地访问这些内容。
   * **[!UICONTROL 翻译]**：简化您的语言，确保更广大的受众能够清晰地访问这些内容。

   您还可以更改文本的&#x200B;**[!UICONTROL 音调]**&#x200B;和&#x200B;**[!UICONTROL 通信策略]**。

   ![优化推送通知的选项](assets/push-genai-5.png){zoomable="yes"}

1. 打开&#x200B;**[!UICONTROL 品牌一致性]**&#x200B;选项卡，查看内容如何与[品牌指南](brands.md)保持一致。

1. 找到相应的内容后，请单击&#x200B;**[!UICONTROL Select]**。

1. 插入个性化字段，以根据用户档案数据自定义电子邮件内容。 然后，单击&#x200B;**[!UICONTROL 模拟内容]**&#x200B;按钮以控制渲染并检查测试用户档案的个性化设置。 [了解详情](../preview-test/preview-content.md)

在定义内容、受众和计划时，准备推送投放。 [了解详情](../monitor/prepare-send.md)

## 操作说明视频 {#video}

了解如何使用AI生成完整的电子邮件内容、文本和图像。

>[!VIDEO](https://video.tv.adobe.com/v/3505101?captions=chi_hans)