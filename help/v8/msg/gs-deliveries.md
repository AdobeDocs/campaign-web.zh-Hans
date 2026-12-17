---
product: campaign
title: 访问传递
description: 了解如何在Campaign Web中访问和管理投放
feature: Email, Push, SMS, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3afff35c-c15f-46f8-b791-9bad5e38ea44
TQID: 'https://experienceleague.adobe.com/P9OIAwfErA7-JDq-nlxKBelTAR0vn8QVVcghdIxyth4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f4a1136890e690d81132a520fa2cbd957109a225
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 36%
---
# 访问传递 {#work-with-deliveries}

>[!CONTEXTUALHELP]
>id="acw_deliveries_list"
>title="投放"
>abstract="投放是在电子邮件、短信或推送通知等特定渠道上发送给受众的通信。 在此屏幕上，您可以编辑、复制和删除现有投放。 您还可以查看已完成的投放的报表。 单击&#x200B;**创建投放**&#x200B;按钮以添加新投放。"

## 访问传递 {#access}

>[!CONTEXTUALHELP]
>id="acw_deliveries_additional_target"
>title="其他目标"
>abstract="这些规则只能在客户端控制台中进行更改。"

可从左侧导航栏的&#x200B;**[!UICONTROL 投放]**&#x200B;菜单访问投放。 此列表中将显示从客户端控制台或Web用户界面创建的所有投放。 在此屏幕中，您可以监控所有现有投放、复制或删除它们或创建新投放。

![界面中显示的投放列表](assets/deliveries-list.png)

要打开投放，请在列表中单击其名称。 投放将打开，允许您执行各种操作，例如编辑其参数、检查其执行或使用专用报告监控其性能。

![传递详细信息屏幕，显示参数和报告](assets/delivery-details.png)

如果打开在客户端控制台中创建的投放，则可能会为受众显示两个新部分。 这些参数只能在控制台中修改。

* **[!UICONTROL 其他目标]**：表示已为此投放配置了多个目标。

* **[!UICONTROL 其他验证目标]**：表示已为此投放中的验证目标定义了动态条件。

![有关其他目标配置的警告消息](assets/target-warning-audience.png){zoomable="yes"}

## 复制投放 {#delivery-duplicate}

您可以从投放列表或投放仪表板创建现有投放的副本。

要从投放列表中复制投放，请执行以下步骤：

1. 单击右侧位于要复制的投放名称旁边的三点按钮。
1. 选择&#x200B;**[!UICONTROL 复制]**。
1. 确认复制。 新的投放仪表板将在中心屏幕中打开。

要从仪表板复制投放，请执行以下步骤：

1. 打开投放并单击屏幕顶部的&#x200B;**[!UICONTROL ...更多]**&#x200B;按钮。
1. 选择&#x200B;**[!UICONTROL 复制]**。
1. 确认复制。 新投放将替换中央屏幕中的当前投放。

## 删除投放 {#delivery-delete}

投放会从投放列表中删除，无论是从左边栏中的主投放条目还是从营销活动的投放列表中删除。

要从投放列表中删除投放，请执行以下步骤：

1. 单击要删除的投放名称旁边的右侧的三个圆点按钮。
1. 选择 **[!UICONTROL Delete]**。
1. 确认删除。

![从投放列表界面删除投放](assets/delete-delivery-from-list.png)

所有投放都在这些列表中可用，但无法从中删除在工作流中创建的投放。 要删除在工作流上下文中创建的投放，请从工作流中删除该投放活动。

要从工作流中删除投放，请执行以下步骤：

1. Select投放活动。
1. 单击右侧面板上的&#x200B;**[!UICONTROL 删除]**&#x200B;图标。
1. 确认删除。 如果投放具有子节点，则选择同时删除或保留这些子节点。

![在工作流中删除投放活动](assets/delete-delivery-from-wf.png)