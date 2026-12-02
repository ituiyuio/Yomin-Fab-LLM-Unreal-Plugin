---
name: llmvfx-v12test3-real-root-cause
description: LLMVFX 2026-06-03 firework 不散射的根因演化:从"模块不存在"到"用户写的模块名错"到最终"AddVelocityInCone 在 L3 spec 中可用"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

> **[tool-fix-118 2026-06-28] v2 fossil**: `SetModuleNodePropertyDirectly` 函数 + `[RIP-WRITE] ParticleUpdate.RIP` 日志格式 + `AddPendingParameterMapProperty` API 全部 v2 RIP-based path 已被 v3 refactor 整体替换 — commit 32915d1 `delete v2 fossil paths` + 5d3da4f `strip InputMap injection` + 3fb8a7c `remove obsolete SpawnRate InputMap backup`。v3 inline-first 路径通过 `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp` — 行号随重构漂移,按函数名 grep 定位) 在 module node 上 inline 写 pin default value,根本不再 emit `[RIP-WRITE] ...` 日志(改用 `[FModulePropertyWriter::SetProperty: wrote pin 'X' on module 'Y' = 'Z']`)。`SetModuleNodePropertyDirectly` 在 Plugins/LLMVFX/Source/ grep 0 hits。本文为历史 forensic record (originSessionId e1ddc657),保留作为 v2 firework 散射根因演化分析参考,LLM grep `SetModuleNodePropertyDirectly` 在 Plugins/LLMVFX/Source/ 会得到 0 hits (silent fail)。

# 2026-06-03 径向散射根因演化

## 三个阶段误解与真相

### 阶段 1: 早期记忆(已部分修正)
"AddVelocityInCone/Gravity 不存在,模块被静默丢弃" — **这个结论错了一半**:
- ❌ `Gravity` 确实不存在(应写 `GravityForce`)
- ✅ `AddVelocityInCone` **存在** — 在 L3 spec `ModuleSpecs.llmvfxspec` 第 16-24 行注册
- L3 spec inputDefaults 写了 `Particles.Velocity` 和 `Emitter.ConeAngle`,L3 spec notes 写错路径(原本 /Update/Velocity/ 实际 /Spawn/Velocity/)

### 阶段 2: 用户看到的拱桥
- 用户说:"我看到的测试 NS 是拱桥形状的光条"
- 真相:早期 .llmvfx 用了**单方向** `AddVelocity` (velocity 400,0,200) + `GravityForce` — 几何上必然是抛物线 arch
- 单方向 AddVelocity 的 fallback path 是 `/Niagara/Modules/Spawn/Velocity/AddVelocity.AddVelocity`,velocity 真的生效,但**只朝一个方向**

### 阶段 3: 真正修复(commit 2cfb3bc)
测试 .llmvfx 改用:
- `AddVelocityInCone` (radial scatter 关键模块) — 通过 L3 spec 解析,RIP 写入成功
- `ConeAngle=90` (90° 半角,接近半球散射)
- `Velocity=(500,0,200)` (水平偏上方向)
- `GravityForce` (Update stage,带重力回落)
- `Lifetime=5.0` (延长存活时间)

## 关键日志信号(无需再用)
```
[LogLLMVFXEditor] Parser Warning: Property 'SpawnRate' not found in module 'SpawnRate' inputs
```
**这是误报警告**。Niagara 5.7 的 SpawnRate/AddVelocityInCone/GravityForce 模块都用 InputMap(ParameterMap pattern),
不是直接 pin。L3 spec 解析后 L2 StandardModuleBuilder 会把 property 注入到 ParameterMap(走 RIP),不是直接 pin 写入。
日志里 "SetModuleNodePropertyDirectly: Property 'SpawnRate' not found on module 'SpawnRate'" 是另外一条 codepath 的 warning,
不影响 RIP 写入。

实际 RIP 写入成功的证据:
```
[RIP-WRITE] ParticleUpdate.RIP Constants.TestEmitter.SpawnRate.SpawnRate = (set value)
[RIP-WRITE] ParticleUpdate.RIP Constants.TestEmitter.AddVelocityInCone.Velocity = (set value)
[RIP-WRITE] ParticleUpdate.RIP Constants.TestEmitter.AddVelocityInCone.ConeAngle = (set value)
[RIP-WRITE] ParticleUpdate.RIP Constants.TestEmitter.GravityForce.Gravity = (set value)
```

PIE 视觉验证:特效 actor 在 (0, 100, 300) 时不可见(在 top-down camera 视锥外),移到 (-300, 100, 200) 后粒子清晰可见并径向分散。

## 仍遗留的次要问题
1. `Module NOT FOUND in graph!` 在 "AfterAddModules" 阶段出现,但 vfx export 之后所有模块都在 graph 里 — 这是 LLMVFXGenerator 内部 validation 时序 bug,不影响最终结果
2. `Parameter Store` 里有重复 `SpawnRate` 和 `Emitter.SpawnRate` — 不影响运行
3. "ValidatePropertyAgainstMeta" 对 L3 spec 模块返回 Inputs=empty(L3 spec 不填 Inputs) — false-positive warning

## 阶段 4 补充:L3 spec loader 路径 bug(2026-06-03)

**根因**:L3 spec 编辑无效是因为 `FLLMVFXModuleSpecStore::LoadDefaultSpecFile` 只看 `ProjectContentDir/Schemas/`,
但 spec 文件实际在 `Plugins/LLMVFX/Content/Schemas/`(plugin 自带默认),所以**根本就没加载**。
Serializer 的 `addvelocity` substring 匹配 fallback 把 `AddVelocityInCone` 错误地路由到 ParticleUpdate,
原本的拱桥 arch 实际上是单方向 velocity 在 update stage 持续推进造成的视觉效果。

**修复**(LLMVFXModuleSpecStore.cpp / FLLMVFXPreflightRuleEngine.cpp):
- 引入**分层配置模式**(与 FLLMVFXModuleSpecStore 一致):
 - Layer 1: Plugin default — `Plugins/LLMVFX/Content/Schemas/ModuleSpecs.llmvfxspec`
 - Layer 2: Project override — `<Project>/Content/Schemas/ModuleSpecs.llmvfxspec`
- 用 `IPluginManager::Get().FindPlugin(TEXT("LLMVFX"))->GetBaseDir()` 拿 plugin 根路径
- Project 文件的 `moduleOverrides` / `categoryOverrides` 按 moduleName **per-key 覆盖** plugin 默认
- `discoveryPathGlobs` 是**并集**
- 任意一层缺失都非致命,只 warning 不 fatal
- `FLLMVFXPreflightRuleEngine::LoadRulesFromJson` 同步改成同样模式(虽然当前 rules 仍从 built-in 派生)

**验证日志**:
```
[LogLLMVFXEditor] FLLMVFXModuleSpecStore: loaded <N> globs, <M> module overrides,
 <K> category overrides (plugin=hit, project=absent)
[LogLLMVFXEditor] ResolveScriptPhase: Module 'AddVelocityInCone' → ScriptPhase=1 (L3+L1 hit)
```
L3 spec 真正加载后,`AddVelocityInCone` 通过 L3 路由到 ParticleSpawn(原本应该的 stage),
而不是被 Serializer 的 hardcoded fallback 误归到 ParticleUpdate。

**PIE 视觉验证**:
- 特效 actor @ (-200, 0, 200),player @ (-400, 0, 200),距离 200 units
- 3s 后看到:顶部 bright burst + 多个橙色粒子散落四周(部分上升,部分下落,部分侧向)
- 这就是 `AddVelocityInCone` ConeAngle=90° half-angle 半球散射
- 同时测试多 emitter patchwork 在相同位置也看不到散射粒子 — 证明是 camera framing 问题
 而不是 emitter bug

**How to apply**:
- 任何 LLMVFX 资源文件解析器/加载器都要用**分层配置模式**:plugin default + project override
- 用 `IPluginManager::Get().FindPlugin(...)` 拿 plugin 根路径,**不要 hardcode** `../../../Plugins/`
- 验证 L3 spec 是否真的加载:在 `LoadDefaultSpecFile` 末尾加 `UE_LOG` 输出 count,重启编辑器看 LogLLMVFXEditor
- L3 spec 没生效时,先看 `ResolveModuleScript` / `ResolveScriptPhase` 的 log:有没有 `L3+L1 hit` 还是 `Unknown` 走 fallback
- 验证 radial 视觉:特效 actor 要放在 player 视野内(200-400 units 距离,不要放在 400+ units 外,
 否则 top-down camera 不一定 framing 到)
- 重要 commit:4435898 修复 L3 spec loader 路径

**修复**(LLMVFXModuleSpecStore.cpp / FLLMVFXPreflightRuleEngine.cpp):
- 引入**分层配置模式**(与 FLLMVFXModuleSpecStore 一致):
 - Layer 1: Plugin default — `Plugins/LLMVFX/Content/Schemas/ModuleSpecs.llmvfxspec`
 - Layer 2: Project override — `<Project>/Content/Schemas/ModuleSpecs.llmvfxspec`
- 用 `IPluginManager::Get().FindPlugin(TEXT("LLMVFX"))->GetBaseDir()` 拿 plugin 根路径
- Project 文件的 `moduleOverrides` / `categoryOverrides` 按 moduleName **per-key 覆盖** plugin 默认
- `discoveryPathGlobs` 是**并集**
- 任意一层缺失都非致命,只 warning 不 fatal
- `FLLMVFXPreflightRuleEngine::LoadRulesFromJson` 同步改成同样模式(虽然当前 rules 仍从 built-in 派生)

**验证日志**:
```
[LogLLMVFXEditor] FLLMVFXModuleSpecStore: loaded <N> globs, <M> module overrides,
 <K> category overrides (plugin=hit, project=absent)
[LogLLMVFXEditor] ResolveScriptPhase: Module 'AddVelocityInCone' (type='AddVelocityInCone')
 → ScriptPhase=1 (L3+L1 hit)
```
L3 spec 真正加载后,`AddVelocityInCone` 通过 L3 路由到 ParticleSpawn(原本应该的 stage),
而不是被 Serializer 的 hardcoded fallback 误归到 ParticleUpdate。

**How to apply**:
- 任何 LLMVFX 资源文件解析器/加载器都要用**分层配置模式**:plugin default + project override
- 用 `IPluginManager::Get().FindPlugin(...)` 拿 plugin 根路径,**不要 hardcode** `../../../Plugins/`
- 验证 L3 spec 是否真的加载:在 `LoadDefaultSpecFile` 末尾加 `UE_LOG` 输出 count,重启编辑器看 LogLLMVFXEditor
- L3 spec 没生效时,先看 `ResolveModuleScript` / `ResolveScriptPhase` 的 log:有没有 `L3+L1 hit` 还是 `Unknown` 走 fallback

## How to apply
- 写 .llmvfx 时**用 `AddVelocityInCone` 做径向**,不要写 `AddVelocity` (会变单方向 arch)
- ConeAngle 是**半角** (90° = 半球散射,不是全角)
- top-down camera 看径向散射需要:特效 actor 移到 camera 视锥内 (近 player 100-300 units 内)
- 看 PIE 前必须 `vfx compile` 强制重编译,否则可能用 cached 空 state
- L3 spec 的 `moduleOverrides` 数组中可以加更多模块的 metadata(inputDefaults 是给 RIP 写入用的)
- 任何 LLMVFX 资源/规则/数据文件 loader 都用**分层配置模式**(plugin + project,project wins on key conflict)

Related: [[llmvfx-preflight-pr1-pr2-deferred-2026-06-03]], [[llmvfx-emitter-exposed-params-fix]]

