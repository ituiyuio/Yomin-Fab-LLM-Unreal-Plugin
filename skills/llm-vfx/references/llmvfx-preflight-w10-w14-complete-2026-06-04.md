---
name: llmvfx-preflight-w10-w14-complete-2026-06-04
description: "LLMVFX Stage 2+3 preflight plan W10-W14 fully implemented. Stage 2 module dep auto-fix + Stage 3 post-compile validation, dedup, fixtures"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

LLMVFX preflight plan W10-W14 fully complete (2026-06-04).

**Why:** Stage 2 enhancement + Stage 3 new (dual-track preflight) design 的目标是修 LLMVFX 生成的 Niagara 系统支持问题 (Velocity 只是冰山一角)。Goal: preflight = block bad generation before commit, give LLM actionable feedback with module/script location + auto-fix status.

**How to apply:** When the user asks about preflight, module dep auto-fix, or post-compile validation, point to the W10-W14 work items below. The work is landed but was unverified at runtime (当时引擎构建处于预存的失败状态)。Next step is: 修好引擎构建, 然后按 plan 的 verification checklist 跑 fixture 集成测试。

**W10 (ModuleDepInspector):**
- header + test seam stub
- pre-dep auto-inject logic
- production stub (W10.3)
- include fix (LLMVFXDefinition.h)
- review fixes (typo, doc, test)

**W11 (ResolveDefaultForDep + L3 defaults):**
- FLLMVFXModuleSpecStore::ResolveDefaultForDep
- ModuleSpecs.llmvfxspec defaultModulesForDep + parser
- review fixes (overlay merge, EmitterUpdate category, test flags)

**W12 (Generator hook):**
- NiagaraScript dep reader helper
- Stage 2 module dep auto-fix in AddModulesToEmitter
- review fixes (Other enum, TGuardValue, [[maybe_unused]])
- TGuardValue Definition arg typo fix

**W13 (PostCompileCollector):**
- stub + filter
- RequestCompile + dedup
- review fixes (dedup key, doc accuracy, MapEventToDiag contract)

**W14 (Stage 3 integration + fixtures):**
- Stage 3 post-compile integration in vfx generate
- 架构文档 update + 2 regression fixtures

**Key design decisions locked in:**
- Dedup key: `(RuleId, Script, Message)` — ModuleName is structurally empty in Stage 3 (Niagara events don't carry module names)
- MapEventToDiag no longer sets Script; Collect() does it per emitter/slot
- WITH_EDITORONLY_DATA guard: only 2 of 4 emitter script props (EmitterSpawn/EmitterUpdate) are guarded; Spawn/Update are always-on
- Rollback CVars: `LLMVFX.Stage2.ModuleDepAutoFix 0`, `LLMVFX.Stage3.PostCompileValidation 0`
- BuildPreflightJsonBlock signature extended with defaults for backward compat
- Stage 2 diags are inside Generator and not currently exposed to dedup pass (TODO noted)

**Out of scope (deferred):** FNiagaraModuleDependency::RequiredVersion parsing, L3 dep UI, cross-emitter dep, Stage 3 link error auto-rewrite, async Stage 3, ScriptConstraint, CustomHLSL module dep.

**Related:** [[llmvfx-build-broken-pre-existing-2026-06-03]], [[llmvfx-preflight-pr1-pr2-deferred-2026-06-03]], [[llmvfx-coverage-missing-inputdefaults-2026-06-03]], [[llmvfx-v12t3-namespace-double-prefix-2026-06-03]]
