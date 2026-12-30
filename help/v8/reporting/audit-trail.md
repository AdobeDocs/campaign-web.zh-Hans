---
product: campaign
title: 审核记录
description: 了解如何使用Campaign审核记录监控实例
feature: Audit Trail, Monitoring, Workflows
exl-id: f4b4a33f-8250-4f4e-b2dc-129c56f9ea0f
TQID: 'https://experienceleague.adobe.com/J3c5k0g22amplf8KqJGCByig3OKIqSZ-Hk87ea8C7mM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '682'
ht-degree: 1%
---
# 审核记录 {#audit-trail}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Adobe Campaign Web用户界面中使用[!UICONTROL 审核跟踪]来查看记录的实体更改和修改历史记录，以便您能够查看执行每个操作的人员和时间。

>[!ENDSHADEBOX]

在Adobe Campaign Web用户界面中，**[!UICONTROL 审核跟踪]**&#x200B;功能可让用户完全了解对实例中的重要实体所做的所有修改，通常是对实例的顺利操作产生显着影响的修改。

>[!IMPORTANT]
>
>* Adobe Campaign Web用户界面不审核在用户权限、模板、个性化或营销活动中所做的更改。
>* 只有实例的管理员才能管理审核跟踪。

**[!UICONTROL 审核跟踪]**&#x200B;功能会持续实时记录在Adobe Campaign实例中发生的操作和事件的详细日志。 它提供了一种方便的方法来访问按时间顺序排列的数据记录，从而解决各种查询，例如工作流的状态、要修改它们的最新个人，或用户在实例中执行的活动。

+++ 了解有关审核记录可用实体的更多信息

* **Source架构审核跟踪**&#x200B;允许您在Campaign v8客户端控制台中监视活动以及最近对架构所做的修改。

  有关架构的详细信息，请参阅[Campaign v8文档](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/developer/shemas-forms/schemas)。

* **工作流审核跟踪**&#x200B;允许您跟踪活动以及对工作流所做的最新更改，包括其当前状态，例如：

  * 开始
  * 暂停
  * 停止
  * 重新启动
  * 清除，等于清除操作历史记录
  * 模拟，等于在模拟模式下启动操作
  * 唤醒，等同于立即执行待处理任务
  * 无条件停止

  有关工作流的详细信息，请参阅此[页面](../workflows/gs-workflows.md)。

* **选项审核记录**&#x200B;允许您监视活动以及最近对Campaign v8中的选项所做的修改。

  有关选项的更多信息，请参阅此[页面](https://experienceleague.adobe.com/zh-hans/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options)。

* **投放审核跟踪**&#x200B;允许您检查投放的活动和上次所做的修改。

  有关投放的详细信息，请参阅此[页面](../msg/gs-deliveries.md)。

* **外部帐户**&#x200B;允许您检查Campaign v8中对外部帐户所做的修改，这些修改由技术工作流或营销活动工作流等技术流程使用。

  有关外部帐户的更多信息，请参阅此[页面](../administration/external-account.md)。

* 通过&#x200B;**投放映射**，您可以监视活动以及最近对Campaign v8中的投放映射所做的修改。

  有关投放映射的详细信息，请参阅此[页面](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/audience/add-profiles/target-mappings)。

* **Web应用程序**&#x200B;允许您检查Campaign v8中对Web窗体所做的修改，这些修改用于创建具有输入和选择字段的页面，并且可能包含来自数据库的数据。

  有关Web应用程序的详细信息，请参阅此[页面](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/content/webapps)。

* **选件**&#x200B;允许您检查活动和对选件所做的最后修改。

  有关选件的详细信息，请参阅此[页面](../msg/offers.md)。

* **操作员**&#x200B;允许您监视活动以及最近在Campaign v8中对操作员进行的修改。

  有关运算符的详细信息，请参阅此[页面](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/offers/interaction-settings/interaction-operators)。

+++

## 访问审核记录 {#accessing-audit-trail}

要访问实例的&#x200B;**[!UICONTROL 审核跟踪]**，请执行以下操作：

1. 在&#x200B;**[!UICONTROL 管理]**&#x200B;菜单下，选择&#x200B;**[!UICONTROL 审核跟踪]**。

   ![显示“管理”菜单的屏幕截图，其中“审核跟踪”选项处于选中状态](assets/audit-trail-1.png)

1. 将打开&#x200B;**[!UICONTROL 审核跟踪]**&#x200B;窗口，其中包含实体列表。 Adobe Campaign Web用户界面审核工作流、选项、投放和架构的创建、编辑和删除操作。

   Select其中一个实体，用于了解有关上次修改的更多信息。

1. **[!UICONTROL 审核实体]**&#x200B;窗口提供有关所选实体的详细信息，例如：

   * **[!UICONTROL 类型]**：工作流、选项、投放或架构。
   * **[!UICONTROL 实体]**：活动的内部名称。
   * **[!UICONTROL 修改者]**：上次修改此实体的人员的用户名。
   * **[!UICONTROL 操作]**：对此实体执行的最后一个操作，可能是“已创建”、“已修改”或“已删除”。
   * **[!UICONTROL 修改日期]**：对此实体执行的上次操作的日期。

   代码块提供了有关实体中确切更改的内容的更多信息。

   ![显示审核实体窗口（包含有关修改的详细信息）的屏幕截图](assets/audit-trail-2.png)