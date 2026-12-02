---
name: llmvfx-denoiser-nan-inf-plain-float-fix
description: "LLMVFX denoiser gap that let `-nan` / `nan` / `inf` / `-inf` / bare floats like `16.4975` leak into NiagaraModuleSchema.llmvfxschema. Later fix (2026-06-11) added NanInfPattern + LinearColor.A [0,1] clamp."
metadata: 
 node_type: memory
 type: project
 originSessionId: 030e787a-249e-4e9d-8c67-fd84ed2654ea
---

LLMVFX `IsValidScalar` + `NoiseFloatPattern` (LLMVFXModuleRegistry.cpp:1274 + 1397) had two denoiser gaps that allowed uninitialized-memory noise to leak into NiagaraModuleSchema.llmvfxschema defaults:

1. `NoiseFloatPattern` regex `([+-]?\d+\.\d+e[+-])(\d{2,})` only catches scientific notation with `e[+-]dd` exponent. Plain tokens like `-nan` / `nan` / `inf` / `-inf` / `infinity` (which `FString::Printf("%.4f", NaN)` and `TypeDef.ToString()` can produce) bypass the regex and get written verbatim into the schema.

2. `IsValidScalar(float)` rejects non-finite + |value| outside [1e-6, 1e6], but for `FLinearColor.A` the magnitude check allows `16.4975` — invalid because LinearColor.A is 0..1 normalized. The same default applied to two structurally identical pins (A on Add_LinearColor input A vs input B) showed asymmetry (A=16.4975, B=0.0000) = clear signal of uninitialized memory.

**Fix (2026-06-11):**
- `ConvertNiagaraBytesToString` fallback: added `NanInfPattern` regex pass after the existing `NoiseFloatPattern` loop, collapses plain NaN/Inf tokens to `0.0000`
- `GetVarAsString` + `ConvertNiagaraBytesToString` color branch: type-aware clamp `SafeA = (IsValidScalar(Value.A) && Value.A >= 0.0f && Value.A <= 1.0f) ? Value.A : 0.0f`

**Why:** 更早的一轮修复 (per [[llmvfx-schema-fp-noise-rootcause]]) fixed the 1e-43 subnormal noise via `IsValidScalar` + `NoiseFloatPattern`. But the denoiser was by design blind to plain-float NaN/Inf tokens and out-of-type-range LinearColor.A — exactly the gaps that a schema diff exposed (典型信号:结构相同的两个 pin 默认值不对称,`Z: -nan` 而 `A: 16.4975`,即未初始化内存).

**How to apply:** If a future LLMVFX schema regen shows new corrupt defaults (NaN tokens, out-of-range values, asymmetric pin defaults), extend the denoiser regex more — likely candidates: scientific notation `e[+-]` is required, but values within `[1e-6, 1e6]` still pass `IsValidScalar` even if invalid for the specific type. For per-type validation, add a type-aware clamp branch (mirror the `SafeA` pattern for any future type with restricted range, e.g. uint8 [0,255], normalized vectors, etc.).

**验证:** schema grep `1e[+-]\d{2,}|nan|inf|-23616` 零匹配 — 全部去噪器修复确认有效。

**Related:** 该缺口是在 PIE 测试阶段暴露的(同目录 [[llmvfx-schema-fp-noise-rootcause]] 记录了前一阶段的 float 噪声根因)。
