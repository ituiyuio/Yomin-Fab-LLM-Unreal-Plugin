---
name: llmvfx-parser-debug
description: |
  LLMVFX DSL 解析器调试技能。当用户遇到以下情况时使用：
  (1) .llmvfx 文件编译失败，报错如 'NormalizedAge undeclared'、'Time undeclared'、'DeltaTime undeclared'
  (2) CustomHLSL 模块行为不符合预期（应该在 Spawn 运行但实际在 Update 运行）
  (3) 修改或调试 LLMVFXParser.cpp 中的模块解析逻辑
  (4) 理解 Niagara 模块的 Spawn vs Update 阶段差异
  (5) 历史参考：DSL 解析器覆盖用户配置的 bug（已修复，见正文）
  请使用此技能。
---

# LLMVFX Parser Debug

## 核心概念：Niagara 模块 Stage

Niagara 中模块运行在不同的 stage（阶段），每个 stage 可用的变量不同：

| Stage | 可用变量 | 典型用途 |
|-------|----------|----------|
| **Spawn** | `Particles.Position`, `Particles.Velocity`, `Particles.Color` 等**静态初始化** | 设置初始位置、颜色、大小、生命周期 |
| **Update** | `NormalizedAge`, `Time`, `DeltaTime`, `Age`, `Lifetime` 等**随时间变化的变量** | 动画、物理更新、颜色渐变、缩放动画 |

**关键教训**：CustomHLSL 模块放在 `spawnModules` 中时，**不能使用** `NormalizedAge`、`Time`、`DeltaTime`、`Age` 等时间相关变量，因为 Spawn 阶段这些变量尚未定义或无意义。

## 常见错误

### 错误 1: Spawn 模块中使用了 Update 阶段变量

```
[ExplosionCore][Spawn] The Vector VM compile failed.
'NormalizedAge' undeclared
'Time' undeclared
'DeltaTime' undeclared
```

**原因**：CustomHLSL 放在了 `spawnModules` 但代码中引用了时间相关变量。

**修复**：将 CustomHLSL 移到 `updateModules`，或者如果确实需要在 Spawn 阶段做处理，只使用 `Particles.Position`、`Particles.Velocity` 等静态属性。

### 错误 2: 模块被错误地放到错误的 Stage

即使把 CustomHLSL 放到了 `updateModules`，但解析器仍然报错说变量未定义。这可能是**解析器 bug**：解析器覆盖了用户指定的 category。

## ~~解析器 Bug：Category 被无条件覆盖~~ [已修复]

**文件**：`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXParser.cpp`

> ✅ **此 bug 已在 2026-06-04 修复**（参见 [`../references/llmvfx-module-category-fix.md`](../references/llmvfx-module-category-fix.md)）。以下保留作为历史参考。

### Bug 位置 1: `ParseModule()` 函数 [FIXED]

```cpp
// FIXED: 只从 registry 获取 ScriptPath，保留 DefaultCategory
// (实际位于 ParseModule() 函数体内 L505-573,grep '^FLLMVFXModuleDefinition ULLMVFXParser::ParseModule' = L505,
// ResolveModuleType L529 + ScriptPath = ModuleMeta.ModulePath L532 1:1 verified — [tool-fix-148 2026-06-29] 路径+行号双修正: 原 doc `LLMVFXParser.cpp:569/591-597` 是 09421a9 'narrow ParameterMap escape hatch' refactor 之前的 fossil, 文件已重组到 `Private/Core/LLMVFXParser.cpp`, ParseModule 函数整体上移到 L505-573,跟 ModulePropertyWriter.cpp:69→:76 line drift 同期 pattern)
// 路径 source-of-truth: Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXParser.cpp:505
if (ResolveModuleType(ModuleType, ModuleMeta))
{
    // ModuleDef.Category = ModuleMeta.Category;  ← 已删除
    ModuleDef.ScriptPath = ModuleMeta.ModulePath;
}
```

### Bug 位置 2: `ParseAndCorrectModules` lambda [FIXED]

修复后直接使用 `ParseModule` 返回的结果，不做任何覆盖。

## 调试步骤

### 1. 确认模块应该放在哪个 Stage

**Spawn 阶段**（静态初始化）：
- 设置初始 SpriteSize
- 设置初始 Color/Lifetime
- 设置 SpawnRate 或 SpawnCount
- 使用 `Particles.Velocity` 设置初始速度方向

**Update 阶段**（随时间变化）：
- 使用 `NormalizedAge`、`Age`、`Time`、`DeltaTime`
- 颜色渐变、大小缩放动画
- 位置基于时间的移动（螺旋上升、扩散等）
- 物理模拟（重力、阻力）

### 2. 确认 .llmvfx 文件中的位置正确

```json
{
  "emitters": [{
    "name": "MyEmitter",
    "spawnModules": [
      // 这里只能使用静态属性，不能用 NormalizedAge
      { "type": "SpawnBurst_Instantaneous", "properties": { "SpawnCount": 50 } }
    ],
    "updateModules": [
      // 这里可以使用 NormalizedAge/Time/DeltaTime
      { "type": "CustomHLSL", "code": "float t = NormalizedAge; ..." }
    ]
  }]
}
```

### 3. 如果解析器行为异常，检查 Parser 代码

当解析结果与 .llmvfx 文件中指定的数组不符时，检查：
1. `ParseModule()` 是否无条件覆盖了 `Category`
2. `ParseAndCorrectModules` lambda 是否再次覆盖

### 4. 验证修复

修复后，重新编译 LLMVFXEditor 模块：
```bash
# 使用 LiveCoding 编译
llm-shell.exe -c "livecoding"
```

然后重新生成 VFX 资产测试。

## Generator v3 Inline-First 架构（替代 v2 RIP/RapidIterationParameters）

> **架构变更（2026-06-04 整体替换 v2 fossil）**：v2 路径 `ApplyPendingParameterMapProperties` + `ApplyPendingParameterMapPropertiesToNodes` + `AddPendingParameterMapProperty` + `SetModuleRIPParameters` 已被 commits `32915d1` + `0d44ecb` + `5d3da4f` + `3fb8a7c` 整体删除（`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Tests/ModulePropertyWriterTest.cpp:102-130` 4 个 `TestFalse` 守卫确保 `LLMVFXGenerator.h` 0 出现这 4 个 symbol）。v3 走 `FModulePropertyWriter::SetProperty` 在 module 节点 build-time 直接 inline 写入 `UEdGraphSchema_Niagara::TrySetDefaultValue` 写 module input pin default value，**根本不再用 InputMap / RapidIterationParameters / SetRapidIterationParameter** 任何中间机制。InputMap / RIP 保留**仅**给 `User.*` 系统级参数（`SetUserParameters` 路径）。

**症状对照表**（v2 vs v3）：

| 症状 | v2 解释（fossil） | v3 真相 |
|------|-------------------|---------|
| 粒子"完全没动" / runtime 速度 0 | "RIP 写到错误 script slot" | pin default value 已 inline 写入 node。问题多半是 actor.NiagaraComponent.Asset 没绑（见下方配套坑）或 `User.*` 参数未透传 |
| AddVelocity module 在 stage 路由正确但读 0 | "RapidIterationParameters 4-slot iteration bug" | v3 没这路径。重新跑 `vfx generate` 即可（pin default 是 build-time 写入，runtime 不再依赖 RIP） |
| Niagara 编译时报 "Failed to convert default value 'X' to type Y" | n/a | Stage 3 PostCompileCollector 捕获 → 透传到 `Result.NiagaraCompileErrors` → LLM-facing error 行 |
| vfx generate 输出 "白色粒子垂直下坠" | n/a | actor.NiagaraComponent.Asset 没绑（fallback 用了默认 placeholder）。**配套坑见下方** |
| vfx generate 输出 "粒子全白"（DSL `Particles.Color` / `ScaleColor` 淡出 / CustomHLSL 色彩动画全部不生效，但资产已绑、编译 0 错） | n/a | Update 链**尾**被隐式追加了引擎 `Color` 模块（`/Niagara/Modules/Update/Color/Color`，语义 = Directly sets Particles.Color，默认 LinearColor 白），每帧把 `Particles.Color` 覆写成白。**2026-12-01 定案且修复已落地：取消隐式 Color 注入**（`ApplyDefaultTemplateInPlace` 与 `FLLMVFXDefaultTemplate::CreateStandard/CreateBurst` 均已不再带 Color，回归测试 `LLMVFXImplicitColorTest.cpp`）；显式写 `Color` 仍支持（覆盖语义自负），淡出走 `ScaleColor`。Stage 3 / `vfx inspect --doctor` 判不出这个病（编译期零报错）—— 见 `references/llmvfx-missing-updateage-waterfall-2026-09-25.md` 顶部更正条 |
| vfx generate 日志尾部恒 `Save gate: Defer`（交互编辑器里资产永远不落盘） | n/a | 等待环没有驱动资产编译管理器 —— Niagara 异步编译的完成信号要靠 `FAssetCompilingManager::Get().ProcessAsyncTasks(true)` 排空 GameThread 队列；不调用它则环永远等不到编译完成（预算也已从 30s 提到 120s）。**2026-12-01 修复已落地**（`LLMVFXGenerator.cpp` 的交互态分支 + `LLMVFXCompileSaveGateTest.cpp` 源码守卫） |
| CustomHLSL 里 `User.*` 颜色参数到 shader 变成 `float4(0,0,0,0)`（全黑/全透明） | n/a | `Vector4`(=FVector4f) 被按 LinearColor 写成了 `R=.. G=.. B=.. A=..`，被静默丢弃、pin 保持零值。**2026-12-01 修复已落地**：`Vector4` 用 `X=.. Y=.. Z=.. W=..`，`Color` 用 `R=.. G=.. B=.. A=..`（`FLLMVFXCustomHLSLValueFormatTest.cpp` 守卫） |
| CustomHLSL 编译报 "branch_flatten_temp has no valid offset" / "Component selction_result of variable selction_result has no valid offset" | n/a | 粒子属性在**动态 if/else 分支内**被写 → Niagara VectorVM 无法把分支内的值合并回分支外。**向量属性写不要放进动态分支，需要分支语义就用无分支 step/lerp**（2026-12-01：移除隐式 `Update/Color/Color` 后颜色写变"活"，此前被死代码消除掩盖的旧写法才暴露；相关资产已改）。**注意触发条件是分支、不是分量写本身** —— 分支外的 `Particles.Position.x = ...` 实测 0 错 |

**v3 canonical API 路径**（`Plugins/LLMVFX/Source/LLMVFXEditor/Private/LLMVFXGenerator.cpp` 实际 1636 行 — [tool-fix-148 2026-06-29] line drift: 原 doc `1565` 是 09421a9 refactor 之前的 fossil, 经多次 commit 累积 +71 行 growth, `wc -l` 现在 1636）：
- 公开入口：`GenerateFromJson` / `GenerateFromFile` / `GenerateFromDefinition` / `Generate`（4 个 1:1 verified `grep '^(FLLMVFXGenerateResult|bool|FString) ULLMVFXGenerator'`）
- 内部：`BuildEmitters` → `AddModulesToEmitter`（替代 v2 `RouteAndBuildModules`）→ `AddModule` → `FModulePropertyWriter::SetPropertyCheckedBySpec`（`Private/Builders/StandardModuleBuilder.cpp` inline 调 — 行号随重构漂移，按函数名 grep 定位；[tool-fix-148 2026-06-29] path+line 双修正: 原 doc `StandardModuleBuilder.cpp:180` 是 09421a9 refactor 之前的 fossil, 文件已重组到 `Private/Builders/StandardModuleBuilder.cpp`, 跟 ModulePropertyWriter line drift 同期 pattern）
- Module 路由：`DetermineScriptPhase`（`Private/Core/LLMVFXModuleRegistry.cpp:995-1080` 实际位置 — [tool-fix-148 2026-06-29] path+line 双修正: 原 doc `LLMVFXModuleRegistry.cpp:995-1079` 是 09421a9 refactor 之前的 fossil, 文件已重组到 `Private/Core/LLMVFXModuleRegistry.cpp`, end-of-function 从 L1079 修正为 L1080 因末尾加 `}` 注释 `// === Default: Unknown ===`）通过 path rule（不是 v2 substring match）把 module 分配到 Spawn/Update/EmitterUpdate 阶段
- L3 spec 路径：`FLLMVFXModuleSpec::InlinePinOverrides`（v3 plan）允许 override per-module 默认行为
- CVar：`LLMVFX.Generator.StrictInline=1`（默认）— missing pin 报 `LLMVFX_ERROR` 强制 abort emitter；`=0` 改 `LLMVFX_WARN`（escape hatch，**不推荐**）

**Stage 3 PostCompile 验证**（`vfx generate` 内置，新功能）：
- 入口：`FLLMVFXPostCompileCollector::Collect`（`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Preflight/FLLMVFXPostCompileCollector.cpp:88` — [tool-fix-136 2026-06-29] line drift: 原 doc `:54` 是 fabrication（v3 baseline fcf1677 时 L23, 从未在 L54）, 经 72de4b9 (capture window 扩展) L81 → a52d67e L81 → a26a1c8 L89 (manual pin validation +370 行) → 96ecacc L88 (dedup +149 行) → 当前 L88）
- 行为：`RequestCompile` + `WaitForCompilationComplete` 同步触发 Niagara VM 编译，harvest `FNiagaraCompileEvents` → 翻译成人话（`TranslateNiagaraEventMessage` 4 个 regex 改 LLM-friendly form）→ dedup by `(RuleId, Script, Message)` 跟 Stage 1+2 已知 diag 避免重复
- 启用：`LLMVFX.Stage3.PostCompileValidation=1`（默认，0 关闭）
- 入口 fallback：`EnumeratePinValidationIssues`（`Public/Preflight/FLLMVFXPostCompileCollector.h:115` 手动遍历 `UNiagaraNodeFunctionCall`（input pin type/enum validation）— 因为某些 module-graph 编译错误（type mismatch）通过 `UE_LOG(LogNiagaraEditor)` 触发在 `FOutputDevice` capture window 关闭**之后**发出，必须 walk 内存状态直接 surface。**注意**：`UNiagaraNodeStaticSwitch` resolution walk 已于 [tool-fix-138 2026-06-29 / commit 5414e95] 移除（NiagaraNodeStaticSwitch.h 在 NiagaraEditor/Private 非 public include path），StaticSwitch 错误由 asset validation pass 单独 surface，不在 Stage 3 内 walk。详见 `FLLMVFXPostCompileCollector.cpp:309-312` `StaticSwitch resolution is intentionally NOT checked` 注释 + `:856-866` removed code block — [tool-fix-148 2026-06-29] path+line 双修正: 原 doc `PostCompileCollector.h:110` 是 09421a9 refactor 之前的 fossil, 文件已重组到 `Public/Preflight/FLLMVFXPostCompileCollector.h`, EnumeratePinValidationIssues 声明从 L110 漂移到 L115）
- Timeout：`TimeoutSeconds=5.0`（`Public/Preflight/FLLMVFXPostCompileCollector.h:73`）

**vfx generate 输出格式**（v3 实际）：
- 成功：`Generated {AssetPath} (emitters=N, modules=M, renderers=R)` — 跟 v2 相同
- Stage 1 preflight 阻断：`Preflight: N error(s) found, generation aborted` + `R.JsonOutput` 含 `data.preflight.stage1` 数组
- Stage 2 auto-fix：尾部追加 `[preflight stage2: N auto-fixes applied]\n  - inserted <ModuleName> in <EmitterName> (<Reason>)\n  - reordered N modules in <EmitterName> (<Reason>)`
- Stage 2 diag：尾部追加 `[preflight stage2: N diag(s) (E err, W warn)]`
- Stage 3：尾部追加 `[preflight stage3: N diags, Xms]`
- Niagara compile error：尾部追加 `[niagara compile: E errors, W warnings]`
- Fatal Stage 3 error 阻断：`{原 message} [blocked by Stage 3: N compile error(s)]`

**配套坑**：`vfx generate` **不会自动绑 actor.NiagaraComponent.Asset**（Asset 保持 null）。PIE 完全无效果时检查（`{name}` 换成你实际的系统名与资产名）：
```bash
set /Actor/{name}/NiagaraComponent0/Asset /Game/{name}.{name}
```
（v3 仍保留此限制 — VfxGenerateCommand.cpp 仅生成 UNiagaraSystem 资产，不修改任何 actor 绑定。LLM 应在生成后用 `llm-shell` `set` 命令显式绑定。）

**绕开 v3 模块路由/属性问题的现代方法**（替代 v2 的 `particleAttributes` SetVariables 节点 workaround）：
- 优先用 `FModulePropertyWriter::SetProperty` 在 inline 阶段直接写 module pin default（自动 dedup 走 L3 spec）
- CustomHLSL 仍可走 `particleAttributes` 写 `Particles.Velocity` 兜底（`SetVariables` 节点 Spawn 阶段正确写 attribute，**这是 v2/v3 都成立的兜底**，不要跟 v2 fossil 一起抛弃）

## 参考文件

相关参考：
- [`../references/llmvfx-module-category-fix.md`](../references/llmvfx-module-category-fix.md) — Parser 覆盖 category（已修）
- [`../references/llmvfx-preflight-w10-w14-complete-2026-06-04.md`](../references/llmvfx-preflight-w10-w14-complete-2026-06-04.md) — Stage 2/3 完整实施记录（5 PRs + 18 commits）
- [`../references/llmvfx-preflight-w22-niagara-compile-parity-2026-06-04.md`](../references/llmvfx-preflight-w22-niagara-compile-parity-2026-06-04.md) — W22.5 TranslateNiagaraEventMessage 4 个 regex
- [`../references/llmvfx-velocity-rip-slot-mismatch.md`](../references/llmvfx-velocity-rip-slot-mismatch.md) — [v2-fossil, deleted by 32915d1] Generator RIP slot 路由错（**仅作历史参考**，v3 已整体替换）
