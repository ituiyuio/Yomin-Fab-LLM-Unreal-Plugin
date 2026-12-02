---
outline: [2, 3]
---

# LLM VFX

> JSON 驱动的 Niagara System 生成系统 —— `.llmvfx` JSON 定义被解析、校验、编译，
> 最终写出 `UNiagaraSystem` 资产，并支持反向导出回 JSON。
> 插件只声明一个 C++ 模块 `LLMVFXEditor`（`Type: Editor`）· **不声明任何 Runtime 模块**。

**一句话价值**：9 条 JSON 进 / JSON 出的子命令（`generate` · `export` · `param`
· `get` · `list-params` · `inspect` · `compile` · `coverage` · `preset`）· 三段式
preflight 带自动修复 · 编译保存闸门 · `vfx inspect --doctor` 健康评分 · 只读的
`--runtime` Play In Editor 探针 · UE 5.5 / 5.6 / 5.7 / 5.8。

---

## 核心能力

- **JSON → Niagara** —— 用 `.llmvfx` 描述发射器、模块、渲染器和对外参数，
  插件生成真正的 `UNiagaraSystem`。
- **双向转换** —— 把已有的 Niagara System 导回 `.llmvfx` JSON，便于 diff 与版本控制。
- **反射式模块发现** —— 引擎注册的每一个 Niagara 模块都被自动发现，
  引擎升版新增模块时不需要维护任何硬编码白名单。
- **三段式 preflight** —— 第一段校验定义，第二段按发射器检查模块依赖并给出自动修复，
  第三段在强制编译后收集 Niagara VM 的编译错误。第三段有错就拒绝落盘。
- **编译保存闸门** —— 只有当编译后的 VM 仍然与图形一致时，资产才会写入磁盘；
  否则资产只在内存里保持 dirty 并如实上报，而不是写出一个 VM 仍在跑旧行为的包。
- **Doctor 健康检查** —— `vfx inspect --doctor` 以问题数给系统（或整个内容目录）评分，
  数据来自资产本身而非猜测。
- **运行时探针** —— `vfx inspect --runtime` 只读探测绑定到该系统的 PIE 实例：
  执行状态、存活粒子数、实时的 age / lifetime 区间。
- **编辑器 GUI（LLM VFX Studio）** —— 一个 Slate 面板，`Window` → `LLM VFX` 与关卡编辑器
  主工具栏两个入口打开的是同一个 Nomad 标签页：可搜索的 Niagara System 列表
  （`Open` / `Load JSON` / `Export` / `Sync to CB`），JSON 编辑器
  （`Import .llmvfx` / `Validate JSON` / `Format JSON` / `Generate Niagara`），
  目标预览、输出路径、缩进开关、模块 schema 导出与带颜色分级的日志。
- **内容浏览器集成** —— 右键菜单里的导入、导出与 schema 生成入口。
- **参数预设** —— `sparkle`、`fire`、`smoke`、`liquid`、`explosion`，以 `User.*`
  参数值的形式套用。
- **可选的 LLMEasyShell 集成** —— 装了 LLMEasyShell 就注册 `vfx` ability 与插件自带的
  `vfx_preview` Python ability；没装也能照常编译运行，同样的命令面在 Blueprint 里可达。

---

## 快速预览

```json
{
  "name": "SimpleSparkle",
  "emitters": [
    {
      "name": "Sparkle",
      "lifetime": 1.5,
      "spawnRate": 50,
      "modules": [
        { "type": "InitializeParticle", "lifetime": { "min": 0.5, "max": 1.5 } },
        { "type": "AddVelocity",        "velocity": { "x": 0, "y": 0, "z": 200 } },
        { "type": "GravityForce",       "gravity":  { "x": 0, "y": 0, "z": -980 } }
      ],
      "renderers": [
        { "type": "SpriteRenderer", "material": "/Engine/EngineMaterials/DefaultSpriteMaterial" }
      ]
    }
  ]
}
```

同一份定义，通过可选的 LLMEasyShell ability 由 agent 驱动：

```bash
> vfx generate /Game/VFX/Sparkle --from Plugins/LLMVFX/Examples/SimpleSparkle.llmvfx
{"success": true, "output": "...", "error": ""}

> vfx inspect /Game/VFX/Sparkle --doctor
VERDICT HEALTHY: 0 problem(s), 2 info
```

---

## Technical Information

**Features:** JSON-driven Niagara System generation from `.llmvfx` definitions; bidirectional JSON ↔ UNiagaraSystem conversion; reflective discovery of engine-registered Niagara modules; 3-stage preflight (definition validation / module-dependency check with auto-fix / post-compile diagnostic harvest); compile-and-save gate that refuses to write an asset whose compiled VM no longer matches its graph; doctor health check; read-only Play In Editor runtime probe; LLM VFX Studio Slate panel (Level Editor `Window` menu and main toolbar); Content Browser import/export entries; named parameter presets; optional LLMEasyShell ability integration.

**Code Modules:** LLMVFXEditor (Editor)

**Number of Blueprints:** 0

**Number of C++ Classes:** 21

**Network Replicated:** No

**Supported Development Platforms:** Windows: Yes, Mac: Yes, Linux: Yes

**Supported Target Build Platforms:** Windows, Mac, Linux (the plugin declares one C++ module, `LLMVFXEditor`, with `Type: Editor` — it declares no runtime module)

**Documentation Link:** [LLM VFX 指南](https://ituiyuio.github.io/Yomin-Fab-LLM-Unreal-Plugin/llm-vfx/)（即本页）—— 插件目录内的 `Documentation.md` 是同一份内容

**Example Project:** 一份独立的示例工程 —— 一个声明了 LLMVFX 依赖、**不**捆绑插件本身的
`.uproject` 描述文件 —— 正在为本次发布准备。它的托管下载链接（Google Drive / Dropbox /
OneDrive）会在提交时发布到 Fab 条目的 **Example Project** 字段；目前还没有永久链接。
插件自带的 `Examples/` 目录里是现成的 `.llmvfx` 定义，**不能**替代那份独立工程。

**Important/Additional Notes:** Requires the engine plugins **Niagara** and **EditorScriptingUtilities**, both of which ship with UE 5.5 / 5.6 / 5.7 / 5.8 and are enabled automatically by the `.uplugin`. **LLMEasyShell is optional**: when it is installed the plugin registers the `vfx` ability and the plugin-hosted `vfx_preview` Python ability; without it the plugin still builds and runs, and the same `vfx` command surface remains reachable from Blueprint through `ULLMVFXCommandHandler::ExecuteWithResult`. The host-side preview tools (`capture_vfx_preview.py`, `verify_vfx_preview.py`, `vfx_pixel_diff.py`) require **Pillow** and **NumPy**; those packages are optional, are reported as missing explicitly, and are **never installed automatically**. Supported engine versions: UE 5.5, 5.6, 5.7 and 5.8 — one Fab Project Version and one package per engine version. All documentation is in English.

---

## 编译环境

### Required Host Plugins

宿主工程里必须开启两个引擎插件才能编译本插件。两者都随 UE 5.5–5.8 一起发布，
不需要单独下载：

| 插件 | 为什么需要 | 谁来开 |
|------|-----------|--------|
| **Niagara** | `UNiagaraSystem`、发射器 / 脚本 / 渲染器类型、Niagara 参数存储都来自它。 | **本插件自动开** —— `LLMVFX.uplugin` 的 `Plugins` 键里已写 `Enabled: true`。 |
| **EditorScriptingUtilities** | 编辑器期的资产操作（`EditorAssetLibrary`）。 | **本插件自动开** —— 同一个机制。 |

也可以在宿主工程里显式开启：

```json
"Plugins": [{ "Name": "Niagara", "Enabled": true }]
```

```json
"Plugins": [{ "Name": "EditorScriptingUtilities", "Enabled": true }]
```

> 通过 Unreal Editor 的插件浏览器安装本插件时，编辑器会识别这两个引擎插件并提示开启。

**可选集成（非依赖）**：`LLMEasyShell` 由 `LLMVFXEditor.Build.cs` 里的
`CheckModuleExists("LLMEasyShell")` 在编译期探测。存在时模块以 `WITH_LLMEASYSHELL=1`
编译并注册 `vfx` ability 与插件自带的 `vfx_preview` Python ability；不存在时宏为 `0`、
不包含任何 LLMEasyShell 头文件，插件照常编译与运行。

### Module Dependencies

插件只声明一个模块 `LLMVFXEditor`（`Type: Editor`），位于
`Source/LLMVFXEditor/LLMVFXEditor.Build.cs`：

**Public 依赖：**
- `Core`、`CoreUObject`、`Engine` —— 基础运行时类型
- `Slate`、`SlateCore`、`InputCore` —— 编辑器 GUI 面板（Slate 控件类 + 资产列表用的 `SListView`）
- `Json`、`JsonUtilities` —— `.llmvfx` 解析与 schema 序列化
- `Niagara`、`NiagaraCore` —— Niagara 数据类型与核心设施
- `NiagaraShader` —— `NiagaraShared.h`（`FNiagaraCompileEvent`），由
  `Public/Preflight/FLLMVFXPostCompileCollector.h` 引入
- `UnrealEd`、`AssetTools` —— 仅编辑器用，但必须是 public：插件自己的公有头文件派生自
  `UFactory`（UnrealEd）与 `FAssetTypeActions_Base`（AssetTools）；公有头文件不能依赖
  只作为 private 依赖的模块

**Private 依赖：**
- `EditorSubsystem` —— `UEditorSubsystem` 基类
- `ToolWidgets`、`ToolMenus` —— Slate 控件与菜单注册
- `EditorScriptingUtilities` —— 资产操作
- `AssetRegistry` —— 资产查询与 Niagara 模块发现
- `PropertyEditor` —— 属性编辑
- `Projects` —— 插件管理器
- `ApplicationCore` —— 剪贴板操作
- `NiagaraEditor` —— `UNiagaraScriptSource`、`UNiagaraGraph`、`NiagaraEditorUtilities`
- `Sequencer` —— `ISequencerModule.h`，由 `NiagaraEditorUtilities.h` 传递引入
- `RHI` —— 用 `GIsNullRHI` 判断命令行模式
- `ContentBrowser` —— 内容浏览器同步
- `DesktopPlatform` —— `IDesktopPlatform`（文件打开对话框）

**条件依赖：**
- `LLMEasyShell` —— 仅当 `CheckModuleExists("LLMEasyShell")` 成功时加入

模块设置了 `PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs` 与 `bEnableExceptions = true`。

### C++ 头文件要求

插件源码显式包含引擎头文件，而不是依赖传递性的 PCH 包含 —— 这是干净的 `-rocket`
（IWYU）构建所必需的。如果你要在自己模块里复用本插件的部分代码，覆盖同一组依赖
或直接补上这些 include：

| 头文件 | 模块 |
|--------|------|
| `NiagaraSystem.h`、`NiagaraEmitter.h`、`NiagaraEmitterHandle.h`、`NiagaraTypes.h`、`NiagaraParameterStore.h`、`NiagaraScript.h`、`NiagaraVariant.h`、`NiagaraCommon.h`、`NiagaraConstants.h`、`NiagaraComponent.h` | `Niagara` |
| `NiagaraShared.h` | `NiagaraShader` |
| `NiagaraGraph.h`、`NiagaraScriptSource.h`、`NiagaraNodeFunctionCall.h`、`NiagaraNodeOutput.h`、`EdGraphSchema_Niagara.h` | `NiagaraEditor` |
| `NiagaraRendererProperties.h`、`NiagaraSpriteRendererProperties.h`、`NiagaraMeshRendererProperties.h`、`NiagaraRibbonRendererProperties.h`、`NiagaraLightRendererProperties.h` | `Niagara` |
| `ViewModels/Stack/NiagaraStackGraphUtilities.h`、`NiagaraEditorUtilities.h` | `NiagaraEditor` |
| `AssetRegistry/AssetRegistryModule.h`、`AssetRegistry/IAssetRegistry.h` | `AssetRegistry` |
| `AssetRegistry/AssetData.h` | `CoreUObject` |
| `EditorAssetLibrary.h` | `EditorScriptingUtilities` |
| `IAssetTools.h`、`AssetToolsModule.h`、`AssetTypeActions_Base.h` | `AssetTools` |
| `PackageTools.h`、`FileHelpers.h`、`Editor.h`、`Subsystems/AssetEditorSubsystem.h`、`Factories/Factory.h` | `UnrealEd` |
| `EdGraph/EdGraph.h`、`EdGraph/EdGraphNode.h`、`EdGraph/EdGraphPin.h` | `Engine` |
| `EditorSubsystem.h` | `EditorSubsystem` |
| `ToolMenus.h` | `ToolMenus` |
| `Dom/JsonObject.h`、`Dom/JsonValue.h`、`Serialization/JsonReader.h`、`Serialization/JsonSerializer.h`、`Serialization/JsonWriter.h` | `Json` |
| `DesktopPlatformModule.h`、`IDesktopPlatform.h` | `DesktopPlatform` |
| `Misc/AutomationTest.h` | `Core`（仅自动化测试用） |

### Verifying a Clean Build

1. **删掉插件目录下的 `Intermediate/`、`Binaries/`、`Build/`、`Saved/`** —— 它们每次编译
   都会重新生成，不允许进入发布包。
2. 从**干净的 Intermediate 状态**用 Automation Tool 做完整重编，用 `-rocket` 对齐 Fab
   扫描器的配置（IWYU + shipping ABI）：
   ```
   cd "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles"
   RunUAT.bat BuildPlugin -plugin="D:/path/to/LLMVFX.uplugin" -package="D:/Temp/LLMVFX" -platform=Win64 -configuration=Development -rocket
   ```
   把路径里的 `UE_5.8` 换成 `UE_5.5`、`UE_5.6`、`UE_5.7` 各跑一遍 —— 每个引擎版本各自
   一个包、一个 Fab Project Version。插件路径必须在引擎目录之外。
3. 确认零错误零警告（`C4996` 之类的弃用警告会被市场扫描器当作错误）。
4. `BuildPlugin -package` 会在 `-package` 目录下新建一个干净的宿主工程来构建，
   所以插件自己的 `Intermediate/` 不会被复用，也就不必事先清空。

### UE 版本兼容

- **支持**：UE 5.5、5.6、5.7、5.8（每个引擎版本各跑一次干净的 `BuildPlugin -rocket`）
- 插件以 `CoreMinimal.h` 作为 PCH 入口并显式包含引擎头文件，不依赖引擎 PCH 的传递包含。
- 行为差异：UE 5.5 没有导出 `FNiagaraStackGraphUtilities::GetStackFunctionInputs`
  （Epic 是在 UE 5.6 才加上 `NIAGARAEDITOR_API` 导出宏的），因此在 UE 5.5 上
  pin 类型解析器会跳过那一层回落，转而依赖 L1 模块注册表与 `UEdGraphPin` 内省。
  解析器在所有受支持版本上保持同一套层级顺序。
- 行为差异：从 UE 5.7 起，Niagara 的 `UpdateAge` 模块变成了指向 `ParticleState` 的
  `ObjectRedirector`。生成器模板只注入一个 age 模块，避免更新链里出现两个节点同时写
  粒子生命周期状态。

---

## 功能表

| 功能 | 说明 |
|------|------|
| JSON → Niagara | 由 `.llmvfx` JSON 定义生成 `UNiagaraSystem`（发射器、模块、渲染器、对外参数） |
| 双向转换 | 把已有 Niagara System 导回 `.llmvfx` JSON，便于 diff 与版本控制 |
| 反射式模块发现 | 引擎注册的每个 Niagara 模块自动发现 —— 没有硬编码白名单 |
| 三段式 preflight | 第一段定义校验、第二段模块依赖检查 + 自动修复、第三段编译后诊断收集 |
| 编译保存闸门 | 只有编译后的 VM 仍然与图形一致时才写盘 |
| Doctor 健康检查 | `vfx inspect --doctor` 按问题数给系统（或整个内容目录）评分 |
| 运行时探针 | `vfx inspect --runtime` 只读探测绑定到该系统的 PIE 实例 |
| 编辑器 GUI | `LLM VFX Studio` Slate 面板 —— `Window` → `LLM VFX` 或关卡编辑器主工具栏打开：可搜索的 Niagara System 列表（`Open` / `Load JSON` / `Export` / `Sync to CB`），JSON 编辑器（`Import .llmvfx` / `Validate JSON` / `Format JSON` / `Generate Niagara`），目标预览、输出路径、缩进开关、模块 schema 导出与带颜色分级的日志 |
| 内容浏览器集成 | 右键菜单："Import .llmvfx File"、"Export to .llmvfx"、"Generate Schema" |
| 参数预设 | `sparkle`、`fire`、`smoke`、`liquid`、`explosion` —— 由 `vfx preset` 以 `User.*` 参数值套用（仅命令入口，面板里没有预设按钮） |
| 命令面 | 9 条子命令：`generate`、`export`、`param`、`get`、`list-params`、`inspect`、`compile`、`coverage`、`preset` |
| 模块覆盖报告 | `vfx coverage` 报告 `totalRegistered`、`byCategory`、`missing`、`unused`、`fallbackOnly` |
| 可选 PIE 预览 | 插件自带的 `vfx_preview` Python ability（需要 LLMEasyShell），一次调用做 PIE 生成 / 状态 / 销毁 |

---

## 文件格式

| 扩展名 | 角色 |
|--------|------|
| `.llmvfx` | 效果定义 —— JSON：发射器、模块、渲染器、参数 |
| `.llmvfxschema` | 从 Asset Registry 导出的模块类型 schema（`Content/Schemas/NiagaraModuleSchema.llmvfxschema`） |
| `.llmvfxspec` | Preflight 规则包（`Content/Schemas/PreflightRules.llmvfxspec`）—— 5 条内置规则，其中 3 条另有 JSON 镜像供文档使用 |
| `.uasset` | 生成出来的 `UNiagaraSystem` |

自带示例（`Plugins/LLMVFX/Examples/`）：`SimpleSparkle.llmvfx`、`FireworkTest.llmvfx`、
`FireworkHLSL.llmvfx`、`FountainTest.llmvfx`、`RainTest.llmvfx`，
以及预览方案 `PreviewPlans/RichCapabilityProbe.json`。

---

## 命令参考

所有命令都由 `ULLMVFXCommandHandler` 派发
（`ExecuteWithResult(Command, ArgsJson, ResultJson)`），返回形如
`{"success": bool, "output": string, "error": string}` 的 JSON。
命令集在 `UVfxCommandFactory::RegisterBuiltInCommands` 里注册。

| 子命令 | 用法 | 说明 |
|--------|------|------|
| `generate` | `vfx generate [assetPath] --from <llmvfxFile> [--no-compile]` | 由 `.llmvfx` 定义生成 Niagara System。省略 `assetPath` 时按源文件在 `Content/` 下的位置推导。 |
| `export` | `vfx export <assetPath> [--output <filePath>]` | 把 Niagara System 导回 `.llmvfx` JSON，可写文件也可直接回在响应里。 |
| `param` | `vfx param <assetPath> <paramName> <value> [--type <type>]` | 设置 `User.` 参数。类型：`float`、`int`、`bool`、`vec2`、`vec3`、`vec4`。 |
| `get` | `vfx get <assetPath> <paramName>` | 查询 `User.` 参数，报出名称、类型与当前值。 |
| `list-params` | `vfx list-params <assetPath>` | 列出某个 Niagara System 的全部 `User.` 参数。 |
| `inspect` | `vfx inspect <assetPath> [flags]` | 报告 Niagara System 的结构。标志：`--emitters`、`--modules`、`--renderers`、`--params`、`--deep`、`--doctor`、`--runtime`。 |
| `compile` | `vfx compile <assetPath>` | 强制重编资产（`RequestCompile(true)`）。 |
| `coverage` | `vfx coverage` | 报告模块覆盖图：`totalRegistered`、`byCategory`、`missing`、`unused`、`fallbackOnly`。 |
| `preset` | `vfx preset <assetPath> <presetName>` | 套用命名预设：`sparkle`、`fire`、`smoke`、`liquid`、`explosion`。 |

**帮助**：`vfx help` 打印命令列表，`vfx help --schema` 追加模块 schema 摘要，
`vfx help <ModuleName>` 打印单个 Niagara 模块的输入、输出与脚本路径。

**资产路径**使用 `/Game/...` 形式，来自 shell 的路径会先被归一化。

### 编译与保存契约

一个 Niagara 资产存着同一份行为的两种表示：**图形**（stack 上看到的）和
**编译后的 VM**（真正跑的）。只有最后一次图形编辑之后重新烘焙过 VM，两者才一致。
因此 `vfx generate` 会：

1. 让 Niagara 缓存的编译 id 失效（`UNiagaraSystem::ForceGraphToRecompileOnNextCheck`）
   并请求强制编译（`RequestCompile(true)`）；
2. 用两套环境分别等待编译：在 `GIsAutomationTesting` 下用 Niagara 自带的
   `WaitForCompilationComplete`（唯一能驱动 `QueryCompileComplete(true)` 的公开 API，
   且在自动化下由引擎自我限时）；在交互式编辑器里用一个有界泵送循环
   （120 秒预算），每一轮依次执行
   `FAssetCompilingManager::Get().ProcessAsyncTasks(true)`、
   `PollForCompilationComplete` 与 `ProcessThreadUntilIdle` ——
   裸等待在编辑器里会变成无界的游戏线程死锁，而只轮询不泵送则会让编译永远排不到队：
   Niagara 的编译完成信号经
   `FNiagaraSystemCompilingManager::QueueGameThreadFunction` 投递，
   只有 `FAssetCompilingManager` 会取走它。超时只记日志并继续 ——
   无论如何保存闸门都会拒绝一个失同步的资产；
3. 保存前跑第三段编译校验；
4. **只有编译后的 VM 与图形一致时才保存。** 否则资产只在内存里保持 dirty 并如实上报，
   而不是写出一个 VM 仍在跑旧行为的包（例如一次性 burst 发射器还在循环，
   因为 VM 仍在跑 `EmitterState` 的 `Loop Behavior` 开关的 `Infinite` 分支）。

因此 `vfx generate --no-compile` 的语义是"只搭图形"：不请求编译，
**也不写任何东西到磁盘**。被认可的续接动作是：

```
vfx compile /Game/VFX/Sparkle     # 强制重编
                                   # 等它编译完
save /Game/VFX/Sparkle
```

第三段编译后校验由控制台变量 `LLMVFX.Stage3.PostCompileValidation` 控制
（默认 `1`，设 `0` 可跳过）。

### 一次性完成契约

对于没有显式生命周期归属的 burst，生成器默认把 `Loop Behavior` 设为 `Once`
**并且**把 `Life Cycle Mode` 设为 `Self`；引擎默认的 `System` 模式会跟随系统的
循环策略。DSL 里显式写了 `LifeCycleMode=System` 会被保留。

生成出来的效果必须真的能在运行时停下来。链路是
`FNiagaraSystemInstance::HandleCompletion()` → 每个 `FNiagaraEmitterInstance`
都要到达 `ENiagaraExecutionState::Complete` → `EmitterState` 模块
（Life Cycle Mode = *Self*）只有在 `Engine.<Emitter>.NumParticles` 归零时
才让发射器完成，也就是所有粒子都按 `Particles.Lifetime` 死掉之后。

所以 `Particles.Lifetime` 必须以一个真实的、有限的数字抵达 VM。
LLMVFX 把模块属性写进它们自己的原生输入（`Constants.<Emitter>.<Module>.<Pin>`）。
旧的 `SetVariables` 赋值路径会重复写这些 writer，现在不再生成。
这个结构性约束与运行时的完成性测试彼此独立：谁也证明不了对方的结论。

---

## 诊断

### Preflight 三段

| 段 | 范围 | 行为 |
|----|------|------|
| 1 | 定义 | 只读校验解析后的 `.llmvfx` 定义，对照模块注册表与规则引擎。出错则在写任何东西之前中止生成。 |
| 2 | 模块依赖 | 按发射器检查依赖，产出诊断与自动修复动作（`InsertModule`、`ReorderModules`）。 |
| 3 | 编译后 | 强制编译后收集 Niagara VM 的编译错误与警告，与第一、二段去重。第三段有错就拒绝落盘。 |

Preflight 结果会序列化成一个结构完整的 JSON 对象放在 `data.preflight` 下
（`stage1`、`stage2`、`stage3`），并附带 `data.autoFixes`。

### Doctor 健康检查（`vfx inspect <assetPath> --doctor`）

Doctor 探针从资产的真实状态给 Niagara 系统评分 —— 它读发射器图形，不是读编译后的 VM
—— 并报告：

* 发射器更新链里没有生成源（这个发射器什么也不生成）；
* burst 发射器卡在 `Loop Behavior = Infinite`；
* 生成阶段为空，或粒子生成链里没有 `/Modules/Spawn/` 模块；
* 更新链里没有 age 模块（`ParticleState` / `UpdateAge`）或没有 `SolveForcesAndVelocity`；
* 本该在生成阶段的模块被错接进更新链（速度在每帧累加）；
* age 模块重复；
* 缺少渲染器，或渲染器没有材质；
* 生成或更新脚本的编译状态不是 `UpToDate`。

结论分两类：**problems** 表示资产确实坏了，**info** 行是提示性观察
（孤立的快速迭代 key 组、"生成链里没有 `InitializeParticle`"）。
**评分只看问题数** —— 零问题的系统就是 `HEALTHY`，与 info 数量无关：

```
VERDICT HEALTHY: 0 problem(s), 2 info
```

传内容目录而不是资产路径时，会递归给该路径下所有 `UNiagaraSystem` 评分并打印批量汇总。

### 运行时探针（`vfx inspect <assetPath> --runtime`）

`--runtime` 是对绑定到该系统的 Play In Editor 实例的只读探测。它报告系统实例的
实际与请求执行状态以及是否已完成；逐发射器报告执行状态、存活 `NumParticles`
与实时的 `Particles.Age` / `Particles.Lifetime` 区间（只针对 CPU 模拟的发射器 ——
GPU 模拟与无状态发射器没有可读的 CPU 粒子数据）；以及从
`fx.Niagara.DumpComponents` 抓下来的引擎自身 dump。

它从不修改运行时状态，并会明确说明自己做不到什么：`no_pie`（没有 PIE 会话）、
`no_matching_instance`（PIE 里没有组件绑定到该系统）、
`no_live_instance`（组件存在但没有存活的系统实例）。

实现受两个引擎层约束影响：

* `FNiagaraSystemInstanceController` 没有模块 API 宏，它的 out-of-line `DebugDump()`
  不从 Niagara 模块导出，插件链不到。所以探针改为执行
  `fx.Niagara.DumpComponents filter=<System> full`，并在调用期间捕获 `LogNiagara` 输出。
  引擎自带的 `filter=` 是子串匹配，所以捕获范围会收窄到 `Asset '<name>'`
  与目标系统完全一致的块。
* 粒子属性是通过导出的数据集布局读的，而不是 Niagara 的
  `FNiagaraDataSetDebugAccessor` —— 那个结构体也没有模块 API 宏，
  在插件里用它能编译但链接失败。探针读的是
  `FNiagaraDataSetCompiledData.Variables` / `.VariableLayouts` 与缓冲区本身。

---

## 编辑器集成

### LLM VFX Studio（Slate 面板）

插件的编辑器 GUI 是一个标题为 **LLM VFX Studio** 的 Slate 面板。它以 Nomad 标签页注册，
可以停靠到编辑器布局的任意位置；**两个入口打开的是同一个标签页**：

- **`Window` → `LLM VFX`** —— 关卡编辑器主菜单里的入口。
- **关卡编辑器主工具栏上的 `LLM VFX` 按钮**。

菜单项、标签页与工具栏按钮都叫 **LLM VFX**；面板自己的标题栏写的是 **LLM VFX Studio**。

![关卡编辑器主工具栏上的 LLM VFX 按钮 —— 一枚三颗拖尾星芒图标](/llm-vfx/toolbar-llm-vfx-button.png)

*工具栏入口：关卡编辑器主工具栏上的 `LLM VFX` 按钮（星芒图标），点它与 `Window` → `LLM VFX` 打开的是同一个 Nomad 标签页。*

![LLM VFX Studio 面板实测截图：左侧 NIAGARA SYSTEMS 列表（宿主工程资产已遮挡），右侧 JSON DEFINITION 编辑器与其下的 LOG，底部为 Output Path、Pretty Print 与 Export Module Schema](/llm-vfx/llm-vfx-studio-panel.png)

*面板实测截图（状态 `Generated`）：左栏是可搜索的 Niagara Systems 列表与 `Open` / `Load JSON` / `Export` / `Sync to CB`，右栏是 JSON 编辑器与其下的日志，底栏是输出路径、缩进开关与模块 schema 导出。**宿主工程资产列表与计数已遮挡**（Project asset list redacted / Count redacted）。*

**顶栏**

- 资产计数 —— `{n} of {total} Niagara Systems`：符合搜索过滤的有多少条、工程里一共有多少条。
- 状态 —— 上一次操作的结果（`Ready`、`Loaded`、`Valid`、`Invalid`、`Failed`、`Cancelled`、
  `Generated`），成功为绿色，失败为红色。`Cancelled` 表示覆盖确认被点了 **No**。

**左侧 —— NIAGARA SYSTEMS**

| 操作 | 结果 |
|------|------|
| 搜索框 | 按资产名、包路径或对象路径过滤（不区分大小写） |
| 单击 | 选中一行；选中的对象路径显示在列表下方 |
| 双击 | 在资产编辑器中打开选中的 Niagara System |
| `Refresh` | 重新从 Asset Registry 读取 Niagara System |

**选中资产后的按钮**（只有选中行时才可用）

| 按钮 | 结果 |
|------|------|
| `Open` | 在资产编辑器中打开选中的 Niagara System |
| `Load JSON` | 把选中系统序列化进 JSON 编辑器 |
| `Export` | 把选中的 Niagara System 导出为磁盘上的 `.llmvfx` 文件 |
| `Sync to CB` | **在内容浏览器里定位该资产** —— 只是把它显露并选中在那里，**不会**把 JSON 回写进资产 |

**右侧 —— JSON DEFINITION**

| 按钮 | 结果 |
|------|------|
| `Import .llmvfx` | 把 `.llmvfx` / `.json` 文件读入编辑器。**不会生成任何东西 —— 日志里会写明** |
| `Validate JSON` | 检查 JSON **语法**与 **`.llmvfx` schema**（用的是生成器同一个 parser），并报出发射器 / 模块 / 渲染器数量。它**不是**完整的三段式 preflight，**也不**保证资产能编译通过 |
| `Format JSON` | 按当前 `Pretty Print` 设置重写编辑器里的 JSON：勾选则缩进，不勾选则压缩 |
| `Generate Niagara` | 由 JSON 定义生成 Niagara System |

按钮下方那一行是**目标预览**：`Generate Niagara` 将要写入的包路径
（`Target: /Game/VFX/Generated/<name>`）；编辑器为空时显示 `Target: (no JSON loaded)`；
路径解析不出来时显示 `Target: <原因>`。

**目标规则** —— 资产名取自定义顶层的 `"name"` 字段，包路径是 `<Output Path>/<name>`：

- 输出目录会被归一化成 `/Game/<folder>`（补前导斜杠、反斜杠转正斜杠、去掉末尾斜杠），
  且必须位于 `/Game` 之下；
- 资产名不能含 `.`，拼出的路径必须是合法的长包名；
- 同名资产已存在时，面板会先弹 **Yes / No** 确认再覆盖 —— 绝不静默覆盖。

**右下 —— LOG**

- 每个事件一行，带时间戳。错误为红色，警告为琥珀色，普通消息用常规前景色。
- `Clear` 清空日志。

**底栏**

| 控件 | 含义 |
|------|------|
| `Output Path:` | 生成资产写入的内容目录（默认 `/Game/VFX/Generated`） |
| `Pretty Print` | `Load JSON`、`Format JSON`、`Export` 使用的排版 |
| `Export Module Schema` | 把 Niagara 模块 schema 写到插件的 schema 目录（`Content/Schemas/NiagaraModuleSchema.llmvfxschema`） |

**往返流程**

1. `Load JSON` —— 选中系统的 JSON 进入编辑器。
2. 在编辑器里改 JSON。
3. `Generate Niagara` —— 写到目标路径。同名同目录会覆盖已有资产，覆盖前会弹
   **Yes / No** 确认。
4. `Export` —— 把选中的系统导出为 `.llmvfx` 文件。
5. `Import .llmvfx` —— 把该文件读回编辑器；不会生成任何东西。

**没有**把编辑器里的 JSON 回写进已有资产的独立按钮：改好的 JSON 只有通过
`Generate Niagara` 落到解析出的目标路径才会进入资产。

**面板导入 vs. 内容浏览器导入**

- 面板的 `Import .llmvfx` 只把文件读进编辑器 —— 不生成任何东西。
- 内容浏览器的 `Import .llmvfx File`（右键任意资产）会导入文件并**直接生成
  Niagara System**。

**预设不属于面板。** `sparkle`、`fire`、`smoke`、`liquid`、`explosion` 用
`vfx preset <assetPath> <presetName>` 套用 —— 见上面的命令参考。

**没有内嵌视口。** 面板不渲染特效，也不会自行启动 Play In Editor。
想在运行时看生成出来的效果，请用下面可选的 `python vfx_preview` ability ——
那条路径与本面板相互独立。

### 内容浏览器

- **内容浏览器 → Niagara System 右键菜单** —— `Export to .llmvfx`、`Generate Schema`。
- **内容浏览器 → 任意资产右键菜单** —— `Import .llmvfx File`，导入文件并直接生成
  Niagara System。

`Generate Schema` 或面板的 `Export Module Schema` 写出的模块 schema 是
`Content/Schemas/NiagaraModuleSchema.llmvfxschema`；
模块注册表在 Asset Registry 扫描完成后通过反射式发现填充。

---

## 可选集成

### LLMEasyShell ability（可选）

装了 `LLMEasyShell` 时，插件通过反射（因此不需要包含 LLMEasyShell 头文件）向
`LLMEasyShellSubsystem` 注册一个名为 `vfx` 的 ability，并把
`ULLMVFXCommandHandler` 挂成它的命令处理器。没装 LLMEasyShell 时，同样的命令面
可以在 Blueprint 里通过 `ULLMVFXCommandHandler::ExecuteWithResult(Command, ArgsJson, ResultJson)`
调用。

### `vfx_preview` Python ability（可选）

托管在 `Content/Python/LLMVFXAbilities/`，由 LLMEasyShell 的 `python reload` 发现。
每次调用只做一个即时的 PIE 操作，ability 不会在游戏线程上等待：

```
python vfx_preview setup camera=VFXProbe_ControlCamera remove_sample=/Game/Features/VFX/Samples/NS_RichCapabilityProbe
python vfx_preview spawn asset=/Game/Features/VFX/Samples/NS_RichCapabilityProbe dist=460
python vfx_preview state
python vfx_preview destroy
```

`spawn` 支持 `param.<Name>=<type>:<value>` 与 `params_b64`；运行时参数在激活前应用。
会话记录在 `unreal` 模块上，所以重复 spawn 会替换上一个组件，不需要临时请求文件。
不保存任何关卡或资产，该 ability 不做 seek、不 sleep、不截图。

### 宿主侧预览工具（可选）

`Content/Python/LLMVFXAbilities/tools/` 下有 `capture_vfx_preview.py`、
`verify_vfx_preview.py` 与 `vfx_pixel_diff.py`。它们跑在宿主上、在编辑器进程之外，
负责跨帧等待与异步截图：

```
python Plugins/LLMVFX/Content/Python/LLMVFXAbilities/tools/capture_vfx_preview.py \
  --plan Plugins/LLMVFX/Examples/PreviewPlans/RichCapabilityProbe.json \
  --out-dir Screenshots/vfx-preview/rich-capability-probe \
  --results Temp/llmvfx-preview-example/results.json \
  --contact-sheet Screenshots/vfx-preview/rich-capability-probe/contact_sheet.png
python Plugins/LLMVFX/Content/Python/LLMVFXAbilities/tools/verify_vfx_preview.py \
  --plan Plugins/LLMVFX/Examples/PreviewPlans/RichCapabilityProbe.json \
  --results Temp/llmvfx-preview-example/results.json \
  --report Temp/llmvfx-preview-example/verify.json
```

截图前请先在方案指定的关卡里启动 PIE；宿主不启停 PIE，也不切关卡。
**Pillow** 与 **NumPy** 只有像素 / 拼图工具才需要。它们是可选的：缺包时工具会
明确报出来，**绝不自动安装**。像素 diff 非空不能替代亲眼看那张 PNG。

---

## 怎么用

1. 通过 Epic Games Launcher / Fab 安装插件。`Niagara` 与 `EditorScriptingUtilities`
   会自动开启。
2. 打开面板：`Window` → `LLM VFX`，或点关卡编辑器主工具栏上的 `LLM VFX`。
   两个入口打开的是同一个 **LLM VFX Studio** Nomad 标签页。
3. 选资产：在搜索框里过滤 Niagara System，单击选中，双击打开，点 `Refresh`
   重新扫描工程。
4. 往返定义：`Load JSON` 把选中系统拉进 JSON 编辑器，`Export` 导出成 `.llmvfx`
   文件，`Import .llmvfx` 把文件读回编辑器；`Sync to CB` 只负责在内容浏览器里
   定位该资产。
5. 编辑与生成：改 JSON，用 `Validate JSON`（语法 + `.llmvfx` schema）检查，
   用 `Format JSON` 整理排版（跟随 `Pretty Print`），再点 `Generate Niagara`。
   目标是 `<Output Path>/<name>`；覆盖同名资产前会弹 **Yes / No** 确认。
   `Export Module Schema` 可刷新插件的模块 schema。
6. 也可以用内容浏览器：右键 Niagara System 选 `Export to .llmvfx` / `Generate Schema`，
   右键任意资产选 `Import .llmvfx File` —— 该入口会直接生成资产，与面板里
   只做读入的 `Import .llmvfx` 不同。
7. 也可以让 agent 来驱动：装了 LLMEasyShell 就通过 `vfx` ability 跑
   `vfx generate /Game/VFX/Sparkle --from <file>.llmvfx`；没装就在 Blueprint 里调
   `ULLMVFXCommandHandler::ExecuteWithResult`。
8. 验证结果：`vfx inspect <assetPath> --doctor` 看健康报告，
   `vfx inspect <assetPath> --runtime` 看 PIE 实例的实时状态。

> 面板没有内嵌视口，也不会启动 Play In Editor。想在运行时看效果，
> 请用可选的 `python vfx_preview` ability。

---

## 测试

自动化测试在 `Source/LLMVFXEditor/Private/Tests/` 下。其中两个把上面说的运行时不变量
编码进了测试：

- `LLMVFX.Integration.Runtime.OneShotEmitterCompletes` —— 测的是真实运行时状态
  （发射器执行状态与粒子数），不是组件上的 "active" 标志；
- `LLMVFX.Unit.Generator.NoParameterMapAssignmentWriter` —— 结构性不变量，不需要 PIE。

GUI 侧另有 6 条测试覆盖面板与工具栏：`LLMVFX.Editor.Panel.GuiAcceptance`、
`LLMVFX.Editor.Panel.SmokeGenerate`、`LLMVFX.Editor.Toolbar.Registration`，
以及 `LLMVFX.Unit.Panel.OutputPathNormalization`、
`LLMVFX.Unit.Panel.TargetPathValid`、
`LLMVFX.Unit.Panel.TargetPathRejectsInvalidInput`。

**验证边界** —— `Import .llmvfx` 打开的是系统模态文件对话框，自动化环境无法应答它，
所以"选文件"这一步并没有端到端覆盖：GUI 测试改为通过面板的 `SetJsonInput()` 喂进
JSON，走的正是 Import 按钮选完文件之后调用的同一条路径。

`Scripts/` 下提供了一个 PowerShell 运行器与 Python 编排脚本
（`RunLLMVFXTests.ps1`、`llmvfx_test_orchestrator.py`、`coverage_analyzer.py`）。

---

*LLM VFX v1.0.0 | YominUnreal*
