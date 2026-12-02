---
name: llmvfx-preview-invisible-fix
description: "LLMVFX \"particles invisible in preview\" 根因 = BuildEmitters 末尾 RequestCompile 早于第二次 InitializeSystem，导致 system scripts 的 VM 缓存命中无 emitter 版本。修复 = 第二次 InitializeSystem 后用 ForceGraphToRecompileOnNextCheck 清空 hash cache"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

> **v2 fossil — fix 已被 Generator v2 rewrite 撤销**: `ForceSecondCompile` + `ForceGraphToRecompileOnNextCheck` 全部 v2 API 已被 v3 refactor 删除。`ForceGraphToRecompileOnNextCheck` 在 `Plugins/LLMVFX/Source/` grep 0 hits;`ForceSecondCompile` 0 hits。v3 通过 `FModulePropertyWriter` inline-write 跟单次 `CompileNiagaraSystem` 路径 (`LLMVFXGenerator.cpp:CompileNiagaraSystem`) 解决"system scripts VM 缓存命中无 emitter 版本"问题,根本不再需要 force-recompile hack。本文描述的 fix 方向在 v3 已不适用,LLM grep `ForceGraphToRecompileOnNextCheck` / `ForceSecondCompile` 在 `Plugins/LLMVFX/Source/` 会得到 0 hits (silent fail)。

LLMVFX 生成的粒子在编辑器预览里看不到（"no rendering"），手动 create+delete 一个 emitter 后才看见。根因 = 调用顺序 bug。

# 根因（2026-06-01 定位, v2 narrative, fix 已被 Generator v2 rewrite 撤销）

`LLMVFXGenerator.cpp` 旧顺序：

1. `CreateNiagaraSystem` → 第一次 `InitializeSystem`（**空** SystemScriptGraph）
2. `BuildEmitters` → `AddEmitterHandle` 注册 → 末尾 `System->RequestCompile(true)`（v2 时代代码，已随 v3 重构删除）
 - 此时 graph **无** UNiagaraNodeEmitter，但 `RequestCompile(true)` 仍启动编译，缓存了"无 emitter"VM
3. 第二次 `UNiagaraSystemFactoryNew::InitializeSystem` → **重建** graph，**新建** emitter nodes
4. `RefreshFromExternalChanges()` → 只刷 Node 引用，**不**改 compile hash，**不**清 CachedUsageInfo
5. `ForceSecondCompile`（v2 时代代码，已删除）→ 只 force-recompile **emitter** scripts，**不** force-recompile **system** scripts
6. `System->RequestCompile(true)` → 命中第 2 步缓存的"无 emitter"VM

# 关键 API 区别 (v2 narrative)

- `RefreshFromExternalChanges()`: 只刷新每个 Node 的外部引用，**不**变 hash、不清 cache
- `ForceGraphToRecompileOnNextCheck()`: `CachedUsageInfo.Empty()` + `ForceRebuildId = FGuid::NewGuid()`，**强制**下游编译重新发现 emitter

见 `NiagaraGraph.cpp:3821` 和 `NiagaraScriptSource.cpp:164`。

# v2 修复 (已被 Generator v2 rewrite 撤销)

`LLMVFXGenerator.cpp`（v2 时代代码，已删除）: 把 `RefreshFromExternalChanges()` 改为 `ForceGraphToRecompileOnNextCheck()`，针对 system spawn + system update scripts。

# v3 实际修复路径

`LLMVFXGenerator.cpp:CompileNiagaraSystem` (实际函数) + `FModulePropertyWriter` 单次 inline-write (`Private/ModulePropertyWriter.cpp`) 解决 system scripts VM 缓存命中问题。v3 不再分 BuildEmitters + 多次 RequestCompile,而是单次统一编译路径。

# 手动 create+delete 为何能修好 (v2 narrative, 仍有效)

引擎的 `FNiagaraEditorUtilities::AddEmitterToSystem` (NiagaraEditorUtilities.cpp:2110) 流程：
1. `AddEmitterHandle`
2. `RebuildEmitterNodes`（重建 emitter nodes）
3. 触发 `PostEditChange` → `RequestCompile(true)`

第 3 步发起编译时 graph 已正确包含 emitter nodes。VM 含 emitter → 粒子渲染。

# 已知关联

- `llmvfx-module-category-fix.md` — 另一个 LLMVFX parser bug
- 用户视觉症状："预览不渲染" + "手动 create+delete emitter 修复" = `UNiagaraNodeEmitter` 缺失
