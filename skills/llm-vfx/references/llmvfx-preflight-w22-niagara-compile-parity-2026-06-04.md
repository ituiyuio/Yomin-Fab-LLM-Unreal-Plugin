---
name: llmvfx-preflight-w22-niagara-compile-parity
description: LLMVFX W22 (2026-06-04) — 5 PRs 把 Niagara 编译时检查 (defaults/order/position/material/empty) 镜像到 preflight + coverage 层
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# LLMVFX W22: Niagara 编译检查 Parity (2026-06-04)

**5 个 PR 全部落地**
**Plan**: 跟 W10-W21 同样逻辑但聚焦 "Niagara 编译会报但 preflight 没镜像" 的检查
**5 PRs 顺序 (无 spec phase)**: W22.1 → W22.2 → W22.3 → W22.4 → W22.5

## 5 个 PR 对应

| PR | 类别 | 实现位置 | 触发点 |
|----|------|---------|--------|
| W22.1 | inputDefaults coverage (L3 知道 user 没设) | vfx coverage report | vfx coverage 扫 .llmvfx |
| W22.2 | Renderer 缺 Material + 启用 module_no_render | preflight rule engine | Stage 2 (per-emitter 计数) |
| W22.3 | Empty system / emitter | PreflightCheckVFX 直发 + vfx coverage | Stage 1 (结构检查) |
| W22.4 | Module unknown property (typo) | preflight rule engine | Stage 2 (per-module L3 对比) |
| W22.5 | Stage 3 编译错误人话翻译 | PostCompileCollector::TranslateNiagaraEventMessage | Stage 3 |

## 关键架构决策

### 双层 surface (preflight + coverage)
**Why**: preflight (rule engine) 是 per-module 触发,在 vfx generate 时跑,生成前拦截;
coverage (GetCoverageReport) 是批量扫所有 .llmvfx,给 LLM 跨文件视图。
**How to apply**: 新检查两类 surface 都加 (除非只对生成时有效,例 Stage 3)。

### Emitter-level 状态 plumb 到 per-module context
**Why**: module_no_render / renderer_missing_material 是 emitter-shape 关心,
但 rule engine 是 per-module 触发的。FLLMVFXPreflightCheck 在 per-emitter
loop 里算一次 RendererCount/MissingMaterialCount,塞进每个 module context。
**How to apply**: 加新 emitter-level 状态时:FLLMVFXPreflightContext 加字段,
PreflightCheckVFX 算一次,rule engine matcher 检查 count 字段。

### $rcount / $upcount 替换变量
**Why**: rule engine Evaluate 里 $count = PendingRipKeys.Num()。新规则需要
不同计数,加 $rcount (renderer count) + $upcount (unknown property count)
避免冲突。
**How to apply**: 后续加新 per-emitter 计数,沿用这套变量名 (避免与 $count 混)。

### W22.3 不走 rule engine
**Why**: empty system / empty emitter 是结构 shape 关心,不是 per-module。
走 PreflightCheckVFX 直发 FLLLMVFXDiagnostic,跟 rule engine 解耦。
**How to apply**: 结构性问题 (system / emitter shape) 走直发,per-module 行为
问题走 rule engine。两种路径最终都进 BuildPreflightJsonBlock。

### TranslateNiagaraEventMessage 4 个 regex
**Why**: Niagara FNiagaraCompileEvent::Message 是 free-form VM 字符串。
4 个最常见模式 (Pin type mismatch / Move module X After Y / Variable X
is not bound / X is null) regex 翻译,LLM 拿到可操作 message。
**How to apply**: 5.7 → 5.8+ Niagara 字符串可能变,regex 需更新。所有
translation 改 FLLMVFXPostCompileCollector.cpp 的 TranslateNiagaraEventMessage
函数,不命中 passthrough。

## 数据流

```
.llmvfx (filesystem)
 ↓ GetCoverageReport (FCoverageReport)
vfx coverage output (JSON missingInputDefaults/missingMaterialRenderers/emptyStructure/unknownProperties)

Definition (in-memory)
 ↓ PreflightCheckVFX (FLLMVFXPreflightCheck)
 ├── FLLMVFXPreflightRuleEngine::Evaluate (per-module rule engine)
 │ └── rules 1-12 (unknown_module, module_wrong_stage, module_no_render, ...)
 └── direct emission (W22.3 empty_*)
 ↓ BuildPreflightJsonBlock
preflight JSON (stage1/stage2/stage3 arrays)

Generated UNiagaraSystem
 ↓ PostCompileCollector::Collect
 └── TranslateNiagaraEventMessage (W22.5)
 ↓ Add to stage3 array
preflight JSON
```

## 测试

- 6 新单测 (LLMVFXPreflightRuleEngineTest): module_no_render ±, renderer_missing_material ±, module_unknown_property ±
- 5 新单测 (FLLMVFXPostCompileCollectorTest): 4 translation 模式 + 1 passthrough
- 4 新 fixture (PreflightFixtures/): MissingInputDefaults/EmptyEmitter/EmptySystem/UnknownProperty

**注**: 单测在引擎构建修好之前不能跑,但 fixture 写好供后续 PIE / 真实生成验证。

## 对"正确写法"基线的影响

一个写法完全正确的基线 .llmvfx,5 个 W22 PR 都**不应**触发:
- W22.1: 0 missingInputDefaults (所有 pin 都填)
- W22.2: 0 missingMaterialRenderers (SpriteRenderer 有 Material)
- W22.3: 0 emptyStructure (有 module + renderer)
- W22.4: 0 unknownProperties (property keys 都对)
- W22.5: N/A (Stage 3 编译成功 → 0 错误)

## 后续

- W23: 修 build → 跑基线 .llmvfx 验证 5 个 PR 都不误报 ✅ **[DONE]** 见 llmvfx-w23-unblocked-2026-06-04.md
- W24: 加 5 类检查的 suggestion 内容 ✅ **[DONE W24.1-W24.4]** module_unknown_property 加 Levenshtein closest-match + 其余 4 类 (module_no_render / renderer_missing_material / empty_system / empty_emitter / emitter_no_modules) 补 rich suggestion 含 DefaultSpriteMaterial 路径 + JSON 示例
- W25: 4 类 Niagara 5.7 compile-time parity 检查 ✅ **[DONE]** L1 cache ∪ L3 spec InputDefaults 合并 + emitter_no_spawn_module / emitter_missing_solver / spawn_count_zero (直发) + module_property_format_mismatch (rule engine,空格形态 LLM typo 拦截)
