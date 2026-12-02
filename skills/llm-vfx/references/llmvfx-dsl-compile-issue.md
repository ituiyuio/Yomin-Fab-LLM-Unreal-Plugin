---
name: llmvfx-dsl-compile-issue
description: LLMVFX DSL compile error with CustomHLSL module in Spawn stage
type: reference
originSessionId: 1b49b5b0-36ec-479b-bf59-62f75c514cfe
---

# LLMVFX DSL 编译错误 (2026-05-05)

## 问题

VFX DSL 文件中的 `CustomHLSL` 模块导致 Niagara 编译失败：
```
[ExplosionCore][Spawn] The Vector VM compile failed.
'NormalizedAge' undeclared
'Time' undeclared
'DeltaTime' undeclared
[Debris][Spawn] Cannot use variable in custom expression: Particles.Rotation
```

## 根因分析

LLMVFX 解析器中有一个 bug：CustomHLSL 模块在 Schema 中注册为 `category: "Update"`，但解析器的 `ParseAndCorrectModules` 函数会**覆盖**用户在任何数组（spawnModules/updateModules）中的意图。

```cpp
// LLMVFXParser.cpp:349-372
auto ParseAndCorrectModules = [this](..., ELLMVFXModuleCategory ExpectedCategory)
{
 for (const TSharedPtr<FJsonValue>& ModuleValue : JsonModules)
 {
 FLLMVFXModuleDefinition ModuleDef = ParseModule(ModuleObj, ExpectedCategory);
 if (ModuleDef.IsValid())
 {
 // Try to get correct category from Registry
 FLLMVFXModuleMeta ModuleMeta;
 if (ResolveModuleType(ModuleDef.ModuleType, ModuleMeta))
 {
 ModuleDef.Category = ModuleMeta.Category; // BUG: 覆盖了用户的意图
 }
 OutModules.Add(ModuleDef);
 }
 }
};
```

## 受影响范围（2026-05-05 当时）

当时受影响的是项目内容目录下的若干份 `.llmvfx` 定义（位于 `/Game/VFX/` 一类内容路径），全部命中同一个触发条件。逐条资产清单属于项目内部资产台账，此处不复列——**判定触发条件不依赖清单**，只需看下面这一条。

> **⚠️ 更正注记（不改写 2026-05-05 当时事实，只标注现况）**
>
> 上面那批资产此后经历过重命名 / 迁移 / 退役，今天按原路径去找文件会落空。
> 但结论不变：**触发条件是 `CustomHLSL` 被放进 `spawnModules`**（或解析器按 schema 把 CustomHLSL 判成 `Update`、用户却放在 `spawnModules`），命中即编译失败，与具体资产无关。

## 修复方向（历史，已落地）

在 `LLMVFXParser.cpp` 的 `ParseAndCorrectModules` lambda 中，不应该无条件覆盖 `Category`。应该只在用户没有明确指定时才覆盖。

## 状态（历史）

VFX DSL 文件存在但编译失败。代码中已添加 VFX 集成逻辑（使用 UParticleSystem）。

> **2026-12-01 复核**：上面描述的 parser 缺陷在**当前源码里已不存在** ——
> `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXParser.cpp:350-366` 的 `ParseAndCorrectModules` lambda
> 现在只做 `ParseModule` + `OutModules.Add`，**已无 `ResolveModuleType` / `ModuleMeta.Category` 的无条件覆写**
> （Category 不再被注册表覆盖）。故「修复方向」一节按历史读；本条不再描述当前 parser 行为。
