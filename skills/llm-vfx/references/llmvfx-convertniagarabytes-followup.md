---
name: llmvfx-convertniagarabytes-followup
description: "已修复 ✅ LLMVFX schema denoiser — ConvertNiagaraBytesToString 已实现 IsValidScalar + Safe lambda + NanInfPattern regex, schema regen 零噪声"
metadata:
 node_type: memory
 type: project
 originSessionId: d56c1f69-5fb8-4a2a-bec1-4240bb6b38c6
---

**状态: 已修复 ✅** (多轮修复 + 后续优化)

原始问题: LLMVFX `NiagaraModuleSchema.llmvfxschema` 每次 regen 都会复现 denormalized/byte-mismatch 噪声
(典型值 `1e-43` / `1e+30` / `1e+18` / `-23616` byte mismatch / `-3.99476e-13` 等)。

**已实施的修复** (3 层防御):
1. `IsValidScalar(float)` 拒绝 NaN/Inf + |val| 在 (1e-6, 1e6) 之外的非零
2. `ConvertNiagaraBytesToString` 内每个 float 分量过 `Safe` lambda (`IsValidScalar` ? V : 0.0f)
3. `NanInfPattern` regex 第二遍扫描兜底 bare nan/inf tokens
4. `SafeA` 类型感知 clamp: LinearColor.A 限制在 [0,1]

**验证**: schema regen 后 grep `1e[+-]\d{2,}|nan|inf|-23616` 零匹配 — 去噪器工作正常。

**经验**: 治本(写出端 sanitize) > 治标(反复 regen)。反复 `chore: regenerate` 提交都是治标。

Related: [[llmvfx-schema-fp-noise-rootcause]] / [[llmvfx-denoiser-nan-inf-plain-float-fix-2026-06-11]]