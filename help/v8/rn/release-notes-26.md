---
title: Campaign v8 Web 用户界面早期发行说明
description: 2026 Campaign Web 用户界面发布
exl-id: 40735c57-94ae-4646-8c3d-68197569fbd4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2286'
ht-degree: 98%
---
# 2026 年发行说明 {#2026-release}

>[!BEGINSHADEBOX]

**在此页面上：**&#x200B;了解如何使用2026 Adobe Campaign Web用户界面更新，从审批工作流活动、打开跟踪控件和专用项目列表视图开始，以便从每个版本受益。

>[!ENDSHADEBOX]

本页列出了 **2026 年版本**&#x200B;的所有变更和改进。 最新发行说明可在[此页面](release-notes.md)查看。

## 2026 年 8 月版本 {#26-8-release}

_2026 年 8 月 18 日_

### 新增功能 {#26-8-features}

<table>
<thead>
<tr>
<th><strong>审批工作流活动</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p><strong>审批</strong>工作流活动（此前仅在客户端控制台中提供）现已在 Campaign Web 用户界面中提供。 将任务分配给组或单个操作员，自定义通知标题和消息，并将可能的答案（例如“是/否”）定义为输出分支。</p>
<p>有关更多信息，请参阅<a href="../workflows/activities/approval.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

### 改进 {#26-8-improvements}

* **打开跟踪**：您现在可以直接从 Campaign Web 用户界面启用或禁用打开跟踪。 这有助于您遵守数据保护法规。 [了解更多信息](../advanced-settings/delivery-settings.md#tracking-tab)
* **项目列表视图**：现在，项目会在专用视图中列出，与营销活动、投放和工作流的展示方式类似。 您可以浏览现有项目并直接从此视图创建新项目。 [了解更多信息](../administration/plans-programs.md#create-program)
* **自定义架构配置**：在&#x200B;**操作数据**&#x200B;部分中，您现在可以禁止对自定义架构的记录执行&#x200B;**复制**&#x200B;操作。 [了解更多信息](../administration/schemas-action-data.md#action-data)
* **自定义过滤器**：在架构编辑器中，您现在可以使用新的&#x200B;**链接设置**&#x200B;对话框限制链接类型自定义过滤器的选取器中可用的值。 [了解更多信息](../administration/schemas-custom-filters.md#settings)
* **架构验证**：您现在可以使用新的&#x200B;**检查**&#x200B;按钮，直接从架构编辑器验证架构的结构。 [了解更多信息](../administration/schemas-create-publish.md#create-new)
* **文件夹安全性**：现在，文件夹上可执行的操作统一受操作员的权限管控，与客户端控制台的行为保持一致。 [了解详情](../get-started/work-with-folders.md#about-folders)。
  <!--* **Workflow and delivery templates (only msf???)**: When creating a new workflow or delivery, you must now explicitly select a template. A default template is no longer applied automatically.-->

## 2026 年 7 月版本 {#26-7-release}

_2026 年 7 月 28 日_

### 新增功能 {#26-7-features}

<table>
<thead>
<tr>
<th><strong>产品建议管理</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>您现在可以直接从 Campaign Web 用户界面端到端管理产品建议。 配置产品建议环境和产品建议空间，构建产品建议目录和类别，创建具有资格规则和优先级权重的产品建议，并批准和部署它们以供在投放中使用。 高级配置在客户端控制台中仍然可用。</p>
<p>有关更多信息，请参阅<a href="../offers/gs-offer-management.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>品牌配置</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>现在，技术管理员可以直接从 Campaign Web 用户界面创建和配置品牌，而无需使用客户端控制台。 所有品牌设置（包括身份标识、子域和协议、电子邮件标题参数以及 URL 跟踪参数）现在均可在 Web UI 中使用。</p>
<p>有关更多信息，请参阅<a href="../administration/branding/branding-configure.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>电子邮件设计器中的公共资源</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>将图像添加到电子邮件时，您现在可以选择<strong>公共资源</strong>。 这允许您选择在 Adobe Campaign 实例上已可用的图像，例如之前在电子邮件设计器中导入的文件或从客户端控制台上传的公共资源。</p>
<p>有关更多信息，请参阅<a href="../email/content-components.md#image">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>数据加载 (RDBMS) 工作流活动</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p><strong>数据加载 (RDBMS)</strong> 活动现在可在 Campaign Web 用户界面中使用。 使用此活动可将数据直接从一个外部关系数据库加载到您的工作流中。 提取的数据将在整个工作流中可用，可用于目标选择、数据扩充或进一步的数据处理。</p>
<p>有关更多信息，请参阅<a href="../workflows/activities/data-loading-rdbms.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>动态 JavaScript 页面</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>动态 JavaScript 页面 (JSSP) 可用于构建服务器端页面，当通过 URL 访问时生成动态内容，例如自定义 API、导出功能或 Web 应用程序逻辑。 您现在可以直接从 Campaign Web 用户界面创建、修改、复制和删除这些页面。</p>
<p>有关更多信息，请参阅<a href="../administration/dynamic-javascript-pages.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

### 改进 {#26-7-improvements}

* 已对&#x200B;**自定义架构配置**&#x200B;进行以下改进：
  * 新的&#x200B;**操作数据**&#x200B;部分允许您限制自定义架构记录上的可用操作，而无论各个文件夹上配置的安全规则如何。 [了解更多信息](../administration/schemas-action-data.md)
  * **自定义过滤器**&#x200B;已添加到&#x200B;**库存列表配置**&#x200B;部分。 它们允许您选择哪些属性在列表视图的过滤器窗格中显示为快速访问字段。 [了解更多信息](../administration/schemas-custom-filters.md)

* **工作流**&#x200B;已进行以下改进：
  * 现在，删除工作流活动会更加灵活：当活动具有后续活动时，您可以选择删除所有后续活动、仅删除选定活动，或者在删除活动的同时将后续活动保留在新分支中。 [了解更多信息](../workflows/orchestrate-activities.md#delete-activity)
  * 您现在可以断开两个工作流活动之间的过渡，而无需删除其中任一活动。 例如，您可以借此重新组织工作流图，将一组想要保留的活动暂时搁置在一旁，而无需删除它们再重新创建。 [了解更多信息](../workflows/orchestrate-activities.md#disconnect-transition)
  * 现在，水平滚动条和垂直滚动条会显示在工作流画布周围，您可以通过直接拖动到要查看的区域来导航大型工作流。 [了解更多信息](../workflows/orchestrate-activities.md)
  * 现在，在保存或启动/重新启动工作流时，如果自您打开工作流后其他用户在 Web UI 或客户端控制台中修改了该工作流，则会显示警告。 您可以选择覆盖其他更改，重新加载工作流以获取最新版本，或者取消。

* **发件人电子邮件地址**：您现在可以使用 **NmsDelivery_senderAddressMask** 选项，将投放的&#x200B;**发件人电子邮件**&#x200B;字段限制到预定义的地址列表。 [了解更多信息](../administration/options.md#restrict-sender-address)
* **登录错误消息**&#x200B;已得到改进：当登录尝试失败时，Web UI 现在会针对几种情况（例如，当用户未被分配安全区域或其 IP 地址受限制时）显示更具体的错误消息。

## 2026 年 6 月版本 {#26-6-release}

_2026 年 6 月 16 日_

### 改进 {#26-6-improvements}

<!--
* Technical administrators can now create and configure brands directly from the Campaign Web User Interface, without using the Client Console. All brand settings, including identity, subdmain and protocols, email header parameters and URL tracking parameters, are now available in the Web UI. <!-- [Learn more](../administration/branding/branding-configure.md)
-->

* 您现在可以从任何列表界面（包括跟踪日志）导出数据。 找到您的列表，然后只需点击导出按钮即可。 导出包括当前加载的行，并会根据屏幕上显示的列以及任何正在进行的搜索或过滤器进行调整。 [了解详情](../get-started/list-filters.md)

* **重复数据删除**&#x200B;和&#x200B;**终止**&#x200B;工作流活动现在支持多个入站过渡。 当有多个入站过渡可用时，请使用该活动中的&#x200B;**设置连接**&#x200B;部分
属性，用于选择要连接的过渡。 请参阅以下页面了解更多信息：[重复数据删除](../workflows/activities/deduplication.md)、[终止](../workflows/activities/end.md)

* 高级参数现已显示在&#x200B;**扩充数据**&#x200B;部分，该部分在&#x200B;**构建受众**（查询类型）和&#x200B;**扩充**&#x200B;工作流活动中。 这些参数可让您对扩充数据的构建方式进行精细调整，包括分组、重复数据删除、主键处理以及入站事件数据。 [了解详情](../workflows/activities/enrichment.md)

<!--
* Delivery templates now allow you to define a time zone in the Schedule settings.
-->

## 2026 年 4 月版本 {#26-4-release}

_2026 年 4 月 29 日_

### 改进 {#26-4-improvement}

**扩充数据**&#x200B;部分现已在&#x200B;**构建受众**&#x200B;工作流活动（查询类型）中提供。 您可以直接在 Campaign Web 用户界面中查看、添加、编辑和移除&#x200B;**附加数据**。 与&#x200B;**扩充**&#x200B;活动一样，您可以添加单个扩充属性、收藏集链接和表达式。

[了解详情](../workflows/activities/build-audience.md)

## 2026 年 3 月版本 {#26-3-release}

2026 年 _3_ 月 24 日_

### 新增功能 {#26-3-features}

<table>
<thead>
<tr>
<th><strong>架构创作（GA）</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>“架构创作”功能现已面向所有客户正式发布（GA）。 此功能允许您直接通过 Campaign Web 用户界面创建和管理架构。 您可以创建新表、扩展现有架构以及创建自定义表单。 您可以定义自定义数据结构，以满足您的特定业务需求，而无需访问客户端控制台。</p>
<p>有关更多信息，请参阅<a href="../administration/schemas.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>电子邮件设计器中的主题（LA）</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>主题通过允许您定义符合品牌指南的可重复使用主题样式，从而提升了电子邮件的编写体验。 现在，您可以在片段中使用主题变量，从而确保所有电子邮件模板的样式保持一致。 该功能通过预定义模块，将标题、描述、图片和链接等内容元素提取出来，同时确保品牌一致性，让您更高效地构建电子邮件。</p>
<p>注释：此功能目前仅面向部分组织开放（限量发布版），将在未来版本中逐步向全球推广。</p>
<p>有关更多信息，请参阅<a href="../email/apply-email-themes.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>自定义 Firefly 模型与第三方图像生成模型的集成</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>启用标准和自定义 Firefly 模型以及经过批准的第三方图像模型的无缝集成，从而在生成图像时提供更大的灵活性、控制力以及品牌一致性。</p>
<p>根据您的需求选择合适的模型：</p>
<ul><li> <strong>Adobe 模型</strong>（基于 Firefly Image Model 4），无需额外设置即可即时生成图像</li><li> <strong>合作伙伴模型</strong>（基于 Gemini 2.5 Flash），专为特定功能而设计</li><li><strong>自定义模型</strong>（基于您自有资产训练的特定品牌模型），可生成完全符合您的品牌形象、风格和视觉指南的内容。</li></ul>
<p>有关更多信息，请参阅<a href="../content/generative-models.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>自动投放活动</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p><strong>自动投放</strong>工作流活动现已可在工作流调色盘中使用。 您可以用它来创建或执行投放操作（准备、发送验证、准备和启动等） 直接在您的工作流中。 选择在工作流外部创建的现有投放，以便在每次运行时重复使用；或者在每次执行该活动时，根据模板创建新的投放。</p>
<p><img src="assets/do-not-localize/workflow-automated-delivery.gif"/></p>
<p>有关更多信息，请参阅<a href="../workflows/activities/automated-delivery.md">详细文档。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>多个工作流分支和连接活动</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>

<p>现在支持<strong>多个分支</strong>。 不使用<strong>分叉</strong>，而是单击工具栏上的<strong>添加分支</strong>。 <strong>AND-join</strong> 活动也已得到改进。 它现在是一个通用的 <strong>Join</strong> 活动，允许您在 AND 和 OR 连接选项之间选择。</p>
<p><img src="assets/do-not-localize/workflow-branches-join.gif"/></p>
<p>有关更多信息，请参阅<a href="../workflows/orchestrate-activities.md#toolbar">编排活动</a>和<a href="../workflows/activities/join.md">连接</a>文档页面。</p>
</td>
</tr>
</tbody>
</table>

### 改进 {#26-3-improvements}

* 已添加&#x200B;**开始**&#x200B;工作流活动，以提升与客户端控制台的兼容性。 此活动为可选项，不会默认添加到新的工作流中。 不过，它会自动添加到现有工作流中。
  [了解详情](../workflows/activities/about-activities.md#flow-control)
* 投放&#x200B;**计划**&#x200B;设置中的时区选择字段已移动至&#x200B;**联系日期**&#x200B;字段下方。 [了解详情](../msg/create-deliveries.md#gs-schedule)

## 2026 年 2 月版本 {#26-2-release}

_2026 年 2 月 17 日_

### 新增功能 {#26-2-features}

<!--
table>
<thead>
<tr>
<th><strong>Delivery scheduling compute process</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>You can now use a delivery scheduling compute process similar to the one available in Adobe Campaign Standard. This feature allows you to calculate sending dates based on recipient timezones, enabling you to send communications at the optimal time for each recipient. This is particularly useful for organizations operating across multiple timezones, as it allows you to target regions with different timezones using a single delivery configuration.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<!--
table>
<thead>
<tr>
<th><strong>Themes in the Email Designer (Beta)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Themes provide an improved authoring experience for emails by allowing you to define reusable theme styles that fit your brand guidelines. You can now use theme variables in fragments, ensuring consistent styling across your email templates. This feature enables you to build emails faster with predefined modules that abstract content elements such as titles, descriptions, images, and links, while maintaining brand consistency.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<table>
<thead>
<tr>
<th><strong>营销活动库存的时间线视图</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>营销活动库存现新增了“时间线”视图，可让您直观地查看并管理营销活动随时间的变化：在列表视图和时间线视图之间切换，按周、月或天浏览，点击“今天”按钮跳转至当前日期，并在右侧面板中查看营销活动详细信息（状态、工作流、投放）。该视图支持与列表视图相同的过滤器和搜索功能。</p>
<p>有关更多信息，请参阅<a href="../campaigns/manage-campaigns.md#timeline">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>架构创作（LA）</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>您现在可以直接从 Campaign Web 用户界面创建和管理架构。 此功能允许您创建新表、扩展现有架构以及创建自定义表单。 您可以定义自定义数据结构，以满足您的特定业务需求，而无需访问客户端控制台。</p>
<p>注释：此功能目前仅面向部分组织开放（限量发布版），将在未来版本中逐步向全球推广。</p>
<p>有关更多信息，请参阅<a href="../administration/schemas.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<!--

### Improvement {#26-2-improvements}

* Brand guidelines now include a Colors section that defines standards for your brand's color system, ensuring consistent use of primary, secondary, accent, and neutral colors across all experiences. 
[Learn more](../content/brands-personalize.md)
-->

## 2026 年 1 月版本 {#26-1-release}

_2026 年 1 月 27 日_

### 新增功能 {#26-1-features}

<table>
<thead>
<tr>
<th><strong>多语言投放功能（GA）</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>“多语言投放”功能现已面向所有客户正式发布（GA）。 此功能允许您在 Adobe Campaign Web 用户界面中发送多种语言的消息。 您可以选择投放的默认语言，以及可用于发送投放的其他语言。 您还可以使用您选择的语言预览这些投放内容。 
<p>有关更多信息，请参阅<a href="../msg/multilingual.md">详细文档</a>。</p>
<p>多语言推送已进行以下改进：</p>
<ul>
<li>现在，您可以通过上传包含多语言内容的 CSV 文件，快速填充所有语言变体。 <a href="../msg/multilingual.md#csv-upload">了解更多信息</a>
</li>
<li>现已支持富媒体推送。</li>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>事务性消息中的轮廓扩充（GA）</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>事务性消息中的轮廓扩充功能现已向所有客户开放（GA）。 除电子邮件外，现在还支持短信和推送。 此功能允许您通过将 Adobe Campaign 数据库字段与消息内容关联，来个性化事务性消息。 您可以选择目标映射、扩充列和协调键，以确保准确、实时的个性化，同时保持性能阈值。</p>
<p>有关更多信息，请参阅<a href="../transactional-messaging/profile-enrichment.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Adobe Experience Manager 实时副本和语言副本</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>借助 Adobe Experience Manager 内容集成，您在 Campaign 中构建投放时，可直接访问在 Adobe Experience Manager 中创建的所有语言副本和实时副本。 您可以实时刷新内容，以获取最新的 Adobe Experience Manager 版本。 此集成消除了 Adobe Experience Manager 与 Campaign 之间的手动内容同步，从而简化了您的多语言营销活动工作流。</p>
<p>有关更多信息，请参阅<a href="../integrations/aem-multilingual.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>内容试验 - A/B 测试</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>在 Adobe Campaign Web 中进行内容试验，您可以定义多个 A/B 测试投放变体，从而衡量哪一种对目标受众的效果最佳。 您可以变化投放内容、主题或发件人，以测试不同的版本，确定哪个变体能产生最佳结果。 您可以对电子邮件的各种元素（如主题行、发件人姓名和电子邮件正文内容）进行 A/B 测试。</p>
<p>有关更多信息，请参阅<a href="../email/ab-testing.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>连续投放活动</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>持续投放允许您向现有投放添加新的收件人。 此类投放无需每次都创建新投放，更适用于按需发送的小规模提醒或通知，可提升效率。 一次持续投放会创建一个投放实例。 所有投放日志（broadLog）和跟踪日志均指向此次投放，从而简化了监控和报告。</p>
<p>有关更多信息，请参阅<a href="../workflows/activities/continuous-delivery.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>活动审批管理</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>审批流程有助于协调各方利益相关者，并在投放前确保质量控制。 当您的组织需要不同团队进行验证时，请使用审批功能，例如市场经理审阅内容，或数据分析师验证目标受众。</p>
<p>有关更多信息，请参阅<a href="../campaigns/campaign-approvals.md">详细文档</a>。</p>
</td>
</tr>
</tbody>
</table>

### 改进 {#26-1-improvements}

* 动态报告现已支持推送和短信。 [了解详情](../reporting/dynamic-reporting/get-started-reporting.md)
* 预定义过滤器：新增的“共享过滤器”选项可让您将预定义过滤器提供给组织中的其他用户。 [了解详情](../get-started/predefined-filters.md#share-filter)
* 在 Adobe Experience Manager 中创建的个性化字段（例如姓名、电子邮件、日期和地址）现已包含在内容模板中，并可供使用。
* 内容质量评估现可独立于品牌指南，对可读性、连贯性和有效性问题进行检查，从而识别出表述不清、语气不一致或结构缺失等问题。 [了解详情](../content/brands-score.md)
