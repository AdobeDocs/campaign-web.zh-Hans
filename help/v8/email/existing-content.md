---
audience: end-user
title: 导入电子邮件内容
description: 了解如何导入电子邮件内容
exl-id: ef9c8e6f-f422-404e-9ebb-a89d1bd45e7f
TQID: 'https://experienceleague.adobe.com/tBeOFkGoxZ-QYEt6dse2-1KSiE318onNSEtGTYzTCO8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 23%
---
# 导入电子邮件内容 {#existing-content}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_import_content"
>title="使用现有的电子邮件内容"
>abstract="通过电子邮件 Designer，可导入现有的 HTML 内容。 此内容可以是内含样式表的 HTML 文件，也可以是具有 HTML 文件、样式表 (.css) 和图像的 .zip 文件夹。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将HTML文件或ZIP包导入Email Designer，转换内容以进行编辑，并将生成的电子邮件另存为模板，以便您可以重复使用已拥有的HTML内容。

>[!ENDSHADEBOX]

您可以在电子邮件Designer中导入现有HTML内容。 相关的内容可以是：

* 一个带合并的样式表的 **HTML 文件**，
* 包含HTML文件、样式表(.css)和图像的&#x200B;**.zip文件夹**。

>[!NOTE]
>
>具体的 .zip 文件结构没有任何限制。 但是，引用必须是相对的，并且适合.zip文件夹的树结构。

>[!IMPORTANT]
>
>请勿在电子邮件内容中使用HTML `<base>`标记。 出于安全原因，此标记不受支持，并且可能会阻止您的内容在内容编辑器中加载。 请改用链接和外部资源的绝对URL。

➡️ [通过观看视频了解此功能](#video)

要导入包含HTML内容的文件，请执行以下步骤。

1. 在[电子邮件Designer](get-started-email-designer.md)主页上，选择&#x200B;**[!UICONTROL 导入HTML]**。

   ![显示“电子邮件HTML”主页中“导入Designer”选项的屏幕截图。](assets/html-import.png){zoomable="yes"}

1. 拖放包含HTML内容的HTML或.zip文件，然后单击&#x200B;**[!UICONTROL 导入]**。

1. 上传HTML内容后，您的内容将处于&#x200B;**[!UICONTROL 兼容模式]**。

   在此模式下，您可以将文本个性化、添加链接或将资源包含到内容中。

   ![在兼容模式下显示上传的HTML内容的屏幕截图。](assets/html-imported.png){zoomable="yes"}

1. 要利用Email Designer内容组件，请访问&#x200B;**[!UICONTROL HTML converter]**&#x200B;选项卡，然后单击&#x200B;**[!UICONTROL 转换]**。

   ![显示“HTML转换器”选项卡和“转换”按钮的屏幕截图。](assets/html-imported-2.png){zoomable="yes"}

   >[!NOTE]
   >
   >在HTML文件中使用`<table>`标记作为第一层可能会导致样式丢失，包括顶层标记中的背景和宽度设置。

1. 使用Email Designer功能，根据需要个性化导入的文件。 [了解详情](content-components.md)

## 操作说明视频 {#video}

了解如何通过上传HTML创建电子邮件、使其与电子邮件Designer兼容并将其转换为模板。

>[!VIDEO](https://video.tv.adobe.com/v/3447042/?captions=chi_hans&quality=12)