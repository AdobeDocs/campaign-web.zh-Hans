---
audience: end-user
title: 在电子邮件设计器中设计电子邮件
description: 了解如何从头开始设计电子邮件内容
exl-id: 23e71da3-434d-4619-a48a-334281592d85
TQID: 'https://experienceleague.adobe.com/z3yAopnbrS2h1jYhH1EgQYU89rNTDQBwjXiDK0YeiLU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '718'
ht-degree: 46%
---
# 从头开始设计电子邮件内容 {#create-email-content}

>[!CONTEXTUALHELP]
>id="ac_structure_components_email"
>title="添加结构"
>abstract="结构定义电子邮件的版面。 将&#x200B;**结构**&#x200B;组件拖放到画布中，开始设计您的电子邮件内容。"

>[!CONTEXTUALHELP]
>id="ac_structure_components_landing_page"
>title="添加结构"
>abstract="结构定义登陆页面的版面。 将&#x200B;**结构**&#x200B;组件拖放到画布中，开始设计您的登陆页面。"

>[!CONTEXTUALHELP]
>id="ac_structure_components_fragment"
>title="添加结构"
>abstract="结构定义内容片段的版面。 将&#x200B;**结构**&#x200B;组件拖放到画布中，开始设计您的片段内容。"

>[!CONTEXTUALHELP]
>id="ac_structure_components_template"
>title="添加结构"
>abstract="结构定义模板的版面。 将&#x200B;**结构**&#x200B;组件拖放到画布中，开始设计您的模板内容。"

>[!CONTEXTUALHELP]
>id="ac_edition_columns_email"
>title="定义电子邮件列"
>abstract="使用电子邮件 Designer，您可以通过定义列结构来轻松定义电子邮件的版面。"

>[!CONTEXTUALHELP]
>id="ac_edition_columns_landing_page"
>title="定义登陆页面列"
>abstract="使用电子邮件 Designer，您可以通过定义列结构来轻松定义登陆页面的版面。"

>[!CONTEXTUALHELP]
>id="ac_edition_columns_fragment"
>title="定义内容片段列"
>abstract="使用电子邮件 Designer，您可以通过定义列结构来轻松定义内容片段的版面。"

>[!CONTEXTUALHELP]
>id="ac_edition_columns_template"
>title="定义模板列"
>abstract="使用电子邮件 Designer，您可以通过定义列结构来轻松定义模板的版面。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Email Designer中使用拖放结构构建电子邮件布局、自定义其内容组件以及添加个性化字段，以便您能够从头开始设计电子邮件正文并预览结果。

>[!ENDSHADEBOX]

使用电子邮件设计器，您可以轻松定义电子邮件的结构。 通过执行简单的拖放操作来添加和移动结构元素，可在几秒钟内设计电子邮件的正文。

➡️ [通过观看视频了解此功能](#video)

要开始构建电子邮件内容，请执行以下步骤。

1. 从[电子邮件Designer](get-started-email-designer.md#start-authoring)主页中，选择&#x200B;**[!UICONTROL 从头开始设计]**&#x200B;选项。

   ![屏幕截图显示“从头开始设计”选项高亮显示的Email Designer主页。](assets/email_designer-from-scratch.png){zoomable="yes"}

1. 通过将&#x200B;**[!UICONTROL Structures]**&#x200B;拖放到画布中以定义电子邮件的布局，开始设计电子邮件内容。

   >[!NOTE]
   >
   >堆叠列并非与所有电子邮件程序都兼容。 在不受支持时，不会堆叠列。

1. 根据需要添加任意数量的&#x200B;**[!UICONTROL 结构]**，并在右侧的专用窗格中编辑其设置。

   ![在Email Designer中显示结构组件窗格的屏幕截图。](assets/email_designer_structure_components.png){zoomable="yes"}

1. Select **[!UICONTROL n:n列]**&#x200B;组件以定义您选择的列数（3到10之间）。 通过移动每列底部的箭头来定义每列的宽度。

   >[!NOTE]
   >
   >每个列的大小不能小于结构组件的总宽度的 10%。 不能删除非空列。

1. 从&#x200B;**[!UICONTROL 组件]**&#x200B;部分，根据需要将任意数量的元素拖放到一个或多个结构中。 [详细了解内容组件](content-components.md)

1. 使用右侧的&#x200B;**[!UICONTROL 设置]**&#x200B;或&#x200B;**[!UICONTROL 样式]**&#x200B;选项卡自定义每个组件。 例如，更改每个组件的文本样式、填充或边距。 [了解有关对齐方式和内边距的更多信息](alignment-and-padding.md)

   ![显示Email Designer中的样式自定义选项的屏幕截图。](assets/email_designer-styles.png){zoomable="yes"}

1. 插入个性化字段，以根据用户档案数据自定义电子邮件内容。 [详细了解内容个性化](../personalization/personalize.md)

1. 添加指向内容的链接。

   单击左窗格中的&#x200B;**[!UICONTROL 链接]**&#x200B;选项卡，以显示要跟踪的内容的所有URL。 修改其&#x200B;**[!UICONTROL 跟踪类型]**&#x200B;或&#x200B;**[!UICONTROL 标签]**，并根据需要添加&#x200B;**[!UICONTROL 类别]**。

   [了解有关链接和消息跟踪的更多信息](message-tracking.md)

   ![显示Email Designer中的“链接”选项卡的屏幕截图。](assets/email_designer-links.png){zoomable="yes"}

1. 如果需要，单击高级菜单中的&#x200B;**[!UICONTROL 切换到代码编辑器]**&#x200B;以进一步个性化电子邮件。 这允许您编辑电子邮件源代码，例如，添加跟踪或自定义HTML标记。 [详细了解代码编辑器](code-content.md)

   >[!CAUTION]
   >
   >切换到代码编辑器后，无法恢复到此电子邮件的可视设计器。

1. 在内容准备就绪后，单击&#x200B;**[!UICONTROL 模拟内容]**&#x200B;以检查电子邮件渲染。 选择桌面视图或移动设备视图。 [详细了解预览电子邮件](../preview-test/preview-test.md)

   ![显示Email Designer中模拟选项的屏幕截图。](assets/email_designer-simulate.png){zoomable="yes"}

1. 您还可以验证内容质量，以评估可读性、CTA有效性、主题行质量等。 [了解有关内容质量验证的更多信息](../content/brands-score.md#validate-quality)

1. 在电子邮件就绪后，单击&#x200B;**[!UICONTROL 保存]**。

## 操作说明视频 {#video}

了解如何在电子邮件设计器中导航。 了解如何从头开始构建和设计电子邮件、对电子邮件进行个性化和测试。

>[!VIDEO](https://video.tv.adobe.com/v/3453575/?captions=chi_hans&quality=12)