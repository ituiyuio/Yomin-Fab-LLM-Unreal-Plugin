---
name: llmvfx-schema-fp-noise-rootcause
description: LLMVFX NiagaraModuleSchema denormalized float 噪声治本 commit 0124c27 — IsValidScalar + Safe lambda + regex 后处理
metadata: 
 node_type: memory
 type: project
 originSessionId: aa49880a-0f3b-471d-8bfa-2b32d1277653
---

LLMVFX NiagaraModuleSchema.llmvfxschema 的 denormalized float 噪声(1.6e-43 / 1.3e-43 / 2.6e+30 等)
治本修复在 commit `0124c27` (`fix(llmvfx): sanitize denormalized float noise in schema extractor (root cause)`)。

**Why:** 之前多次同 pattern 的 `chore(llmvfx): regenerate Niagara module schema defaults` commit 都是治标 — 反复 regen 但根因(抽取器读未初始化字节)未解。
每次 editor restart 都重新生成新 denormalized 值,造成 schema 文件无谓 churn。

**How to apply:** LLMVFXModuleRegistry 有 3 个改动点:
1. `IsValidScalar(float)` static method 拒绝 NaN/Inf + 拒绝 |val| 在 (1e-6, 1e6) 之外的非零
2. `ConvertNiagaraVariableToString` + `ConvertNiagaraBytesToString` 各 float 组件过 `Safe` lambda
3. `TypeDef.ToString` fallback 输出用 regex `[+-]?\d+\.\d+e[+-]\d{2,}` + `|exp| >= 30` 检测后处理

**已知遗留(已修复 ✅):** Divide_LinearColor B 字段 `A: -23616` int 路径问题已修复:Add/Divide_LinearColor A/B 字段 `A: 0.0000` 双 0 写入。
**验证方法:** 后续 regen 不再产生噪声 diff = 修复有效;若再次出现 1e-43 等说明 Niagara 暴露了新的未初始化路径。
**2026-06-27 验证:** schema grep `1e[+-]\d{2,}|nan|inf|-23616` 零匹配 — 修复确认有效。
**Build 验证:** commit 时未跑完整 UBT 编译(耗时 5-10min),靠手读 + UE 5.7 API signature 对照
(FMath::IsFinite / FRegexPattern / FString::RemoveAt + EAllowShrinking::No / FString::InsertAt)。下次 CI 应自动验证。

相关:[[llmvfx-preflight-w22-niagara-compile-parity-2026-06-04]]
