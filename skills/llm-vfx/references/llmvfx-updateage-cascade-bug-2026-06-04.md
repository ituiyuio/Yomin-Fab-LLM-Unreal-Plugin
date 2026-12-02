---
name: llmvfx-updateage-cascade-bug-2026-06-04
description: LLMVFX ApplyDefaultTemplateInPlace auto-injecting UpdateAge triggered Niagara engine cascade that silently dropped UpdateAge AND inserted duplicate ParticleState001. Removing the auto-inject + letting engine PIE compile add UpdateAge via default emitter path fixed both.
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# 2026-06-04 ParticleState001 Duplicate Bug 根因与修复

> **[tool-fix-118 2026-06-28] line-past-EOF drift**: `LLMVFXGenerator.cpp:ApplyDefaultTemplateInPlace` 实际位置从 v2 ~L4013 漂移到当前 L1310 (file 从 ≥4013 行 shrink 到 1636 行,差 2377 行 — [tool-fix-158 2026-06-29] line count drift closure: 原 doc `shrink 到 1708 行,差 2305 行` 是 tool-fix-148 之前 fossil, `4013-1636=2377` 重算; 跟 tool-fix-148 修了 llmvfx-parser-debug/SKILL.md:132 同期 pattern 'partial-fix 漏扫 cross-source 锚定', 4 个 references 文件漏扫)。原 line range `~4013-4029` 实际 past EOF。本文 v2 narrative 描述的修复 (移除 UpdateAge auto-inject) 仍正确,但具体 line range 跟 file shrink 不匹配。

## 症状
- 某测试 .llmvfx (0 UpdateAge, 1 ParticleState) regenerate 后 PIE 看到少量白色粒子从中心垂直下坠而不是径向炸开
- 生成的 NS asset graph 在预期 function call 之外**额外多了一个 ParticleState001** (引擎 cascade 注入的副本,自动改名避免冲突)
- ParticleState001 的存在让 emitter graph 编译时把 user ParticleState 视为 orphan,真正的 AddVelocity 写入被忽略,粒子走 default 行为

## 根因 (深 3 层)

**L1 - 代码层**: `LLMVFXGenerator.cpp` `ApplyDefaultTemplateInPlace` (实际 L1310, v2 时期 line ~4013 [past EOF 2377, file 现 1636 行 — [tool-fix-158 2026-06-29] line count drift closure: 原 doc `past EOF 2305, file 现 1708 行` 是 tool-fix-148 之前 fossil, `4013-1636=2377` 重算]) 检测到 `EmitterDef.UpdateModules` 没有 UpdateAge 就自动 inject 一个

**L2 - 引擎行为层**: 当 `AddScriptModuleToStack` 被调用把 UpdateAge 塞进 ParticleUpdate graph 时,Niagara 引擎内部 cascade 检查发现 UpdateAge 的 pre-dep 顺序有问题(实际上 L1 RequiredDependencies 没有正确填,引擎自检不通过) → 静默 fail insert

**L3 - 引擎 cascade 副作用层**: 同一个 engine path 检测到 graph 里没有 ParticleState 之类的 standard lifetime module,自动 inject 一个,自动 rename 为 `ParticleState001` 避免和 user 显式 ParticleState 冲突

证据: TYPE-DUMP 前后对比 = 9 function calls → 10 function calls (+1 = ParticleState001, **UpdateAge 仍然 not in list**)

## 修复
移除 `ApplyDefaultTemplateInPlace` 里的 UpdateAge auto-inject,改为:
- 不 inject UpdateAge
- 让 Niagara engine PIE compile 阶段走 standard emitter defaults 路径自动加 UpdateAge (这条路径没 cascade bug)
- ParticleState 已经在 user modules 里 (来自 .llmvfx 显式声明),所以 graph 自检通过

代码 (LLMVFXGenerator.cpp line 4013-4029):
```cpp
if (!bHasUpdateAge)
{
 // RESOLVED-2026-06-04: Do NOT auto-inject UpdateAge. The Niagara
 // engine's AddScriptModuleToStack path silently fails to insert
 // UpdateAge AND cascade-adds a duplicate ParticleState (named
 // ParticleState001) into the graph...
 UE_LOG(LogLLMVFXEditor, Verbose,
 TEXT("ApplyDefaultTemplateInPlace: skipping auto-inject of UpdateAge (engine cascade would corrupt graph)"));
}
```

## Why this matters
- **P2-level 风险**: 任何"主动 inject engine default module"的操作都容易触发 cascade,因为 LLMVFX 的 add-via-script path 跟 engine GUI 的 add-via-stack path 走的不是同一段代码
- **P1-level 教训**: 优先让 engine 自己处理 default modules,LLMVFX 只负责 user-explicit modules + RIP wiring
- 未来如要加新的 default module (例如引擎的默认 Renderers 之外的 LLM-friendly default),先用 unit test 验证 cascade 不会 silently inject 其他东西

## How to apply
- **绝对不要**在 LLMVFX 代码里主动 inject 引擎 standard modules (UpdateAge/ParticleState/SolveForcesAndVelocity/EmitterState)
- 如果 preflight 检测到 user 没加某 default module,改成 LLM feedback 提示 user 显式加,而不是 LLMVFX 帮加
- Standard module builder 里的 "find missing dep and inject" 模式是 high-risk,需要用 fixture test 验证不会 cascade

## 关联 memory
- [[llmvfx-stateless-module-uproperty-fix]] — 同一类问题: LLMVFX 试图自己造 module graph nodes,跟 engine cascade 冲突
- [[llmvfx-niagara-crash-fix]] — 早期 orphan emitter cleanup,跟 cascade 注入 orphan module 是对称问题
- [[llmvfx-emitter-exposed-params-fix]] — AddVelocityInCone 散开失败的另一根因 (L1→Emitter->ExposedParameters 不 forward)
- [[llmvfx-addvelocity-inputmap-bug]] — 同期同类问题,也是 cascade 误判问题
- [[llmvfx-v12t3-namespace-double-prefix-2026-06-03]] — 同期第三层根因,被这层根因修复 (L2 L3) 掩盖
