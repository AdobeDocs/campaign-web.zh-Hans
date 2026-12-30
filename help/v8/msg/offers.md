---
audience: end-user
title: 在消息中添加优惠
description: 了解如何添加和发送优惠
exl-id: abc3c36d-d475-4474-b4fe-685cf23ff89d
TQID: 'https://experienceleague.adobe.com/aAihPctzpv-wOectPp1y1qntZBX9rH5MqT1e0OLD4uA'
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
source-wordcount: '842'
ht-degree: 22%
---
# 将产品建议添加到您的消息 {#offers-content}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何将优惠配置为建议并将其插入您的投放，以便您可以直接从Campaign Web UI向收件人展示相关优惠，而无需切换到客户端控制台。

>[!ENDSHADEBOX]

您可以直接从Campaign Web UI将选件添加到投放。 这些选件可从&#x200B;**选件**&#x200B;左侧菜单获得，通过该菜单可访问选件列表。

通过Campaign Web UI，您还可以直接创建和管理优惠环境、优惠空间和优惠，而无需切换到客户端控制台。 [了解详情](../offers/gs-offer-management.md)。

有关高级配置，请参阅[Campaign v8文档](https://experienceleague.adobe.com/docs/campaign/campaign-v8/offers/interaction.html?lang=zh-Hans){target="_blank"}。

通过投放发送优惠的步骤如下：

1. [配置要推荐的产品建议](#configure)
1. [将优惠插入投放](#insert)

## 配置要推荐的产品建议 {#configure}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_offers_settings"
>title="定义产品建议参数"
>abstract="通过定义产品建议空间（还可包括类别和主题）并指定要插入到投放中的产品建议的数量，从而配置应为收件人建议哪些产品建议。"

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_offers_advanced_settings"
>title="设置产品建议高级设置"
>abstract="可实现排除其没有足够多合格优惠的收件人，并选择在其中一项提议不存在时处理消息的方式。"

Adobe Campaign允许您通过在交互过程中向给定联系人建议一个或多个特定优惠来实时响应。 这些优惠可以是简单的通信消息、一个或多个产品上的特殊优惠或服务。

要选择要添加到投放的优惠，请执行以下步骤。

1. 单击投放内容版本屏幕中的&#x200B;**[!UICONTROL 设置选件]**&#x200B;按钮。

   ![在投放内容版本屏幕中显示选件设置按钮的屏幕截图](assets/offer-setup.png){zoomable="yes"}

1. 配置应向收件人推荐的产品建议。

   首先，选择与您的优惠环境匹配的&#x200B;**[!UICONTROL 优惠空间]**。 在此[部分](../offers/offer-space.md)中了解如何直接从Campaign Web UI创建优惠空间。

   ![显示优惠创建内容中的优惠空间选择的屏幕截图](assets/offer-create-content.png){zoomable="yes"}

1. 要细化引擎的产品建议选择，请选择已在其中对产品建议排序的特定&#x200B;**[!UICONTROL 产品建议类别]**。

   选择文件夹时，会自动包含所有子文件夹，并且无法将其删除。 请注意，[!DNL Campaign]接口不反映此行为。

   >[!NOTE]
   >
   >如果未指定类别，除非已选中&#x200B;**[!UICONTROL 产品建议主题]**，否则产品建议引擎将考虑环境中包含的所有产品建议。

1. （可选）输入主题以筛选类别。 主题是在类别中上游定义的关键字。 它们充当过滤器，通过在一组类别中选择优惠来优化要呈现的优惠数量。

1. 使用&#x200B;**[!UICONTROL 建议]**&#x200B;字段指定要插入到投放中的优惠数量。

1. 如有必要，可以选择&#x200B;**[!UICONTROL 排除不符合条件的收件人]**&#x200B;选项。

   通过此选项，您可以激活或取消激活对没有足够的合格优惠的收件人的排除：

   * 如果启用此选项，则将从投放中排除不具有足量建议的收件人。
   * 如果禁用该选项，则不排除这些收件人，但它们不能具有所请求的建议数量。

1. 如有必要，可以选择&#x200B;**[!UICONTROL 如果未选择任何产品建议，则隐藏所有内容]**&#x200B;选项。

   利用此选项，可选择在建议不存在时如何处理消息：

   * 如果启用了该选项，将不显示缺少的建议的表示形式，并且此建议的消息中不显示任何内容。
   * 如果禁用该选项，则消息本身在发送期间会被取消，收件人将无法再接收任何消息。

将优惠配置为在投放中建议后，可以将它们插入到投放内容中。

## 将优惠插入投放 {#insert}

可以使用[表达式编辑器](../personalization/gs-personalization.md#access)将选件添加到投放中。 可以将它们插入主题行或投放正文中。

>[!CAUTION]
>
>在将选件插入投放中之前，请确保已[配置要与该投放一起建议哪些选件](#configure)。

要使用表达式编辑器插入选件，请执行以下步骤。

1. 访问任何投放的主题行或内容。

1. 将光标放在要插入选件的位置，然后使用个性化图标打开表达式编辑器。

   ![显示用于打开表达式编辑器的个性化图标的屏幕截图](assets/offer-insert-perso-icon.png){zoomable="yes"}

1. Select **[!UICONTROL 建议]**&#x200B;菜单。 可用建议会显示在列表中。

   >[!NOTE]
   >
   >在为当前投放[设置选件](#configure)时定义建议数。

1. 使用可用的个性化字段、渲染函数或优惠属性定义每个建议。

   ![显示插入投放内容中的选件的屏幕截图](assets/offer-inserted.png){zoomable="yes"}

   >[!NOTE]
   >
   >可用建议的数目取决于引擎调用的配置方式，其顺序取决于优惠的优先级。 请参阅[Campaign v8 （客户端控制台）文档](https://experienceleague.adobe.com/docs/campaign/campaign-v8/offers/interaction-best-practices.html?lang=zh-Hans){target="_blank"}以了解详情。

1. 保存您的更改。

1. 完成内容、测试并发送投放。 [了解详情](gs-messages.md)。

现在，当收件人收到投放时，将会向该特定用户档案显示正确的优惠。