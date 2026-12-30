---
title: 管理外部帐户
description: 了解如何配置外部帐户
exl-id: 99648377-112b-428a-8faf-5268d730f19a
TQID: 'https://experienceleague.adobe.com/ZkfG6g4YYAkefJI1Pi7xsdulm1zS1BFJdXBTS37x2T8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '249'
ht-degree: 4%
---
# Adobe解决方案集成外部帐户 {#integration-external-account}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何通过定义IMS连接设置、客户端凭据和组织详细信息来配置Adobe Experience Cloud外部帐户，以便您可以使用Adobe ID连接到Adobe Campaign控制台。

>[!ENDSHADEBOX]

根据您选择的Adobe解决方案集成外部帐户的类型，请按照以下步骤配置连接和帐户设置，以便与Adobe服务无缝集成。

## Adobe Experience Cloud

要使用Adobe ID连接到Adobe Campaign控制台，您必须配置Adobe Experience Cloud (MAC)外部帐户。

![显示Adobe Experience Cloud MAC外部帐户配置字段的屏幕截图。](assets/external-MAC.png)

要配置&#x200B;**[!UICONTROL Adobe Experience Cloud]**&#x200B;外部帐户，请填写以下字段：

* **[!UICONTROL IMS服务器]**

  IMS服务器的URL。 确保暂存实例和生产实例都指向同一个IMS生产端点。

* **[!UICONTROL IMS范围]**

  此处定义的范围必须是IMS设置的范围的子集。

* **[!UICONTROL IMS客户端标识符]**

  IMS客户端的ID。

* **[!UICONTROL IMS客户端密码]**

  IMS客户端密钥的凭据。

* **[!UICONTROL 回调服务器]**

  访问Adobe Campaign实例的URL。

* **[!UICONTROL IMS组织ID]**

  您组织的ID。 要查找您的组织ID，请参阅[此页面](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=zh-Hans){target=_blank}。

* **[!UICONTROL 关联掩码]**

  语法允许Enterprise Dashboard中的配置名称与Adobe Campaign中的组同步。

* **[!UICONTROL 服务器]**

  Adobe Experience Cloud实例的URL。

* **[!UICONTROL 租户]**

  您的Adobe Experience Cloud租户的名称。
