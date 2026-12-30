---
audience: end-user
product: campaign
title: 使用内容模板
description: 了解如何创建模板以重复使用Adobe Campaign电子邮件中的内容
feature: Templates
topic: Content Management
role: User
level: Beginner
exl-id: 23818080-d7c6-4829-8117-d6b359bd76dd
TQID: 'https://experienceleague.adobe.com/8zjQ-TTwlVzbVq-GJb7ffoYKzC88j1xkJCowan9l5QA'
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
  - id: baf8e746-117b-5e73-b179-0a83edc0295f
    internal-label: Templates
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1133'
ht-degree: 14%
---
# 使用内容模板 {#content-templates}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_menu"
>title="内容模板"
>abstract="为了加快并改进设计流程，您可以创建独立的电子邮件模板，从而轻松地在 Adobe Campaign 中重复使用自定义内容。 这些内容模板可以从头开始设计，根据内置或自定义模板设计，从现有内容创建，也可以导入到内容模板编辑器中。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何访问内容模板、从头开始或从现有电子邮件内容创建模板，以及修改、删除或复制模板，以便营销用户可以在自己的电子邮件中重复使用和修改您的设计。

>[!ENDSHADEBOX]

为了加快并改进设计过程，您可以创建独立的模板以轻松地在[!DNL Adobe Campaign]中重复使用自定义内容。 这些内容模板可以从头开始设计，基于内置或自定义模板，从现有内容创建，或在内容模板编辑器中导入。

此功能使面向内容的用户能够在独立的模板上工作，因此营销用户可以在自己的电子邮件促销活动中重复使用和调整这些模板。

>[!NOTE]
>
>当前仅支持&#x200B;**电子邮件**&#x200B;内容模板。

## 访问内容模板 {#access-templates}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_edition"
>title="编辑您的模板内容"
>abstract="单击&#x200B;**编辑内容**&#x200B;按钮可使用电子邮件 Designer 更新您的内容。"

要访问内容模板列表，请从左边栏浏览到&#x200B;**[!UICONTROL 内容管理]** > **[!UICONTROL 内容模板]**&#x200B;菜单。

![显示可用模板的内容模板列表仪表板](assets/content-template-list.png){zoomable="yes"}

此仪表板将所有可用的内容模板显示为列表。 您可以使用下拉列表对特定[文件夹](../get-started/permissions.md#folders)进行筛选，或者使用[查询建模器](../query/query-modeler-overview.md)添加规则。

![内容模板列出文件夹和规则的筛选器](assets/content-template-list-filters.png){zoomable="yes"}

从该列表中，您可以编辑、复制或删除现有内容模板。 使用上半部分的按钮可创建内容模板。

### 只读模式下的内容模板 {#template-readonly}

访问权限可应用于内容模板。

如果您没有特定内容模板的编辑权限，则该内容模板将以&#x200B;**只读模式**&#x200B;显示。 在这种情况下，**[!UICONTROL 编辑内容]**&#x200B;按钮将替换为&#x200B;**[!UICONTROL 查看内容]**&#x200B;按钮，从而允许您在不进行任何更改的情况下查看模板。

内容模板的![只读模式](assets/template-readonly.png){zoomable="yes"}

如下所示，所有功能图标都已停用，将交互限制为仅查看。

![内容模板的只读视图](assets/template-readonly-view.png){zoomable="yes"}

## 创建内容模板 {#create-content-templates}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_design"
>title="内容模板设计"
>abstract="设计电子邮件内容模板。"

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_selection"
>title="内容模板选择"
>abstract="选择您的电子邮件内容模板。"

通过[将现有电子邮件另存为模板](#save-as-template)或通过&#x200B;**创建内容模板**&#x200B;按钮[从电子邮件模板列表中创建内容模板，如下所述](#create-template-from-scratch)。

保存后，您可以在[!DNL Adobe Campaign]中构建任何[电子邮件](../email/create-email.md)时使用此模板。 [了解如何操作](use-email-templates.md)

>[!NOTE]
>
>* 对内容模板所做的更改不会传播到电子邮件。
>
>* 同样，在电子邮件中使用模板时，您对电子邮件内容所做的任何编辑都不会影响以前使用的内容模板。

### 创建新的内容模板 {#create-template-from-scratch}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_properties"
>title="定义模板属性"
>abstract="定义您的电子邮件内容模板属性，以便在需要时轻松检索。"

要从内容模板仪表板中创建新内容模板，请执行以下步骤：

1. 从&#x200B;**[!UICONTROL 内容管理]** > **[!UICONTROL 内容模板]**&#x200B;左边栏浏览到内容模板列表。

1. Select **[!UICONTROL 创建模板]**。

   ![在仪表板中创建内容模板按钮](assets/content-template-create.png){zoomable="yes"}

1. 输入模板标签和属性。 您可以选择要存储模板的文件夹。 默认情况下，内容模板存储在Adobe Campaign层次结构的专用文件夹中： **[!UICONTROL 资源管理器]** > **[!UICONTROL 资源]** > **[!UICONTROL 模板]** > **[!UICONTROL 内容模板]**。 在[此页面](../get-started/permissions.md#folders)中了解有关文件夹的更多信息

   标签和属性的![模板详细信息屏幕](assets/content-template-details.png){zoomable="yes"}

1. 单击&#x200B;**[!UICONTROL 创建]**，然后从不同的选项中选择您希望如何设计模板：

   * [通过Email Designer的界面从头开始设计内容](../email/create-email-content.md)。
   * [直接将原始HTML](../email/code-content.md)编码或复制粘贴到Email Designer中。
   * 从文件或 .zip 文件夹中[导入现有 HTML 内容](../email/existing-content.md)。
   * 使用内置或自定义模板列表中的现有内容。 [本节](use-email-templates.md)介绍了在电子邮件中使用内容模板的步骤。

   ![发送电子邮件给用于创建模板的Designer选项](assets/email_designer-templates.png){zoomable="yes"}

1. 此时将显示Designer电子邮件。 根据所选选项，根据需要编辑内容，就像对任何电子邮件执行编辑操作一样。 在[本节](../email/get-started-email-designer.md)中了解如何使用Email Designer。

   <!--You can test your content if needed. [Learn how](#test-template)-->

1. 模板准备就绪后，单击&#x200B;**[!UICONTROL 保存]**。

   如果需要，单击模板名称旁边的箭头以返回&#x200B;**[!UICONTROL 详细信息]**&#x200B;屏幕并编辑您的模板。

   ![保存并导航回详细信息屏幕](assets/content-template-save-back.png){zoomable="yes"}

模板在&#x200B;**[!UICONTROL 内容模板]**&#x200B;列表中可用。 [了解详情](#access-templates)

您现在可以使用此模板来构建新内容。 该模板在Email Designer的&#x200B;**[!UICONTROL 保存的模板]**&#x200B;选项卡中可用。 [了解如何操作](use-email-templates.md)

### 将电子邮件内容另存为模板 {#save-as-template}

在您[设计电子邮件](../email/create-email-content.md)后，您可以将此内容另存为模板以供将来重用。 保存的模板可供 Adobe Campaign 环境的所有用户使用。

要将电子邮件内容另存为模板，请执行以下步骤：

1. 在电子邮件设计器中，单击屏幕右上角的&#x200B;**[!UICONTROL 更多]**&#x200B;按钮。

1. 从下拉菜单中Select **[!UICONTROL 另存为内容模板]**。

   ![电子邮件设计器中的“另存为内容模板”选项](assets/email_designer-save-template.png){zoomable="yes"}

1. 输入此模板的名称，然后保存。

   ![输入已保存模板的名称](assets/email_designer-template-name.png){zoomable="yes"}

模板已保存并显示在&#x200B;**[!UICONTROL 内容模板]**&#x200B;列表中。 它会变成一个独立的内容模板，可以像该列表上的任何其他项目一样访问、编辑和删除该模板。 [了解详情](#access-manage-templates)

您现在可以使用此模板来构建新内容。 该模板在Email Designer的&#x200B;**[!UICONTROL 保存的模板]**&#x200B;选项卡中可用。 [了解如何操作](use-email-templates.md)

![已保存电子邮件Designer中的模板](assets/email_designer-saved-template.png){zoomable="yes"}

>[!NOTE]
>
>对该新模板所做的任何更改都不会传播到该模板所来自的电子邮件中。 同样，在该电子邮件中编辑原始内容时，不会修改新模板。

<!--

Test your content template {#test-template}

You can test the rendering of any email content template, whether created from scratch or from an email. To do so, follow the steps below.

1. Access the content template list.

1. Click **[!UICONTROL Edit content]** from the **[!UICONTROL Template properties]**.

1. Click **[!UICONTROL Simulate Content]** and select a test profile to check your email rendering. You can choose the desktop or mobile view.

1. You can send a proof to test your content and have it approved by some internal users before using it. To do so, click the **[!UICONTROL Send proof]** button and follow the steps described in .

-->

## 修改内容模板 {#modify-delete}

要更新现有内容模板，请执行以下步骤：

1. 从内容模板列表中，单击模板的标签以对其进行修改。

1. 单击&#x200B;**[!UICONTROL 编辑内容]**&#x200B;按钮可使用[向Designer发送电子邮件](../email/get-started-email-designer.md)更新您的内容。

![编辑内容模板选项](assets/content-template-edition.png){zoomable="yes"}

>[!NOTE]
>
>使用此内容模板时，对内容模板所做的更改不会传播到电子邮件。

## 删除内容模板 {#content-delete}

您可以通过两种方式删除内容模板：

* 从内容模板列表中，单击省略号按钮，然后选择&#x200B;**删除**。

  ![从功能板中删除内容模板](assets/content-template-list-delete.png){zoomable="yes"}

* 从内容模板本身中，单击&#x200B;**更多**&#x200B;按钮，然后选择&#x200B;**删除**。

>[!NOTE]
>
>删除内容模板不会影响使用此模板创建的投放。

## 复制内容模板 {#content-duplicate}

复制内容模板的方法有两种：

* 从内容模板列表中，单击省略号按钮，然后选择&#x200B;**复制**。

* 从内容模板本身中，单击&#x200B;**更多**&#x200B;按钮，然后选择&#x200B;**复制**。

在这两种情况下，确认复制以创建新内容模板。 新内容模板的标签为&#x200B;**副本`<label of the initial campaign>`**。 浏览到模板设置以更新此标签。