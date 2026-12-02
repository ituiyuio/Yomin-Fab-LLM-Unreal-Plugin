---
name: llmvfx-preflight-pr1-pr2-deferred-2026-06-03
description: "2026-06-03 LLMVFX preflight + coverage PR1+PR2 完成,Stage 2 hook 仍待实施"
metadata:
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

2026-06-03 LLMVFX preflight + module coverage 实施的 final state。

**已完成 (含 runtime 验证):**
- L3 data layer (FLLMVFXModuleSpecStore + ModuleSpecs.llmvfxspec + Registry ResolveModuleMetaWithL3)
- AddVelocity routing fix (Spawn → Update)
- 5 built-in preflight rules (unknown_module / fallback_only_phase / custom_hlsl_particles_prefix / rip_velocity_in_spawn / rip_orphan_keys) + PreflightRules.llmvfxspec JSON schema
- Stage 1 preflight wired into VfxGenerateCommand (Error 拦截 / Warning 放行 + LLMFeedback tags)
- FCoverageReport USTRUCT + ULLMVFXSubsystem::GetCoverageReport
- vfx coverage command (需在 ability JSON 注册才被 dispatcher 识别)
- preflight fixtures
- Pin name normalization (NormalizePinName 用 RemoveVariableNamespace + RemoveSpacesInline)
- python vfx --coverage thin wrapper

**Build 修复 (build success 2026-06-03):**
- 4 个 UHT/C++ 错误修掉:USTRUCT 必须全局 / FLLMVFXDefinition→ULLMVFXDefinition / FCoverageReport 全局后去掉 class 作用域 / FLLMVFXModuleSpecStore 完整 include

**Runtime 验证 (2026-06-03,全部通过):**
- `vfx coverage` → 报告 registered / missing / unused 三类模块计数
- `vfx generate /Game/VFX/NS_Foo_stage1_error --from Foo_stage1_error.llmvfx` → success=false, "NonExistentModule not found"
- `vfx generate /Game/VFX/NS_CustomHLSLBad --from CustomHLSLBad.llmvfx` → success=false, 2 errors (unknown_module + custom_hlsl_particles_prefix with suggestion)
- `vfx generate /Game/VFX/NS_Baseline --from Baseline.llmvfx` → success=true, 1 emitter + 1 renderer

**仍 deferred (Stage 2 hook):**

**Stage 2 preflight hook** — plan 期望插入 LLMVFXGenerator::RouteAndBuildModules [v2-fossil, 已删除并改名为 `AddModulesToEmitter` + `R->RouteModule`] 的 module 循环里,触发 rip_velocity_in_spawn / rip_orphan_keys。当前实现只有 Stage 1 跑,Stage 2 完全没接。修复路径:在 AddModulesToEmitter (LLMVFXGenerator.cpp) 的每个 Router->RouteModule(...) 调用后插入 PreflightContext + RuleEngine->Evaluate,Error 时 return false,Warning 累积到 result 字段。可能需要新加 accessor 让 Stage 2 访问 PendingRipKeys。**v3 已通过 `FModulePropertyWriter` inline-write path 架构性消除 RIP 类问题,所以 rip_velocity_in_spawn / rip_orphan_keys 这 2 条 Stage 2 规则在 v3 中已不适用,Stage 2 hook 实施 scope 应调整为 v3 新规则**。

**How to apply**:
- 下一阶段工作直接 follow up Stage 2 hook,不要重新做已完成部分
- 任何新加的 preflight rule 走 5+1 模式:5 C++ 硬编码(已经验证有效)+ 1 JSON schema 占位(等 JSON 解析增强后启用)
- 相关 memory: [[llmvfx-build-broken-pre-existing-2026-06-03.md]] (build 阻塞根因,现在已修复)
- 已知 LLMEasyShell ability dispatch 的 preflight warning "[preflight] Warning: 'vfx' doesn't support flag '--from'" 是无伤大雅的元信息,与本任务无关
