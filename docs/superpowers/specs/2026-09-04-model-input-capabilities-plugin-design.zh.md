# 模型输入能力插件设计

[English](2026-09-04-model-input-capabilities-plugin-design.md) | 中文

## 目标

将自定义 pi-ai 模型的输入能力编辑从内置模型表单提取为可独立安装的 Web 客户端插件。插件发布于 `meizhou0228/dsh-model-input-capabilities`，DSH 继续负责通用扩展位、模型元数据解析和附件准入。

## 范围

插件管理 provider directory 条目同时满足 `settingsNs: 'llm-pi-ai'` 和 `declared: true` 的全部手工声明 pi-ai 路由。插件不根据 provider id 或模型名推断图片支持。已安装 catalog 路由的能力继续由其适配器负责。

首个版本编辑文本与图片输入。DSH 对话必须支持文本。图片理解由每个模型独立选择。每次编辑都保留未知 modality 字符串，使较新的适配器可以增加能力而不必等待插件更新。

## 架构

插件在 `settings.models.provider-card` 下以 `entryKey: 'llm-pi-ai'` 注册一个 keyed contribution。Models 页面提供当前 provider directory 条目，该 contribution 仅为手工声明路由渲染。面板位于对应 Provider 卡片下方，不复制内置 Provider 编辑器，也不创建第二个 Settings 页面。

浏览器插件注入 `slots`、`locale`、`remote`、`settingsScope` 和 slot contribution 所需的 renderer 依赖。无行为的 Host 入口使该包符合标准 DSH 客户端插件加载方式。bundle patch 将该包插入 Web 客户端 roster，因此 profile 安装会同时激活 patch 层和浏览器实现。

## 数据与交互

紧凑面板按行列出模型 id，并显示“文本”和“图片理解”两列。有效行的文本能力处于选中锁定状态。图片理解可以编辑。修改保留在本地草稿中，用户选择“保存能力”后以一次原子模型数组更新写入。

面板读取 namespace mirror，并通过 `provider.settingsPath` 定位路由。模型级非空 `input` 列表优先；否则面板显示路由的有效 `defaultInput`。编辑会产生显式模型级列表：开启图片时写入 `text`、`image` 和未知 modality；关闭图片时写入 `text` 和未知 modality。

继承或存储的纯图片行将文本显示为未选中，并阻止保存。选择文本可以修复该行。设置只读、断线或不可用时禁止编辑。每次写入都带 namespace revision；发生冲突时保留草稿并提示用户重新加载，不覆盖较新的配置。

插件只声明元数据。若所选解析模型不含 `image`，Session 准入仍会拒绝图片附件；上游 provider 仍负责接受已声明的 modality。

## 包与分发

公开仓库根目录是名为 `dsh-model-input-capabilities` 的可安装包，其中包含 `package.json`、`cordis.patch.yml`、Host 与 Client 源码、已提交的 `lib` 构建产物、测试、中英文 README、MIT 许可证和 GitHub Actions。已提交产物允许 pnpm 安装带标签的 GitHub revision，而无需在 DSH profile 中现场编译。

首个发布目标是 `v0.1.0`。预期的 profile 命令是：

```sh
 dsh plugin --profile web add -w github:meizhou0228/dsh-model-input-capabilities#v0.1.0
```

发布流程必须对干净 profile 执行这条完整命令，插件 README 才能将其写为已验证。卸载通过已安装包名执行 `dsh plugin --profile web remove -w dsh-model-input-capabilities`。

## 核心提取

DSH 核心保留通用 provider-card slot 及其 owner props。内置 Models 编辑器移除文本和图片复选框、插件专用校验、locale 文案、样式与测试。现有模型字段和未知字段保留能力不变。

用户设置中已有的 `models[].input` 值保持不变，因此提取编辑器不会改变运行时模型能力。DSH README 与所属 Agent Note 将能力编辑指向扩展位，但不会把某个外部仓库作为必需的运行时组件。

核心提取在独立分支提交并推送到 `meizhou0228/deepseek-harness`。本工作不创建上游 Pull Request。

## 验证与发布

插件必须通过有效输入解析、未知 modality 保留、纯图片修复、兄弟模型隔离、只读状态和 revision 冲突处理的目标单元测试。发布前必须通过 TypeScript、lint、客户端本地化、bundle 和包检查。

本地路径 profile 安装必须在 `http://127.0.0.1:3080` 当前 `blokess` 卡片下显示紧凑面板。七个已配置别名必须显示文本与图片能力。切换往返必须只更新一个模型而不改变兄弟模型，随后将七个别名全部恢复为 `[text, image]`。

通过 `gpt-5.6-sol` 的真实图片请求必须通过 DSH 附件准入并获得基于图片的回复。浏览器 GIF 记录不含凭据的安装后行为。公开仓库与 `v0.1.0` release 宣布完成前，还必须对带标签的 GitHub revision 执行干净 profile 安装检查。

## 非目标

插件不探测上游端点、不根据名称推断能力、不编辑已安装 catalog 模型、不改变 provider 级默认值、不启用图片生成、不存储凭据，也不修改 DSH 附件校验。首个版本不提供批量启用或停用操作。
