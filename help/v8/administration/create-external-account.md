---
title: 管理外部帐户
description: 了解如何配置外部帐户
exl-id: 52b4ec99-4f55-4e0b-8a54-b25058d97b02
TQID: 'https://experienceleague.adobe.com/YS9Wajit0WQlARuXk-6m0cTI87bUjAOfDIkRH-ahV7E'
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
source-wordcount: '248'
ht-degree: 4%
---
# 创建外部帐户 {#create-external-account}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何通过选择外部帐户的标签和类型、配置凭据和其他选项以及测试连接来创建外部帐户，以便在保存设置之前验证设置。

>[!ENDSHADEBOX]

要创建新的外部帐户，请执行以下步骤。 特定的配置设置取决于您创建的外部帐户类型。

1. 从左窗格菜单中选择&#x200B;**[!UICONTROL 管理]**&#x200B;下的&#x200B;**[!UICONTROL 外部帐户]**。

1. 单击&#x200B;**[!UICONTROL 创建外部帐户]**。

   ![屏幕截图显示了在Web用户界面中创建外部帐户的选项。](assets/external_account_create_1.png)

1. 输入您的&#x200B;**[!UICONTROL 标签]**&#x200B;并选择外部帐户&#x200B;**[!UICONTROL 类型]**。

   * [促销活动特定的类型](external-account.md)
   * [Adobe 解决方案集成](integration-external-account.md)
   * [传输数据](transfer-external-account.md)
   * [外部数据库](external-account-database.md)

   ![显示用于输入标签和选择外部帐户类型的字段的屏幕截图。](assets/external_account_create_2.png)

1. 单击&#x200B;**[!UICONTROL 创建]**。

1. 从&#x200B;**[!UICONTROL 其他选项]**&#x200B;下拉列表中，根据需要更改&#x200B;**[!UICONTROL 内部名称]**&#x200B;或&#x200B;**[!UICONTROL 文件夹]**&#x200B;路径。

   ![显示内部名称和文件夹路径配置的其他选项的屏幕截图。](assets/external_account_create_3.png)

1. 启用&#x200B;**[!UICONTROL 自动导出包]**&#x200B;选项，以自动导出由此外部帐户管理的数据。<!--Exported where??-->

   ![显示包中启用自动导出选项的屏幕截图。](assets/external_account_create_exported.png)

1. 在&#x200B;**[!UICONTROL 详细信息]**&#x200B;部分中，通过基于所选外部帐户类型指定凭据来配置对帐户的访问权限。 [了解详情](#bounce)

1. 单击&#x200B;**[!UICONTROL 测试连接]**&#x200B;以验证配置是否正确。

1. 从&#x200B;**[!UICONTROL 更多……]**&#x200B;菜单，复制或删除您的外部帐户。

   ![屏幕截图显示“更多”菜单，其中包含复制或删除外部帐户的选项。](assets/external_account_create_4.png)

1. 配置完成后，单击&#x200B;**[!UICONTROL 保存]**。
