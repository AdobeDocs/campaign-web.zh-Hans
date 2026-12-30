---
title: 品牌化
description: 了解可用于管理品牌策略的所有工具
audience: administration
context-tags: branding,overview;branding,main
role: Admin
level: Experienced
exl-id: f6438303-5ae8-47c6-8c34-8e586f4b6fe7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 15%
---
# 品牌策略入门 {#branding-gs}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何在Adobe Campaign中集中管理品牌标识，设置子域和投放模板，以及查看兼容性说明，以便在邮件中展示一致的品牌形象。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>此功能仅针对新实施按需提供。 要获得访问权限，请与 Adobe 代表联系。

每家公司都有定义视觉元素和技术细节的品牌准则。 Adobe Campaign可帮助您集中管理这些准则，以使您可在所执行的所有操作（从电子邮件中的徽标到营销活动中使用的URL和域）中为客户提供一致的品牌形象。

技术管理员可以直接从Web UI创建和管理多个品牌。 这允许您定义构成品牌标识的所有元素，包括徽标甚至电子邮件跟踪设置。 创建后，这些品牌可以轻松链接到您的投放。 [了解如何创建和配置品牌](branding-configure.md)。

您可以在Campaign中添加组织的新实体，或创建必须在其他子域下发送的新类型电子邮件。 要执行此操作，请按照以下步骤进行：

1. **配置新子域** — 对于Adobe要使用的任何新子域，第一步是对其进行配置。 您可以通过[Campaign控制面板](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/subdomains-branding.html?lang=zh-Hans)或联系您的Adobe技术联系人来执行此操作。 在此页面[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/ac-domain-name-setup)中了解有关子域配置的更多信息。

   >[!NOTE]
   >
   >所有管理员用户都可访问控制面板。 [此页面](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=zh-Hans#discover-control-panel)详细介绍了授予用户管理员访问权限的步骤。

1. **创建投放模板** — 新品牌可用后，最佳做法是至少创建一个引用此新品牌的新空白投放模板。 [了解详情](branding-assign.md)。

1. **检查可投放性准则** — 在开始使用新域之前，应与Adobe可投放性团队讨论该策略。 例如，如果应该创建新的关联以便在域之间拆分IP，和/或是否应定义升级计划，则这些规则将有助于定义最佳实践。

## 兼容性说明 {#compatibility-note}

新的集中式品牌推广模型与客户端控制台中以前使用的[旧版品牌](https://experienceleague.adobe.com/docs/campaign-classic/using/transactional-messaging/configure-transactional-messaging/additional-configurations.html?lang=zh-Hans#configuring-multibranding){target="_blank"}配置不兼容。

在旧式方法中，客户通过扩展extAccount表单并使用&#x200B;**品牌**&#x200B;选项卡实施品牌。

![显示品牌创建的屏幕截图。](assets/branding-legacy.png)

如果您的现有环境使用此旧版配置，则无法将其直接迁移到新的集中式品牌推广模型。 要采用新系统，必须全面重新实施品牌设置。