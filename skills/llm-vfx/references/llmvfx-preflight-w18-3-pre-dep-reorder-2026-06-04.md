---
name: llmvfx-preflight-w18-3-pre-dep-reorder
description: LLMVFX W18.3 pre-dep ordering auto-reorder — L1 fallback TFunction pattern + 关键架构决策(post-dep/pre-dep 源不同)
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# LLMVFX W18.3 Pre-dep Ordering Auto-reorder

**完成日期**: 2026-06-04 | **Plan**: LLMVFX stage2-real-and-coverage v2 方案 (W18.3 段)

## 核心架构: L1 fallback TFunction pattern

`FLLMVFXModuleDepInspector` 不直接依赖 `ULLMVFXModuleRegistry`,而是通过
`SetL1Fallback(TFunction<const FLLMVFXModuleSpec*(const FString&)>)` 注入查
找函数。生产代码 (LLMVFXGenerator::AddModulesToEmitter) 把
`ULLMVFXModuleRegistry::ResolveModuleMeta` 作为 fallback 传入。这样 Inspector
保持纯函数,可在测试里替换为 mock (`MockSpecLookup` 静态 TMap)。

**Why**: Inspector 不应反向依赖 Registry (避免循环依赖 + 让单测可替换)。
TFunction 是 UE 里最轻的解耦手段,比 IInterface 或 callback 对象都简单。

**How to apply**: 任何 Stage 2 inspector / rule engine 需要查 spec 时,都走
`Inspector.SetL1Fallback([](Name) { return Registry::ResolveMeta(Name); })`。
新增的 inspector / collector 沿用同样 pattern,不要写直接 #include Registry
的头。

## 关键发现: L3 (SpecStore) 单独不够

W18.3 第一版 Inspector 只查 `SpecStore->Resolve()` (L3),但 ScaleSpriteSize
BySpeed 等 engine module 在 L3 没有 override,pre-dep 数据走 L1 cache
(AssetRegistry 扫出来的 `GEngineModuleCache`)。**L3 单独不能支撑 pre-dep
detection**。

**Why**: L3 是用户 override 表,只有显式写过的 module 才有 entry。L1 才是
"全 universe"的真源。

**How to apply**: 任何 pre-dep 查表都先尝试 L1 (走
`ULLMVFXModuleRegistry::ResolveModuleMeta` 走 L3 > L2 > L1 chain 含
MergeWith),L1 都没有时再走 SpecStore fallback。W18.3 之前对 post-dep 没用
L1 是因为 post-dep 用 hardcoded KnownPostDeps 测试 seam。

## Pre-dep 数据源

Niagara 5.7 真实数据:`UNiagaraScript::GetLatestScriptData()->RequiredDependencies`
(类型 = `ENiagaraModuleDependencyType::PreDependency`)。通过 helper
`ULLMVFXModuleRegistry::ReadPreDepsFromScript(UNiagaraScript*)` 抽取,L1
discover 时灌到 `FLLMVFXModuleSpec::PreDeps` 字段。

**不要**用 L3 用户写的 `preDeps` 字段(L3.llmvfxspec 里有,但**不
是 source of truth** — 只是 hint,用于 L1 cache 还没 populate 时的快速 path)。
L1 populate 后以 L1 为准。

## W18.2 vs W18.3 设计差异

| 维度 | W18.2 post-dep | W18.3 pre-dep |
|------|---------------|---------------|
| 数据源 | Hardcoded `KnownPostDeps` 测试 seam | `UNiagaraScript::RequiredDependencies` (PreDependency) |
| 缓存层 | L3 only (无 L1 需求) | L1 cache 必需 (engine modules 都在 L1) |
| 实现路径 | `CheckAndAutoFix` Step B (inline) | 独立 `CheckAndAutoFixPreDepOrder` |
| Reorder action | Reason="post-dep order" | Reason="pre-dep order" |
| 共用工具 | `FLLMVFXTopologicalSort` (Kahn) | 同样 (Kahn, 但走反向边) |

**Why 分离**: post-dep 数据是测试 seam 级别可控的,pre-dep 必须接 Niagara
5.7 真实 API,两者时机/数据流不同。W18.3 follow-up 加 L1 fallback 是
late discovery,不是设计遗漏。

## 用户痛点

某个 emitter 的 Niagara 编译警告:
> "The module has unmet dependencies. The following pre-dependency is
> not met: SolveForcesAndVelocity; Move module ScaleSpriteSizeBySpeed
> After SolveForcesAndVelocity"

ScaleSpriteSizeBySpeed 读 `particles.Position`,需要
SolveForcesAndVelocity 先把 Velocity 积分到 Position。W18.3 后 vfx
generate 自动 reorder,输出形如 `[preflight stage2: 1 auto-fixes applied] +
reordered N modules in <EmitterName> (pre-dep order)`。

## bPreserveUpdateOrder 行为

镜像 W18.2 post-dep 行为:user 设 `bPreserveUpdateOrder=true` 跳过 reorder,
发 `module_dep_locked` Warning diag。Cycle 报 `module_dep_cycle` Error。

## 回归 fixture

下面是**占位路径**，表示"本地自备的 pre-dep 违规 fixture"——本技能不附带任何 fixture
资产，你需要在自己的工程里放一份等价文件（`ScaleSpriteSizeBySpeed` 排在 `Solve` 之前）：

`<project>/Content/VFX/<Fixture>.llmvfx`

配合 3 个新单测
(FLLMVFXModuleDepInspectorTest.cpp): simple reorder / lock / cycle。

**How to apply**: 未来 Niagara API 升级时 (5.8+) 先跑这个 fixture + 3 个
单测验证 pre-dep detection 仍然工作。UNiagaraScript::RequiredDependencies
字段名若改,要同步更新 ReadPreDepsFromScript helper。

## 后续 W19+ 关联

W19.1 引入 `bPreserveUpdateOrder` 字段。W19.2 引入 L1 cache 自动失效
(Niagara script 修改时 OnObjectModified hook)。W18.3 的 L1Fallback 走
ResolveModuleMeta,会自动吃到 W19.2 的 invalidation。
