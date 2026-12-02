---
name: llmvfx-customhlsl-velocity-bare-name-required
description: "LLMVFX CustomHLSL writing to particle attributes (Particles.Velocity) requires stripping \"Particles.\" prefix to bare name + adding to signature outputs — final HLSL token undeclared, but VectorVM ignores"
metadata: 
 node_type: memory
 type: feedback
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

> **历史记录 (v2 路径) — 方向已反转 (HIGH SEVERITY)**: 本文 v2 描述的 `CustomHLSLModuleBuilder strips "Particles." prefix + adds to signature Outputs` 工作模式 在后续版本中方向**反过来**了。当前 `CustomHLSLModuleBuilder.cpp:142-149` 明确 **NOT strip** `Particles.` prefix,而 L531-538 明确 **NOT** add particle attributes to function signature。LLM 复制本文的"strip prefix + add to signature"工作模式 到当前代码会得到 broken output (HLSL 编译失败,VectorVM 不再容忍 — strict 模式)。当前实际正确 pattern: 保留 `Particles.X = ...` 前缀 (不要 strip),**不要**添加 Particle attributes to signature outputs。CustomHLSL 当前实际限制:推荐用 stock modules (AddVelocity/SetVariables 等),如必须 CustomHLSL,使用完整 namespaced 标识符 + 不添加到 signature I/O。本文为历史 forensic record,保留作为 v2 阶段 CustomHLSL bug 分析参考,**但描述的 fix 方向已反转**,LLM 复制会 silent fail 或反向修复。

LLMVFX CustomHLSL `Particles.Velocity = ...` does NOT work in UE 5.7 VectorVM, because:

1. **With `Particles.X` prefix kept**: Niagara translator's `FinalResolveNamespacedTokens` only rewrites tokens it can resolve in the param map history. For CustomHLSL nodes, the param map history may not contain `Particles.Velocity` at processing time (depends on SetVariables node order). Result: token stays as `Particles.Velocity` literal, which is an undeclared identifier in the generated HLSL function body.

2. **With bare name (no prefix) `Velocity = ...`**: This is also undeclared unless Velocity is added as a signature OUTPUT (translates to `Out_Velocity` and gets wired back to the param map).

**Working pattern (pre-fix LLMVFX code, not my proposed "fix")**:
- LLMVFX CustomHLSLModuleBuilder strips `Particles.` prefix → `Velocity = ...`
- Adds `Velocity` to signature Outputs
- Translator renames `Velocity` → `Out_Velocity` in HLSL body
- The function becomes `Out_Velocity = float3(...)` — technically invalid HLSL (assignment to function output)
- **BUT** the Niagara VectorVM is lenient: it accepts the invalid HLSL but the actual VM IR captures the write correctly, so the value gets routed back through the param map output pin to `Context.MapSpawn.Particles.Velocity`

**Why** (context): I attempted a "fix" that removed both the prefix-stripping AND the signature output addition. The signature became clean (1 Map input / 1 Map output) but the HLSL `Particles.Velocity = ...` failed to compile. The CustomHLSL test case was working with the old code (the .usf file shows `Position += float3(1.0, 0.0, 0.0) * DeltaTime;` which is undeclared Position, but VectorVM tolerates it).

**How to apply**: For setting particle attributes (Velocity, Color, Position, etc.) in CustomHLSL:
- Use the OLD LLMVFX pattern: strip prefix + add to signature outputs
- OR avoid CustomHLSL for attribute writes and use stock modules (AddVelocity, SetVariables, etc.) which LLMVFX already supports

**Where**: `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Builders/CustomHLSLModuleBuilder.cpp` — the prefix-stripping block in `BuildModule` (around line 142-149) and the `KnownAttributes` loop in `ParseHlslVariables` that adds detected attributes to signature I/O.
