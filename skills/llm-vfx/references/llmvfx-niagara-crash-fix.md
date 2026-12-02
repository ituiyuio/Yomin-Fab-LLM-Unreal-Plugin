---
name: llmvfx-niagara-crash-fix
description: "LLMVFX Niagara crash fix: orphan emitter cleanup, bIsInheritable timing, RequestCompile wait"
metadata: 
 node_type: memory
 type: project
 originSessionId: 6e7f806a-2d29-4a06-8714-1e0461cb8c78
---

## LLMVFX Niagara 崩溃修复 (2026-05-22)

**问题**: LLMVFX 生成的 Niagara 系统导致：1) PIE 后编辑器重启崩溃（Array index out of bounds: 0xABABABAB）2) 粒子不渲染直到手动创建发射器刷新

**根因**: LLMVFXGenerator.cpp 中 3 个 bug：

1. **Orphan emitter 泄漏**: `BuildEmitter` 用 `DuplicateObject` 创建 emitter，然后 `AddEmitterHandle` 又复制一份。原始 emitter 从未清理，累积后 GC 回收导致悬空指针。
 - **修复**: `AddEmitterHandle` 后将原始 emitter 移到 TransientPackage 并标记为 Garbage

2. **`bIsInheritable = false` 设置太晚**: 在 `AddEmitterHandle` 之后才设置，但 `AddEmitterHandle` 内部读取此标志决定是否调用 `RemoveParent()`。
 - **修复**: 在 `BuildEmitter` 返回前设置（`AddEmitterHandle` 调用之前）

3. **`RequestCompile` 不等待完成**: 编辑器在半编译状态预览系统，看到过期数据。
 - **修复**: 调用 `WaitForCompilationComplete()`

**Why:** `AddEmitterHandle` 内部复制 emitter 时，原始 emitter 成为 package 中的孤立 UObject。PIE 后 GC 清理这些孤立对象，但其他引用仍指向它们 → 崩溃。

**How to apply:** 任何使用 `DuplicateObject` + `AddEmitterHandle` 模式的地方都需要清理原始对象。Niagara 的 `AddEmitterHandle` 总是创建副本。
