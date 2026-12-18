---
audience: end-user
title: 建立和管理审批流程
description: 了解如何在Campaign Web中管理营销活动的批准
feature: Approvals, Campaigns
exl-id: 8140f904-ec0a-44e1-981f-0e050d3c9cdb
TQID: 'https://experienceleague.adobe.com/Gpk7fY-VSFdgvgJo2STGjJ8-mHBkVZnp8cD-bFZrWpU'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1001'
ht-degree: 11%
---
# 管理审批流程 {#campaign-approvals}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn2"
>title="其他审批类型"
>abstract="除了内容和目标审批之外，您现在还可以要求 Campaign 投放通过预算审批和启动审批。"
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=zh-hans" text="请参阅发行说明"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何配置审批设置、提交内容或目标以供审批、批准或拒绝提交以及跟踪其状态，以便在发送营销活动投放之前确保质量控制。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>批准仅适用于在营销策划内创建的营销活动和投放。

审批流程有助于协调各方利益相关者，并在投放前确保质量控制。 当您的组织需要不同团队进行验证时，请使用审批功能，例如市场经理审阅内容，或数据分析师验证目标受众。

启用审批后，您必须提交内容或目标以供审批。 指定的审阅人会收到请求验证的电子邮件通知，并可直接从Web UI界面批准或拒绝。 在获得所有必需的批准之前，无法发送投放。 您可以启用：

* **内容审批**：验证邮件内容、设计和个性化。 您可以在内容批准之前添加编辑步骤（由指定的操作员处理），并在内容获得内部批准后添加外部查看者的批准步骤。
* **目标审批**：验证受众和定位条件
* **预算审批**：验证投放预算
* **投放开始**：限制谁可以开始向特定审阅者发送投放
* **投放确认**：发送前需要最终确认

## 配置审批设置 {#configure-approvals}

审批设置继承自活动模板，并且可以为各个活动修改。 在营销策划内创建的投放的设置中也提供了相同的&#x200B;**[!UICONTROL 审批]**&#x200B;部分，允许您仅覆盖该投放的营销策划级别配置。

按照以下步骤在营销活动级别配置批准设置：

1. 从&#x200B;**[!UICONTROL 营销活动]**&#x200B;菜单打开您的营销活动或营销活动模板，或创建一个新模板。

1. 单击营销活动仪表板右上角的&#x200B;**[!UICONTROL 设置]**&#x200B;按钮。

1. 在&#x200B;**[!UICONTROL 审批]**&#x200B;部分中，配置以下选项：

   ![显示活动审批设置的屏幕截图](assets/approvals1.png){zoomable="yes"}

   >[!NOTE]
   >
   > 如果决定启用批准选项，请单击&#x200B;**[!UICONTROL 审阅者]**&#x200B;字段中的文件夹图标以选择操作员或操作员组。

1. 配置&#x200B;**[!UICONTROL 内容审批]**：启用时，必须在发送之前审批投放内容。 启用此选项后，将显示两个字段：

   * **[!UICONTROL 分配内容编辑]**：在内容批准之前添加编辑步骤。 指定操作员（如网站管理员）会收到通知来编辑内容，然后可以批准内容。
   * **[!UICONTROL 外部内容审批]**：为外部审核者添加一个审批步骤，例如合作伙伴或供应商，在内容获得内部审批后，该审核者会验证投放的呈现（例如品牌一致性）。

1. 定义&#x200B;**[!UICONTROL 目标审批]**：启用时，必须审批投放目标受众。

1. 设置&#x200B;**[!UICONTROL 预算审批]**：启用时，必须审批投放预算。 此选项要求已为营销策划分配预算，当前需从客户端控制台完成分配。

1. 设置&#x200B;**[!UICONTROL 投放开始]**：将投放开始限制为特定操作员或操作员组。 如果未经授权的操作员尝试发送投放，他们会看到一个错误，指示他们无权执行此操作。

1. 设置&#x200B;**[!UICONTROL 发送前确认投放]**：要求在发送前进行最终手动确认，即使所有其他审批都已完成。

>[!NOTE]
>
>* 如果未指定审核者，则活动所有者将被分配为审核者。
>* 审阅人需要具有相应的权限才能批准投放。 只有查看者列表中标识的用户才能批准。

## 提交等待审批 {#submit-approval}

创建投放后，请按照以下步骤提交内容和目标以供审批。

>[!NOTE]
>
>无论投放是直接在营销活动中还是通过营销活动工作流创建的，均适用批准。

1. 在投放仪表板中，单击&#x200B;**[!UICONTROL 提交内容]**&#x200B;按钮。 指定的审阅人可以批准或拒绝。 请参阅此[部分](#approve-reject)。

   ![显示“提交内容”按钮的屏幕截图](assets/approvals2.png){zoomable="yes"}

   投放仪表板的&#x200B;**[!UICONTROL 属性]**&#x200B;部分中的审批状态更改为待处理。 请参阅此[部分](#track-approvals)。

1. 内容获得批准后，单击&#x200B;**[!UICONTROL 准备]**&#x200B;按钮以准备投放目标。 系统准备受众和定位标准。

1. 单击&#x200B;**[!UICONTROL 提交目标]**&#x200B;按钮。 然后，指定的审阅人可批准或拒绝。 请参阅此[部分](#approve-reject)。

   ![显示“提交目标”按钮的屏幕截图](assets/approvals5.png){zoomable="yes"}

   审批状态更改为待定。 请参阅此[部分](#track-approvals)。

1. 如果已启用预算审批，请按照相同原则提交预算以供审批。 指定的审阅人可以批准或拒绝。 请参阅此[部分](#approve-reject)。

1. 一旦目标和（如果适用）预算获得批准，准备工作将恢复并可发送投放。

>[!NOTE]
>如果批准被拒绝，则投放责任人必须根据审阅人的反馈对内容或目标进行所有必要的更改，然后重新提交以供批准。

## 批准或拒绝 {#approve-reject}

指定的审阅人可以批准或拒绝内容、目标和预算提交。 请参阅此[部分](#submit-approval)。

>[!NOTE]
>对于要发送的电子邮件通知，必须在实例中配置查看者的地址。

1. 当您收到通知电子邮件时，请直接从Web UI界面打开需要审批的投放。

1. 查看内容或目标信息。

1. 单击&#x200B;**[!UICONTROL 批准内容]**、**[!UICONTROL 批准目标]**&#x200B;或&#x200B;**[!UICONTROL 批准预算]**&#x200B;按钮。

   ![在投放仪表板中显示“批准内容”按钮的屏幕截图](assets/approvals3.png){zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 批准]**&#x200B;或&#x200B;**[!UICONTROL 拒绝]**。

1. （可选）添加&#x200B;**[!UICONTROL 评论]**&#x200B;以解释您的决定。

   ![屏幕截图显示审批对话框，其中包含审批、拒绝按钮和评论字段](assets/approvals4.png){zoomable="yes"}

1. 确认您的决定。 审批状态会在投放仪表板中立即更新。 请参阅此[部分](#track-approvals)。

## 跟踪审批状态 {#track-approvals}

审批状态显示在投放仪表板的&#x200B;**[!UICONTROL 属性]**&#x200B;部分中。 状态显示正在等待哪些审批及其当前状态：

![显示审批状态的屏幕快照](assets/approvals5.png){zoomable="yes"}

* **[!UICONTROL 正在编辑]**：尚未提交内容或目标以供审批
* **[!UICONTROL 未决批准]**：内容或目标正在等待审阅
* **[!UICONTROL 已批准]**：内容或目标已由审阅人批准
* **[!UICONTROL 已拒绝]**：审阅者已拒绝内容或目标

审批部分实时显示所有启用的审批和更新，因为审核者验证或拒绝每个步骤。

## 相关主题 {#related}

* [创建营销活动](create-campaigns.md)
* [管理活动](manage-campaigns.md)
