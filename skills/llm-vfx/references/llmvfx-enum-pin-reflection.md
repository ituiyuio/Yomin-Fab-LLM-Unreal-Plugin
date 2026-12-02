---
name: llmvfx-enum-pin-reflection
description: LLMVFX StandardModuleBuilder data-driven enum pin setter via FNiagaraTypeDefinition::IsEnum() + UEnum 3-pass matching (2026-06-02 architecture fix)
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# LLMVFX Enum Pin Reflection (2026-06-02)

## Problem
LLMVFX previously hardcoded enum pin names (`LifeCycleMode`, `LoopBehavior`) and missed the most common Niagara enums (AddVelocity's `RandomnessMode`, `ConeAngleMode`, etc.). Adding any new enum pin required another hardcoded entry in `StandardModuleBuilder.cpp`.

## Solution: Fully data-driven enum setter
File: `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Builders/StandardModuleBuilder.cpp`

**Detection (universal — works for ALL Niagara enum pins):**
```cpp
if (!bIsEnumPin && PinTypeDef.IsValid() && PinTypeDef.IsEnum())
{
 bIsEnumPin = true; // Detected via FNiagaraTypeDefinition::IsEnum()
}
```

**3-pass name matching (handles forward-declared name, UMETA DisplayName, and full path):**
1. `GetNameStringByIndex(i)` — C++ short name ("NewEnumerator0/1/2" or "Random" if non-UMETA)
2. `GetDisplayNameTextByValue(i).ToString()` — UMETA(DisplayName="...") user-facing name
3. `GetValueOrBitfieldFromString(s)` — full path "ENiagaraRandomnessMode::Random"

The previously-hardcoded `LifeCycleMode`/`LoopBehavior` fallback is kept as a safety net for special enums that don't register via `FNiagaraTypeDefinition::IsEnum()`.

## UE 5.7 Enum Display Names (verified by debug dump)
| Enum | Index 0 | Index 1 | Index 2 |
|------|---------|---------|---------|
| `ENiagaraRandomnessMode` | Simulation Defaults | Determinisitic (typo) | Non-Deterministic |
| `ENiagara_EmitterStateOptions` | Infinite | Once | Multiple |

**User-friendly "Random" is NOT a valid value — use "Non-Deterministic" (index 2).**

## UE 5.7 AddVelocity Pin Reality (verified)
Pins: InputMap, Additional Quaternion Rotation, Cone Angle Mode (Enum),
Fixed Random Seed, Override Seed, Randomness Mode (Enum),
Rotation Angle Type (Enum), Rotation Mode (Enum), Velocity Mode (Enum).

**No `ConeAngle` float pin in 5.7.** The "Cone Angle" is now a mode enum + an internal computation; users control directionality via `RandomnessMode` + base `Velocity` direction, not via a separate angle parameter.

## Result
生成的 system: `AddVelocity{Velocity=[0,0,250], RandomnessMode="Non-Deterministic"}`
→ PIE 中可见径向散射（连续多帧里粒子出现在发射器周围不同位置）。

## Key Insight
Reflection 的价值在于消除 per-module 手写适配：任何新出现的 Niagara enum pin 都会自动生效，而不必为它再写一条硬编码分支。
