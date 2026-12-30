---
audience: end-user
title: 管理品牌
description: 了解如何创建和管理品牌指南
exl-id: d4d2c6bb-7fd0-49a0-9d73-356f4a24f021
TQID: 'https://experienceleague.adobe.com/MAYS264-CrLxRFoLLh8Ph0mujglOSxki7tX5iD2a8rM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
topic_v2:
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '577'
ht-degree: 2%
---
# 创建和管理品牌 {#brands}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何设置访问[!DNL Adobe Campaign Web]中的品牌所需的产品配置文件，手动或从文档创建准则，以及指定自动评估内容的默认品牌。

>[!ENDSHADEBOX]

品牌指南是一套全面的规则和标准，用于定义品牌的视觉和语言标识。 它们用作参考，以确保在所有营销和通信渠道中一致的品牌代表性。

在[!DNL Adobe Campaign Web]中，用户可以手动输入和组织品牌信息或上传品牌准则文档以进行自动数据提取。

## 访问品牌 {#generative-access}

要访问[!DNL Adobe Campaign Web]中的&#x200B;**[!UICONTROL 品牌]**&#x200B;菜单，必须向用户分配&#x200B;**[!UICONTROL 管理员（管理员）]**&#x200B;和&#x200B;**[!UICONTROL 品牌套件]**&#x200B;产品配置文件，才能创建和管理品牌。 要获得只读访问权限，用户需要[!UICONTROL AI助手]产品配置文件。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/campaign/campaign-v8/admin/permissions/manage-permissions)

+++ 了解如何分配与品牌相关的权限

1. 在[Admin Console](https://adminconsole.adobe.com/enterprise)主页中，访问您的促销活动产品。

   显示Campaign产品访问权限的![Admin Console主页](assets/brands_admin_1.png)

1. 基于要授予用户的权限级别Select **[!DNL Product profile]**。

   在Admin Console中选择![产品配置文件](assets/brands_admin_2.png)

1. 单击&#x200B;**[!DNL Add users]**&#x200B;以分配选定的产品配置文件。

   在Admin Console中![添加用户选项](assets/brands_admin_3.png)

1. 键入您的用户名、用户组或电子邮件地址。

1. 单击&#x200B;**保存**&#x200B;以应用更改。

已分配给此角色的用户会自动更新其权限。

+++

## 创建您的品牌 {#create-brand-kit}

要创建和管理您的品牌指南，请执行以下步骤。

用户可以手动输入详细信息或上传品牌指南文档以自动提取信息：

1. 在&#x200B;**[!UICONTROL 品牌]**&#x200B;菜单中，单击&#x200B;**[!UICONTROL 创建品牌]**。

   ![带有“创建品牌”选项的“品牌”菜单](assets/brands-1.png)

1. 为您的品牌输入&#x200B;**[!UICONTROL 名称]**。

1. 拖放或选择您的文件以上传品牌指南并自动提取相关的品牌信息。 单击&#x200B;**[!UICONTROL 创建品牌]**。

   信息提取过程现在开始。 请注意，它可能需要几分钟才能完成。

   ![用于品牌指南提取的文件上传](assets/brands-2.png)

1. 您的内容和可视化创建标准现在将自动填充。 浏览不同的选项卡以根据需要调整信息。 [了解详情](#personalize)

1. 从每个部分或类别的高级菜单中，您可以添加引用以自动提取相关品牌信息。

   要删除现有内容，请使用&#x200B;**[!UICONTROL 清除部分]**&#x200B;或&#x200B;**[!UICONTROL 清除类别]**&#x200B;选项。

   ![](assets/brands-15.png)

1. 配置完毕后，单击&#x200B;**[!UICONTROL 保存]**，然后单击&#x200B;**[!UICONTROL 发布]**，以使您的品牌指南在生成内容中可用。

1. 要对已发布的品牌进行修改，请单击&#x200B;**[!UICONTROL 编辑品牌]**。

   >[!NOTE]
   >
   >这会在编辑模式下创建一个临时副本，并在发布后替换实时版本。

   ![在“品牌”菜单中编辑品牌选项](assets/brands-8.png)

1. 在&#x200B;**[!UICONTROL Brands]**&#x200B;仪表板中，单击![](assets/do-not-localize/Smock_More_18_N.svg)图标打开高级菜单，以执行以下操作：

   * 查看品牌
   * 编辑
   * 标记为默认品牌
   * 复制
   * 发布
   * 取消发布
   * 删除

   品牌仪表板中的![高级菜单选项](assets/brands-6.png)

现在，可从“生成内容”菜单中的&#x200B;**[!UICONTROL 品牌]**&#x200B;下拉菜单访问您的品牌指南。 这使得AI能够生成符合您规范的内容和资产。 [了解有关生成内容的更多信息](../content/generative-gs.md)

您还可以使用品牌准则来评估内容质量和品牌一致性。 [了解有关内容质量验证的更多信息](brands-score.md#validate-quality)

![带有品牌下拉列表的AI助手菜单](assets/brands_6.png)

### 设置默认品牌 {#default-brand}

您可以在创建促销活动期间指定在生成内容并计算一致性分数时自动应用的默认品牌。

要设置默认品牌，请转到您的&#x200B;**[!UICONTROL 品牌]**&#x200B;仪表板。 通过单击![](assets/do-not-localize/Smock_More_18_N.svg)图标打开高级菜单，然后选择&#x200B;**[!UICONTROL 标记为默认品牌]**。

品牌仪表板中的![高级菜单选项](assets/brands-6.png)

