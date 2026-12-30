---
audience: end-user
title: 验证事务型消息
description: 了解如何在Campaign Web用户界面中验证事务型消息
exl-id: 4a24792f-b9f4-4224-b3a8-75f6969b64da
TQID: 'https://experienceleague.adobe.com/YWPUl-Uc62k2YII-60Thm6B2ZuXDMPNjVogjTWKyeTY'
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
source-wordcount: '328'
ht-degree: 1%
---
# 验证事务型消息

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用上下文示例模拟事务性消息内容并发送校样，以便在消息上线之前通过选定的渠道验证个性化并体验消息。

>[!ENDSHADEBOX]

在创建事务型消息期间或之后，您可能需要使用数据示例验证内容。

## 模拟内容 {#simulate-content}

按照以下步骤模拟消息的内容：

* 确保消息内容中的个性化路径与上下文示例匹配。 在以下示例中，要显示测试配置文件的名字，请使用路径&#x200B;*rtEvent.ctx.basicDetails.firstName*。

  您可以修改消息内容或上下文示例以使它们保持一致。

  ![显示邮件内容中个性化路径验证的屏幕截图](assets/validate-verification.png){zoomable="yes"}

* 单击&#x200B;**[!UICONTROL 模拟内容]**&#x200B;按钮，使用在上下文示例中输入的数据预览事务型消息。

  ![显示“模拟内容”按钮和预览功能的屏幕快照](assets/validate-simulate.png){zoomable="yes"}

  查看内容后，单击&#x200B;**[!UICONTROL 关闭]**&#x200B;按钮。

* 如果您对内容进行了任何更改，请确保单击&#x200B;**[!UICONTROL 重新发布]**&#x200B;按钮。

## 发送校样

要测试和体验通过所选渠道（如电子邮件、短信或推送通知）投放的事务型消息，请使用验证功能。

在[模拟内容窗口](#simulate-content)中，单击&#x200B;**[!UICONTROL 发送校样]**&#x200B;按钮。

![在模拟内容窗口中显示“发送校样”按钮的屏幕截图](assets/transactional-proof.png){zoomable="yes"}

在出现的新窗口中，输入电子邮件地址或电话号码，具体取决于您希望接收校样的渠道。 输入所需地址后，单击&#x200B;**[!UICONTROL 发送校样]**&#x200B;和&#x200B;**[!UICONTROL 确认]**&#x200B;按钮。 此操作发送事务型消息的示例，确保所有个性化、动态内容和格式正确显示，就像最终用户显示的一样。

![显示发送校样功能和确认过程的屏幕快照](assets/transactional-sendproof.png){zoomable="yes"}

此步骤对于在发布事务型消息之前识别任何潜在问题至关重要。