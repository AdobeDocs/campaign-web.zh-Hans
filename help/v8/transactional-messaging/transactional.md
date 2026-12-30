---
audience: end-user
title: 交易型消息传递
description: 关于使用Adobe Campaign Web进行事务性消息传递
exl-id: 90830dca-acff-4aa3-a88b-1005e349cf52
TQID: 'https://experienceleague.adobe.com/7PS3KXngsimgWdtbGMNbW6SR2XGB-hYYjkletiJR0nM'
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
source-wordcount: '294'
ht-degree: 11%
---
# 关于交易型消息传递 {#transactional-messaging}

>[!CONTEXTUALHELP]
>id="acw_transacmessages"
>title="交易型消息传递"
>abstract="交易型消息传递是 Adobe Campaign 中专门用于处理触发消息的模块。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用信息系统中的事件来触发个性化消息，以及在何处查找事务性消息列表、模板和执行历史记录，以便发送通知（如订单确认）。

>[!ENDSHADEBOX]

<!--
>[!CONTEXTUALHELP]
>id="acw_transacmessages_exclusionlogs"
>title="Transactional messaging exclusion logs"
>abstract="Transactional messaging exclusion logs" 
-->

事务性消息传递是 Adobe Campaign 中专门用于处理触发消息的模块。 这些消息是响应来自信息系统的事件自动生成的。 此类事件的常见示例包括单击按钮或链接、放弃购买、请求产品可用性警报、创建或修改帐户。

事务型消息用于发送：

* 重要通知，例如订单确认或密码重置，
* 对客户操作（如创建帐户或完成购买）的实时响应；
* 对客户互动至关重要的非促销内容。

事务性消息传递模块与您的信息系统无缝集成。 事件（如客户操作）将推送到Adobe Campaign，以发送相应的个性化消息。 这些消息可以通过各种渠道（如电子邮件、短信或推送通知）单独或批量发送。

您可以在&#x200B;**[!UICONTROL 触发的消息]**&#x200B;部分找到&#x200B;**[!UICONTROL 事务型消息]**&#x200B;模块。

![显示触发的消息及其状态的事务性消息传递接口](assets/transactional.png){zoomable="yes"}

**[!UICONTROL 事务型消息]**&#x200B;页面中有三个选项卡：

* **[!UICONTROL 浏览]**，其中列出了事务型消息的状态列表，
* **[!UICONTROL 模板]**，您可以在其中查找和创建事务性消息模板，
* **[!UICONTROL History]**，其中包含有关已执行的所有事务型消息的详细信息。

在本文档中了解如何：

* [在模板的帮助下创建事务性消息](create-transactional.md)，并了解所需的设置，
* [验证事务性消息的内容](validate-transactional.md)并模拟个性化，
* [监视事务性消息](monitor-transactional.md)。