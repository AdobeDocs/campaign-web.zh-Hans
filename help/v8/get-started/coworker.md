---
title: Campaign Web中的同事
description: 了解什么是Adobe Co-worker，它如何与Adobe Campaign Web配合使用以及如何入门
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '444'
ht-degree: 1%
---
# Campaign Web中的同事 {#ai-features}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解什么是Adobe Co-worker、它如何与Adobe Campaign配合使用以及如何入门。 然后找出在哪里打开Co-worker，您可以要求它做什么，从哪个提示开始，以及哪些护栏让您掌握主动权。

>[!ENDSHADEBOX]

Adobe同事是Adobe的客户体验工作对话体验。 在Campaign Web中，您可以用日常语言描述所需的内容，然后由同事查找、构建、检查和报告真实的Campaign对象，如工作流、投放、报告和您的数据模型。 它会在更改任何内容之前要求您审批。

同事通过Campaign MCP服务器连接到您的Campaign实例，并始终使用您自己的Adobe登录和Campaign权限。

## 快速导航 {#quick-navigation}

使用这些分组链接跳转到所需的主题：

* **对话式人工智能和辅助进程：** [关于辅助进程](#about-cx-coworker)，[它的工作方式](#how-it-works)，[开始](#get-started)，[访问辅助进程](coworker-access.md)
* **技能：** [您可以做什么](coworker-what-you-can-do.md)，[建议的提示](coworker-what-you-can-do.md#suggested-prompts)，[示例：从想法到提供电子邮件](coworker-what-you-can-do.md#example)
* **控制与安全：** [内置护栏](coworker-guardrails.md#guardrails)，[当前作用域](coworker-guardrails.md#scope)
* **帮助：** [常见问题解答](coworker-guardrails.md#faq)

## 关于同事 {#about-cx-coworker}

同事是Adobe的对话式体验，可与您的业务应用程序集成，帮助您更高效地工作，并自动化整个Adobe应用程序中的客户体验和营销工作流。 您不必一次执行一个手动配置步骤，而是用自然语言描述业务目标，然后同事计划、执行和验证工作。

在同事文档中了解详情：

* [开始使用同事聊天](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/ui-guide){target="_blank"} — 如何访问和导航同事聊天，以及每个体验在何处可用。
* [同事聊天用例](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} — 所有Campaign技能、其背后的工具和示例提示。

## 工作原理 {#how-it-works}

Campaign MCP服务器将AI助手（例如同事）直接连接到您的Adobe Campaign实例。

1. 用日常语言提问或描述任务。
1. 同事将请求发送到Campaign MCP服务器，这会将它转换为安全的Campaign操作。
1. Campaign MCP服务器在Campaign实例上运行这些操作（工作流、投放、报告、数据模型），并将结果返回给同事。

所有内容都运行在您自己的实例上。 由于每项操作都是通过您的Adobe登录和自己的Campaign权限来执行的，因此您只能查看和执行Campaign中已允许查看和执行的操作。

## 快速入门 {#get-started}

1. **连接：**&#x200B;同事显示您可以访问的Campaign实例。
1. **浏览：**&#x200B;首先提出以下问题：什么正在运行，什么失败，它如何执行？
1. **生成：**&#x200B;草稿工作流和投放，并批准每个更改。
