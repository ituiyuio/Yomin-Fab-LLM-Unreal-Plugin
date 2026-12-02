---
name: llmvfx-schemacolor-typedef-equality-bug
description: "LLMVFX NiagaraModuleSchema pin default noise 根因 — FNiagaraTypeDefinition::operator== 3 字段比对,DynamicInput wrapper 类型走不到 safe path"
metadata: 
 node_type: memory
 type: project
 originSessionId: ccbfce9b-67c8-4fc5-8c47-383a9e010ec8
---

LLMVFX 的 `ULLMVFXModuleRegistry::ConvertNiagaraBytesToString` / `ConvertNiagaraVariableToString` 用 strict `TypeDef == GetColorDef()` 等做类型分发,但 `FNiagaraTypeDefinition::operator==` (NiagaraTypes.h:779) 比对 3 个字段:
- `ClassStructOrEnum` (UScriptStruct pointer)
- `UnderlyingType` (UT_Color / UT_Vec4 / UT_Struct 等)
- `Flags`

Niagara 的 DynamicInput wrapper (`Add_LinearColor.Add_LinearColor` / `Divide_LinearColor.Divide_LinearColor` / `Add_Vector4.Add_Vector4` / `Divide_Vector4.Divide_Vector4` 等) 共享 `FLinearColor` / `FVector4f` UScriptStruct 但 `UnderlyingType = UT_Struct` (canonical `GetColorDef()` 是 `UT_Color`),所以 `==` 返回 false,safe path 走不到,fallthrough 到 `TypeDef.ToString(ByteData)` → `FNiagaraTypeHelper::ToString` (NiagaraTypes.cpp:352) → 用 `TFieldIterator<FProperty>` + `TEXT("%s: %g ")` 输出 **uninitialized FLinearColor.A / FVector4f.W 内存为 raw float 位模式** (例如 `1.85748e+09`, `-1.86562e-24`)。`FNiagaraPosition` (继承 `FVector3f`,但独立 UScriptStruct) 同样问题,schema 里有多处 pre-existing noisy `X: 0 Y: 0 Z: 0`。

**Symptoms** (schema noise):
- `"default": "R: 0 G: 0 B: 0 A: 1.85748e+09 "` (Divide_LinearColor.A)
- `"default": "X: 0 Y: 0 Z: 0 W: 1 "` (Add_Vector4.A/B — 格式也是 `X: G: B: A:`)
- `"default": "X: 0 Y: 0 Z: 0 "` (多处 NiagaraPosition pre-existing)
- **格式不一致**: safe path 用 `(R=,G=,B=,A=)` (括号+等号+逗号),fallback 用 `R: G: B: A:` (冒号+空格)

**Root-cause fix**: 把 4 处 strict `==` 改成 `TypeDef.GetScriptStruct() == GetColorStruct()` / `GetVec4Struct()` / `GetPositionStruct()`。UScriptStruct pointer 比对不受 `UnderlyingType` / `Flags` 影响,捕获所有同构类型。

**Why**: 之前的 schema regen + denormalized FP noise cleanup 都是症状处理 — regex 后处理 `|exp| >= 30` 替换 `1.61149e-43`,但漏掉 `1.85748e+09` (exp=9 但仍是垃圾)。根因 fix 一次性消除 noise,且 unify 格式 (所有 color/vec4/position pin 都走 canonical `(R=,G=,B=,A=)` 输出)。

**How to apply**:
1. 任何 LLMVFX 改 `ConvertNiagaraBytesToString` / `ConvertNiagaraVariableToString` 时,**只用 `GetScriptStruct()` 比对** UScriptStruct 指针
2. Vec2 / Vec3 / Float / Int / Bool 当前仍用 strict `==` (schema 无 evidence,但理论上同样问题,若发现再加 fix)
3. 测试: `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Tests/FLLMVFXSchemaColorFormatTest.cpp` 8 个 case 覆盖 canonical/alternate def × color/vec4/position × 良构/garbage input
4. 任何新增 "schema cleanup" commit 前先看这条 — 多半不需要,根因已修

**Files**:
- `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Core/LLMVFXModuleRegistry.cpp` 实际行号 (3 处分支/函数 × 2 函数 = 6 处):
  - `ConvertNiagaraVariableToString`: line 1271 (Vec4) / 1282 (Position) / 1287 (Color)
  - `ConvertNiagaraBytesToString`: line 1387 (Vec4) / 1400 (Position) / 1409 (Color)
- 测试 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Tests/FLLMVFXSchemaColorFormatTest.cpp` (new)

> **line refs 漂移提示**: 本 doc 旧 line refs `1269, 1274, 1280, 1285, 1385, 1398, 1407` 是 fix 落地后未回扫的 fossil claim,实际 `LLMVFXModuleRegistry.cpp` 因注释块注入 (13 行 + 9 行 = 22 行累计) 推 line refs 漂移 +2/+13/+18/+2/+2/+2。Source-of-truth grep `GetScriptStruct.*GetVec4Struct\|GetScriptStruct.*GetPositionStruct\|GetScriptStruct.*GetColorStruct` = 6 hits 1:1 (L1271 / L1282 / L1287 / L1387 / L1400 / L1409) 跟 fix claim 完全对齐。**行号会随注释块注入漂移,改这块之前先按 grep 复核,别信 doc 里的行号。**

**验证状态**: C++ 改动 + schema manual cleanup + failing tests 已写。UE live coding 编译验证阻塞于预存的引擎构建失败,见 [[llmvfx-build-broken-pre-existing-2026-06-03]]。构建修好后跑 `LLMVFX.Schema.ColorFormat.*` automation tests 确认。
