---
audience: end-user
title: 使用重复数据删除工作流活动
description: 了解如何使用重复数据删除工作流活动
exl-id: 8efdc140-6cae-430d-b585-ff581993ff60
TQID: 'https://experienceleague.adobe.com/gpvGRMzvpKR3yi3yUiUe9NJPt-FR2FO-qzbhFsBd6ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '869'
ht-degree: 34%
---
# 重复数据删除 {#deduplication}

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_fields"
>title="用于识别重复项的字段"
>abstract="在&#x200B;**用于识别重复项的字段**&#x200B;部分中，单击&#x200B;**添加属性**&#x200B;按钮以指定相同值允许重复项被标识的字段，如电子邮件地址、名字、姓氏等。 字段的顺序指定了首先处理哪些。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication"
>title="重复数据删除活动"
>abstract="**“重复数据删除”**&#x200B;活动用于删除入站活动结果中的重复项。 该活动通常在目标选择活动之后、使用目标数据的活动之前使用。 当存在多个入站过渡时，请使用&#x200B;**“设置加入”**&#x200B;部分来选择要连接到该活动的过渡。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_sets"
>title="要连接的集合"
>abstract="选中您希望作为&#x200B;**重复数据删除**&#x200B;活动入站过渡进行连接的上游活动。 随后，所选活动将连接到&#x200B;**重复数据删除**&#x200B;活动。 仅当有多个可连接到该活动的入站过渡时，才会显示此部分。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_complement"
>title="生成补集"
>abstract="可使用剩余群体（已排除的重复项）生成额外的出站过渡。 为此，请打开&#x200B;**生成补集**&#x200B;选项。"

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_settings"
>title="重复数据删除设置"
>abstract="要删除传入数据中的重复项，请在以下字段中定义重复数据删除方法。 默认情况下，只会保留一条记录。 根据表达式或属性选择重复数据删除模式。 默认情况下，要排除重复项的记录是随机选择的。"

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何通过重复数据删除从集客群体中删除重复记录，配置如何识别和保留重复项，并将排除的配置文件保留在可重复使用的受众中，如示例所示。

>[!ENDSHADEBOX]

**重复数据删除**&#x200B;活动是&#x200B;**定位**&#x200B;活动。 此活动会删除集客活动结果中的重复项，如收件人列表中重复的用户档案。 **重复数据删除**&#x200B;活动通常用在定向活动之后、使用定向数据的活动之前。

活动支持多个集客过渡。 当有多个集客过渡可用时，请使用活动属性中的&#x200B;**要联接的集**&#x200B;部分，选择要连接到该活动的过渡。 然后，所选过渡将链接到工作流画布中的&#x200B;**重复数据删除**。

## 配置重复数据删除活动 {#deduplication-configuration}

按照以下步骤配置&#x200B;**重复数据删除**&#x200B;活动：

![工作流去重配置进程](../assets/workflow-deduplication.png)

1. 向工作流添加&#x200B;**重复数据删除**&#x200B;活动。

1. 在&#x200B;**设置为加入**&#x200B;部分中，检查您希望作为&#x200B;**重复数据删除**&#x200B;活动的集客过渡连接的先前活动。 然后，所选活动将链接到工作流画布中的&#x200B;**重复数据删除**。 使用&#x200B;**主集**&#x200B;字段定义引用集客过渡。 来自其他集的记录与主集匹配以标识重复项。

   >[!NOTE]
   >
   >仅当有多个集客过渡可用时，才会显示此部分。

1. 在&#x200B;**用于识别重复项的字段**&#x200B;部分中，单击&#x200B;**添加属性**&#x200B;按钮以指定相同值允许重复项被标识的字段，如电子邮件地址、名字、姓氏等 字段的顺序指定了首先处理哪些。 [了解如何选择属性并将其添加到收藏夹](../../get-started/attributes.md)。

1. 在&#x200B;**重复数据删除设置**&#x200B;部分中，选择要保留的唯一&#x200B;**重复项数**。 此字段的默认值为 1。 值0保留所有重复项。

   例如，如果记录A和B被视为记录Y的重复项，而记录C被视为记录Z的重复项：

   * 如果字段的值为 1：只保留 Y 和 Z 记录。
   * 如果字段的值为 0：保留所有记录。
   * 如果字段的值为2：保留记录C和Z，并保留A、B和Y中的两个记录，具体情况取决于所选的重复数据删除方法。

1. Select要使用的&#x200B;**重复数据删除方法**：

   * **[!UICONTROL 随机选择]**：随机选择要保留的重复项记录。
   * **[!UICONTROL 使用表达式]**：保留指定表达式具有最小值或最大值的记录。 输入&#x200B;**[!UICONTROL 表达式]**，然后选择&#x200B;**[!UICONTROL 排序]**&#x200B;顺序： **[!UICONTROL 升序（最小值优先）]**&#x200B;或&#x200B;**[!UICONTROL 降序（最大值优先）]**。
   * **[!UICONTROL 非空值]**：保留表达式不为空的记录。
   * **[!UICONTROL 遵循值列表]**：通过匹配特性或表达式的一个或多个值来定义记录优先级。 单击&#x200B;**[!UICONTROL 添加属性]**&#x200B;以添加属性。 对于每个属性：

     * 在&#x200B;**[!UICONTROL 属性]**&#x200B;字段中，选择属性或创建表达式。
     * 单击&#x200B;**[!UICONTROL 添加值]**&#x200B;以生成要优先处理的排序值列表。
     * 使用&#x200B;**[!UICONTROL 为其他值排序]**&#x200B;下拉列表选择如何为不在列表中的值排序，例如&#x200B;**[!UICONTROL 无差异（随机）]**。

     定义了多个属性时，将第一个属性用作主要排序标准，并且以下属性按顺序用作中断符。

1. 选中&#x200B;**生成补码**&#x200B;选项以利用剩余群体。 补充包含所有重复项。 然后，将向活动添加其他过渡。

## 示例 {#deduplication-example}

在以下示例中，使用重复数据删除活动，在发送投放之前从目标中排除重复项。 识别的重复用户档案将添加到专用受众，如有必要，可以重复使用。 选择&#x200B;**电子邮件**&#x200B;地址以标识重复项。 保留1个条目并选择&#x200B;**随机**&#x200B;重复数据删除方法。

![工作流中的重复数据删除活动示例](../assets/workflow-deduplication-example.png)