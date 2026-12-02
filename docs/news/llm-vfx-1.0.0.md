---
layout: doc
title: LLM VFX v1.0.0 — 一份 JSON 生成 Niagara System，附带 LLM VFX Studio 图形界面
date: 2026-12-02
tag: Plugin
summary: |
  LLM VFX 的首个 v1.0.0 发布候选：一份 `.llmvfx` JSON 生成真正的 `UNiagaraSystem`，
  也能把已有系统反向导回 JSON。模块清单靠引擎反射自动发现，三段式 preflight
  （定义校验 → 模块依赖检查并自动修复 → 编译后收集 Niagara VM 诊断）在写盘之前
  拦住错误，编译保存闸门拒绝落盘「图与 VM 不同步」的资产。新增 LLM VFX Studio 面板，
  关卡编辑器主工具栏一个按钮直达。UE 5.5 / 5.6 / 5.7 / 5.8 的 Win64 Development
  BuildPlugin -rocket 四版全部通过，插件 0 error / 0 warning。
emoji: 🎆
slug: llm-vfx-1.0.0
---

# LLM VFX v1.0.0

> 🎆 **首个 v1.0.0 发布候选。** 用一份 JSON 写特效：发射器、模块、渲染器、对外参数
> 全写在 `.llmvfx` 里，插件编译成真正的 `UNiagaraSystem`；也能把引擎里的系统导回 JSON
> 做 diff。配套 **LLM VFX Studio** 图形面板，关卡编辑器主工具栏一个按钮直达。
> 引擎兼容：5.5 / 5.6 / 5.7 / 5.8。

## ✨ 核心能力

- **单 JSON 生成 / 导出 Niagara** —— `.llmvfx` 定义 → `UNiagaraSystem` 资产；
  `vfx export` 反向把资产序列化回 JSON，双向可 diff、可版本控制。
- **9 条 JSON 进 / JSON 出的子命令** —— `generate`、`export`、`param`、`get`、
  `list-params`、`inspect`、`compile`、`coverage`、`preset`。
- **反射式模块发现** —— 引擎注册的每一个 Niagara 模块都被自动发现，不维护任何硬编码
  白名单；引擎升版新增模块时开箱即用。`vfx coverage` 可查模块覆盖图
  （`totalRegistered` / `byCategory` / `missing` / `unused` / `fallbackOnly`）。
- **三段式 preflight** ——
  1. **第一段 · 定义校验**：生成前只读定义，报错带可执行建议，不写盘。
  2. **第二段 · 模块依赖检查**：按发射器检查模块依赖，给出自动修复动作。
  3. **第三段 · 编译后诊断**：强制编译之后收集 Niagara VM 的编译错误；有错就拒绝落盘。
- **编译保存闸门** —— Niagara 资产存着同一份行为的两种表示：图（栈里看到的）与编译后
  的 VM（真正跑的）。插件只在两者一致时才写盘；不一致时资产保持 dirty 并如实上报，
  而不是写出一个 VM 还在跑旧行为的包（例如一次性 burst 却因为 VM 仍走 `Infinite`
  分支而永远循环）。
- **Doctor 健康检查** —— `vfx inspect <asset> --doctor` 以问题数给系统（或整个内容
  目录）打分，数据来自资产本身而不是猜测。
- **只读运行时探针** —— `vfx inspect <asset> --runtime` 探测绑定到该系统的 PIE 实例：
  执行状态、存活粒子数、实时的 age / lifetime 区间。只读，不改资产。

## 🖥️ LLM VFX Studio（新增图形界面）

一个 Slate 面板，注册成 Nomad 标签页，可以停在编辑器布局的任何位置。**两个入口打开
的是同一个标签页**：

- `Window` → `LLM VFX`（关卡编辑器主菜单）；
- 关卡编辑器**主工具栏**上的 `LLM VFX` 按钮。

左侧是 **NIAGARA SYSTEMS**：搜索框按资产名 / 包路径 / 对象路径过滤（大小写不敏感），
单击选中、双击在资产编辑器里打开，`Refresh` 从 Asset Registry 重读。选中之后可用：
`Open`（打开资产）、`Load JSON`（把系统序列化进 JSON 编辑器）、`Export`（导出成
`.llmvfx` 文件）、`Sync to CB`（在内容浏览器里定位并选中该资产 —— 只定位，不回写）。

右侧是 **JSON DEFINITION**：`Import .llmvfx`（读文件进编辑器，**不生成**任何东西）、
`Validate JSON`（查 JSON 语法 + `.llmvfx` schema，并报出发射器 / 模块 / 渲染器
数量）、`Format JSON`（按 `Pretty Print` 开关重排版）、`Generate Niagara`（显式生成
到目标路径）。按钮下方是**目标预览行**，显示这一次会写到哪个包路径 —— 它在 JSON 文本
提交、载入、校验或生成时刷新，不是每敲一个键就重算。底栏是 `Output Path`（默认
`/Game/VFX/Generated`）、`Pretty Print` 开关与 `Export Module Schema`。日志面板按级别
配色（错误红、警告琥珀），可 `Clear`。

**覆盖要确认**：目标路径上已有同名资产时，面板先弹 **Yes / No** 确认才覆盖 ——
绝不静默覆盖。

## 🎯 CustomHLSL 与可选的 Python 预览

- **CustomHLSL 模块** —— 模块类型写 `CustomHLSL`，`code` 字段里放 HLSL 源码，插件
  直接建 `UNiagaraNodeCustomHlsl` 节点；`Particles.*` 命名空间属性是受支持的自定义
  HLSL 语法。preflight 会拦下 VectorVM 未实现的 `smoothstep`，并给出等价的线性 /
  Hermite 写法。示例见 `Examples/FireworkHLSL.llmvfx`。
- **可选的 `vfx_preview` Python ability** —— 需要装 LLMEasyShell 才能用；一次调用做完
  PIE 生成 / 查状态 / 销毁（`setup` / `spawn` / `state` / `destroy`）。宿主侧的
  `capture_vfx_preview.py` / `verify_vfx_preview.py` / `vfx_pixel_diff.py` 需要 Pillow
  与 NumPy —— 这两个包是可选的，缺失会明确报出来，**绝不自动安装**。面板本身不渲染
  效果，也不会自己启动 PIE。

## 🧪 验证

**四个引擎版本的整包构建** —— UE 5.5 / 5.6 / 5.7 / 5.8，Win64 Development，
`BuildPlugin -rocket`，四版全部 **PASS，插件 0 error / 0 warning**（整轮 8 分 58 秒，
每个引擎版本各留一份编译日志）。

**6 条新增的 GUI / 工具栏 / 路径测试全部通过** ——

| 测试 | 覆盖 |
|------|------|
| `LLMVFX.Editor.Panel.GuiAcceptance` | 打开面板，逐项检查布局与控件（`Open` / `Load JSON` / `Export` / `Sync to CB` / `Import .llmvfx` / `Validate JSON` / `Format JSON` / `Generate Niagara` / `Export Module Schema` / `Pretty Print` / 输出路径框），确认这些确实是真 Slate 控件而非贴图，并确认工具栏按钮能真的拉起面板 |
| `LLMVFX.Editor.Panel.SmokeGenerate` | 用真实 Slate 输入往面板的 JSON 编辑器里打字、点 `Validate JSON`、改输出路径、点 `Generate Niagara`，落盘出资产、注册进 Asset Registry，跑完清理干净 |
| `LLMVFX.Editor.Toolbar.Registration` | 查活的 `UToolMenus` 注册表：按钮挂在 `LevelEditor.LevelEditorToolBar.User` 的 `LLMVFX` 段、标签是 `LLM VFX`、图标刷子能在编辑器样式里解析、按下去能打开面板标签页 |
| `LLMVFX.Unit.Panel.OutputPathNormalization` | 输出路径归一（补前导斜杠、反斜杠转斜杠、去尾斜杠） |
| `LLMVFX.Unit.Panel.TargetPathValid` | 合法目标路径解析 |
| `LLMVFX.Unit.Panel.TargetPathRejectsInvalidInput` | 非法目标路径被拒 |

引擎日志里这 6 条全部是 `Test Completed. Result={Success}`。冒烟测试真的写出了
`/Game/VFX/Generated/NS_LLMVFXGuiSmoke`，跑完已删除 —— 工程里没留下残留资产。

## 💥 破坏性变更

**无。** 这是首个发布候选，没有需要迁移的旧接口。

## ⚠️ 已知问题

诚实列出仍未闭环的部分：

- **插件测试套件里既有 13 条红测试尚未修复**，本次发布没有一并收口。
- **`LLMVFX.LLMVFXPreflightRuleEngine.BuiltinRules` 在空数组上下文下仍会越界崩溃**：
  该用例把 `ModuleUnknownPropertyCount` 置为 1 却没填 `ModuleUnknownKeys`，规则引擎
  拼建议文案时直接取 `ModuleUnknownKeys[0]`，空数组越界。修复未做。
- **Fab 条目尚未提交**：本次发布**没有**上架 Fab；Fab listing、每个引擎版本的 zip
  托管、以及独立示例工程的托管链接都还在 pending。
- **Mac / Linux 只是声明支持，本机没有构建**：本次只在本机构建了 Win64。`.uplugin`
  的 `PlatformAllowList` 写了 Win64 / Mac / Linux，但 macOS 与 Linux 的构建与运行
  未经本机验证。
- **面板 `Import .llmvfx` 用的原生文件对话框没有端到端验证**：自动化测试驱动的是
  面板内真实的 Slate 控件，操作系统的文件选择框本身不在测试范围内。

---

## 安装

把 `LLMVFX` 目录放进工程的 `Plugins/`。引擎插件 **Niagara** 与
**EditorScriptingUtilities** 由 `LLMVFX.uplugin` 自动开启。**LLMEasyShell 是可选的** ——
装了它会额外注册 `vfx` ability 与插件自带的 `vfx_preview` Python ability；没装也能
正常编译运行，同一套 `vfx` 命令面在蓝图里经 `ULLMVFXCommandHandler::ExecuteWithResult`
照样可达。

插件只声明一个 C++ 模块 `LLMVFXEditor`（类型 `Editor`），**不声明 Runtime C++ 模块**。
`Content/` 下确实有内容：schemas（`NiagaraModuleSchema.llmvfxschema` /
`ModuleSpecs.llmvfxspec` / `PreflightRules.llmvfxspec`）与可选的 Python 能力
（`Content/Python/LLMVFXAbilities/`）；这些内容在 cook / 打包时如何处理，这里不作
声明。

完整说明见 [LLM VFX →](../llm-vfx/)
