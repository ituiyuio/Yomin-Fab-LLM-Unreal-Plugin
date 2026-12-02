---
name: llmvfx-module-category-fix
description: LLMVFX Parser bug - CustomHLSL wrongly overridden to Update category
type: reference
originSessionId: current
---

# LLMVFX 模块 Category 覆盖 Bug 修复 (2026-05-08)

## 问题

当用户在 `spawnModules` 数组中放置 CustomHLSL 模块时，解析器会错误地将其覆盖为 `Update` category。这是因为：

1. `ParseModule()` 初始化 `Category = DefaultCategory`（正确）
2. 但 `ResolveModuleType()` 找到 CustomHLSL 后会**无条件**覆盖 `Category = ModuleMeta.Category`
3. `ParseAndCorrectModules` lambda 再次覆盖

导致 CustomHLSL 被放到 Update stage，但它使用的 `NormalizedAge`/`Time`/`DeltaTime` 变量在 Spawn stage 不可用。

## 修复

**文件**: `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXParser.cpp`

### 修复 1: ParseModule() 函数体

文件路径 source-of-truth: `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXParser.cpp`（ParseModule 整体在 `Private/Core/` 下，行号会随重构漂移，用函数名 grep 定位）。
```cpp
// Before (BUG):
ModuleDef.Category = ModuleMeta.Category; // 无条件覆盖！

// After (FIXED):
// Only use registry for ScriptPath; preserve Category set by DefaultCategory or explicit JSON field
ModuleDef.ScriptPath = ModuleMeta.ModulePath;
```

### 修复 2: ParseAndCorrectModules() lambda
```cpp
// Before (BUG):
FLLMVFXModuleMeta ModuleMeta;
if (ResolveModuleType(ModuleDef.ModuleType, ModuleMeta))
{
 ModuleDef.Category = ModuleMeta.Category; // 再次覆盖！
}

// After (FIXED):
// 直接使用 ParseModule 返回结果，不覆盖
OutModules.Add(ModuleDef);
```

## 验证

- LiveCoding 编译成功，无编译错误或警告
- 验证方式：把 CustomHLSL 放在 .llmvfx 的 `spawnModules` 里重新生成，确认该模块落在 Spawn stage（而不是 Update），且能取到 `NormalizedAge`/`Time`/`DeltaTime`

## 影响

此修复后，用户在 .llmvfx 文件的 `spawnModules` 中放置 CustomHLSL 将正确解析为 Spawn category，可以访问 `NormalizedAge`/`Time`/`DeltaTime` 变量。
