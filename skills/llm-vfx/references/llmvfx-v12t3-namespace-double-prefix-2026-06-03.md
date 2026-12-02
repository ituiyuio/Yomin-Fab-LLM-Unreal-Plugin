---
name: llmvfx-v12t3-namespace-double-prefix
description: "LLMVFX 2026-06-03 真正\"不炸开\"根因第三层: L2 ApplyPendingParameterMapProperties 硬编码 `Emitter.` 前缀,跟用户 .llmvfx 已写的 Emitter./Particles./Module. 撞车 → System ExposedParameter 出现 `Emitter.Emitter.ConeAngle` 双前缀,module InputMap 找不到"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

> **[tool-fix-118 2026-06-28] v2 fossil**: `ApplyPendingParameterMapProperties` 整个函数 + LLMVFXGenerator.cpp:2563 `FString::Printf(TEXT("Emitter.%s"))` 已被 v3 refactor 整体删除 — commit 32915d1 `delete v2 fossil paths`。v3 inline-first 路径通过 `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp` — 行号随重构漂移,按函数名 grep 定位) 配合 NiagaraSchema reflection-based pin lookup 处理标准 namespace 前缀 (`Emitter.` / `Particles.` / `Module.`),根本不再用 `Emitter. + Property` 硬拼接模式。line 2563 实际 line past EOF 927 (file 现 1636 行 — [tool-fix-148 2026-06-29] line count drift: 原 doc `1708` 是 09421a9 多次 commit 累积之前 fossil)。本文为历史 forensic record (originSessionId e1ddc657),保留作为 v2 阶段双前缀 bug 根因分析参考,LLM grep `ApplyPendingParameterMapProperties` 在 Plugins/LLMVFX/Source/ 会得到 0 hits (silent fail)。

# 2026-06-03 真炸开 - 第三层根因

## 演化路径回顾

1. **第一层 (昨天)**: 模块根本不存在 — L3 spec loader 只看 ProjectContentDir,plugin default 永远不加载,ResolveModuleScript 返回 nullptr,模块静默丢弃
2. **第二层 (今天)**: Serializer 硬编码 `Contains("addvelocity")` 子串匹配,AddVelocityInCone 被误归到 Update stage (commit c90b6db 修复)
3. **第三层 (本 commit)**: L2 ApplyPendingParameterMapProperties 硬编码加 `Emitter.` 前缀,user 写 `Emitter.ConeAngle` 就变成 `Emitter.Emitter.ConeAngle`,module InputMap 找不到自己值(commit f73290e)

## 第三层根因细节

LLMVFXGenerator.cpp:2563 旧代码:
```cpp
FName VarName = FName(*FString::Printf(TEXT("Emitter.%s"), *PropertyName));
```

3-segment key 解析时(`Emitter.ModuleType.Property`):
- EmitterName = "TestEmitter"
- ModuleTypeName = "AddVelocityInCone"
- PropertyName = "Emitter.ConeAngle" (因为 user 在 .llmvfx 写的就是 `Emitter.ConeAngle`)

然后 `Emitter.` + `Emitter.ConeAngle` = `Emitter.Emitter.ConeAngle`,Niagara module InputMap 找 `Emitter.ConeAngle` miss,fallback 到 L3 spec inputDefaults (ConeAngle=30)。

## 修复

`LLMVFXGenerator.cpp` 加检测:如果 PropertyName 已有 `Emitter.` / `Particles.` / `Module.` 前缀,不再加 `Emitter.`,直接用;否则(裸名)才加 `Emitter.`:

```cpp
FName VarName;
if (PropertyName.StartsWith(TEXT("Emitter."), ESearchCase::IgnoreCase) ||
 PropertyName.StartsWith(TEXT("Particles."), ESearchCase::IgnoreCase) ||
 PropertyName.StartsWith(TEXT("Module."), ESearchCase::IgnoreCase))
{
 VarName = FName(*PropertyName);
}
else
{
 VarName = FName(*FString::Printf(TEXT("Emitter.%s"), *PropertyName));
}
```

## 验证

PIE 截图 (PIE start, T=0):
- 一次性看到粒子呈十字形(AddVelocityInCone ConeAngle=90° 真半球散射生效)
- T+1 / T+2 大多粒子衰减,符合 Lifetime=3 + GravityForce=-300 设计

System ExposedParameter dump (修复后):
```
- Emitter.Color Scale (Type: Vector4f) ✓ 单前缀
- Emitter.ConeAngle (Type: NiagaraFloat) ✓ 单前缀
- Particles.Velocity (Type: Vector3f) ✓ 单前缀
... (全部项都正确)
```

vs 修复前:
```
- Emitter.Emitter.Color Scale (Type: Vector4f) ✗ 双前缀
- Emitter.Emitter.ConeAngle (Type: NiagaraFloat) ✗ 双前缀
- Emitter.Particles.Velocity (Type: Vector3f) ✗ 双前缀(只剩这个没重复前缀)
```

## How to apply

- 任何 L2 "pending ParameterMap properties" 写 System ExposedParameter 的代码,都要先检测 PropertyName 是否有标准 namespace 前缀 (Emitter./Particles./Module./System.),**有就不要再加 Emitter. 前缀**
- 验证方法:vfx generate 后查 `vfx list-params` 输出,如果看到 `Emitter.Emitter.X` 双重前缀,就是这 bug
- 配套:配套 commit c90b6db (Serializer routing) 必须先有,否则 AddVelocityInCone 在 Serializer 被误归 Update stage,后面 L2 namespace 修对也救不回来

**Commit**: `f73290e` (A2 namespace fix) + `c90b6db` (A1 Serializer routing) + `cef1381` (SpawnBurst layout)
**Related**: [[llmvfx-v12test3-real-root-cause]] (第一层: L3 loader 找不到), [[llmvfx-emitter-exposed-params-fix]] (历史错误的修复方向,在 UE 5.7 已不适用)
