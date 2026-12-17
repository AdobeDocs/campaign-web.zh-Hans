---
title: 护栏和常见问题解答
description: 了解在Adobe Campaign中使用Adobe Co-worker时可让您自行控制的防护、当前范围和常见问题
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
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
source-wordcount: '364'
ht-degree: 0%
---
# 护栏和常见问题解答 {#coworker-guardrails}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解同事如何让您掌握主动权，目前支持哪些内容，并获取常见问题的答案。

>[!ENDSHADEBOX]

## 内置护栏 {#guardrails}

同事的力量强大，而您随时掌握控制权。

* **您批准每个更改：**&#x200B;任何写入Campaign的内容都会首先要求您批准。
* **首先预览：**&#x200B;在真实内容之前显示草稿、模拟和数据库预览。
* **您的权限已应用：**&#x200B;您的Adobe登录和Campaign权限将决定允许的内容。
* **受保护的对象：**&#x200B;内置模板和工作流，以及正在运行的工作流，无法编辑。 只能编辑草稿投放和已停止的工作流。
* **没有意外发送：**&#x200B;同事可以准备投放，但不能发送或计划投放。 发送将保留在Campaign中。
* **安全编辑：**&#x200B;在您覆盖对象时保留备份，如果其他人同时更改了对象，则会拒绝编辑。
* **写入前验证：**&#x200B;在保存链接、引用、渠道和架构定义之前，会先检查这些链接、引用、渠道和架构定义。
* **数据最小化：**&#x200B;日志示例默认情况下是关闭的，因为日志文本可以引用客户数据。

## 当前范围 {#scope}

**今天支持**

* 电子邮件、短信、iOS推送和Android推送投放。
* 营销投放和模板。
* 您可以访问的任何Campaign实例。

**尚不受支持或设计支持**

* 发送和计划停留在Campaign中。
* 尚不支持直邮和社交渠道。
* 事务性（消息中心）消息即将推出。
* 查看AI生成的草稿：复杂过滤器可能需要在Campaign中进行最终调整。

## 常见问题解答 {#faq}

* **Co-worker支持哪些营销活动版本？**

  同事技能适用于Adobe Campaign v8。 不支持Campaign Classic v7和Campaign Standard。

* **同事能否发送投放？**

  没有。 同事可以创建并准备投放，以检查定位和个性化，但发送和计划仍保留在Campaign中。

* **同事可以在未经我批准的情况下更改我的数据吗？**

  没有。 写入Campaign的任何内容都会首先要求您审批，并且您的Campaign权限适用于每个操作。

* **在哪里可以找到Campaign技能和工具的完整列表？**

  查看[同事聊天用例：营销活动](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}。
