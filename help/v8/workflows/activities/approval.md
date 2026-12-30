---
audience: end-user
title: 审批工作流活动
description: 了解如何使用审批工作流活动
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '759'
ht-degree: 8%
---
# 审批 {#approval}

>[!CONTEXTUALHELP]
>id="acw_orchestration_approval"
>title="审批活动"
>abstract="**审批**&#x200B;活动需要操作员参与。 将任务分配给组或单个操作员，自定义通知标题和消息，并将可选答案定义为输出分支。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何遵循审批流程、分配操作员或组以及自定义通知消息，然后定义应答分支和可选过期时间，以便您的工作流可以对每个回复做出反应。

>[!ENDSHADEBOX]

**审批**&#x200B;工作流活动允许您向组或个人操作员分配任务，自定义通知电子邮件标题和消息，并将可能的答案（例如“是/否”）定义为输出分支。

每当工作流中的步骤在继续之前需要人工决策时（例如，在工作流继续之前获得预算、目标受众或内容的签发），请使用此活动。

## 审批流程的工作方式 {#process}

它要求至少有一名操作员参与。 此活动不会阻止工作流：其他任务可以在工作流等待回复时运行。

在等待答案时，活动在画布上显示为“挂起”。 被分派人使用通知消息中包含的链接进行响应。

以下是审批任务流程：

1. 创建工作流并配置&#x200B;**批准**&#x200B;活动。
1. 启动工作流。 当达到&#x200B;**审批**&#x200B;活动时，将为被分派人创建任务。
1. 被分派人接收通知消息，点击链接并选择答案。
1. 一旦被分派人回复，工作流就会继续通过与其答案匹配的过渡。

要配置此活动，请执行以下步骤：

1. 分配任务，[了解更多](#assignment)
1. 定义通知消息，[阅读更多](#message)
1. 定义可能的答案，[阅读更多](#answers)
1. （可选）定义过期，[了解更多](#expiration)

## 分配任务 {#assignment}

将任务分配给组或运算符是必需的：在这样做之前，系统会显示警告。

![显示批准活动](../assets/workflow-approval1.png){zoomable="yes"}的分配部分的屏幕截图

执行以下步骤：

1. 在&#x200B;**[!UICONTROL 任务类型]**&#x200B;字段中，选择任务是分配给&#x200B;**[!UICONTROL 组]**（默认）还是&#x200B;**[!UICONTROL 运算符]**。

1. 然后选择&#x200B;**[!UICONTROL 组]**（操作员）或&#x200B;**[!UICONTROL 操作员]**（单个操作员）。

1. 如果要在工作流继续之前让每个被分派人回复，请启用&#x200B;**[!UICONTROL 多次批准]**。 无论分配类型如何，此选项都可用。 禁用后，只要有一个被分配者回复，工作流就会继续，并且该回复是考虑的回复。

1. 单击&#x200B;**[!UICONTROL 高级参数]**&#x200B;以选择用于通知的投放模板。 默认情况下，会使用内置模板，但您可以选择任何其他投放模板。

   ![显示审批活动高级参数的屏幕截图](../assets/workflow-approval1bis.png){zoomable="yes"}

## 定义通知消息 {#message}

您现在可以定义发送给被分派人的通知消息。

![显示审批活动](../assets/workflow-approval2.png){zoomable="yes"}的消息部分的屏幕截图

执行以下步骤：

1. 定义发送给被分派人的通知的&#x200B;**[!UICONTROL 标题]**。

1. 定义发送给被分派人的通知的&#x200B;**[!UICONTROL 消息]**。

这两个字段都支持个性化：单击个性化图标可插入事件变量，例如已回复&#x200B;]**的**[!UICONTROL &#x200B;操作员以及可在工作流中的其他位置重复使用的&#x200B;**[!UICONTROL 响应]**。

![显示消息个性化的屏幕截图](../assets/workflow-approval2bis.png){zoomable="yes"}

## 定义可能的答案 {#answers}

该活动有两个默认答案，**[!UICONTROL 是]**&#x200B;和&#x200B;**[!UICONTROL 否]**。 每个答案对应于画布上的输出过渡。

![显示审批活动“答案”部分的屏幕截图](../assets/workflow-approval3.png){zoomable="yes"}

单击&#x200B;**[!UICONTROL 添加答案]**&#x200B;以定义其他选项。

当被分派人回答时，工作流会继续执行与其选择匹配的过渡。

## 定义到期 {#expiration}

最后，您可以为审批任务定义到期。 与应答一样，如果被分配人未在截止日期前回复，则过期会触发其自身的输出过渡。

![显示批准活动](../assets/workflow-approval4.png){zoomable="yes"}的“过期”部分的屏幕截图

1. 单击&#x200B;**[!UICONTROL 添加过期时间]**。

1. 为相应的输出转换定义&#x200B;**[!UICONTROL 标签]**。

1. 在&#x200B;**[!UICONTROL 过期类型]**&#x200B;下拉列表中，选择以下选项之一：

   * **[!UICONTROL 任务开始后的延迟]**：定义审批任务开始后的延迟。
   * **[!UICONTROL 在日期之后延迟]**：定义在特定日期之后等待的延迟。
   * **[!UICONTROL 在日期之前延迟]**：定义在特定日期之前等待的延迟。
   * 由脚本计算的&#x200B;**[!UICONTROL 过期时间]**：使用脚本计算过期时间。

1. 启用&#x200B;**[!UICONTROL 如果希望激活到期过渡而不结束审批任务，则不要终止任务]**，这样被分派人以后仍可以回复。

您可以为同一审批任务定义多个过期时间。

然后，您可以启动工作流。 一旦被分派人回复，工作流就会继续通过与其答案匹配的过渡。 [了解更多信息](#process)

## 相关主题 {#related}

* [关于工作流活动](about-activities.md)
* [设置和管理审批流程](../../campaigns/campaign-approvals.md)
