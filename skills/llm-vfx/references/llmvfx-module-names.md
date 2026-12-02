---
name: llmvfx-module-names
description: LLMVFX generator module/property naming cheatsheet (verified against UE 5.7 actual pins 2026-06-02)
type: reference
originSessionId: 4f4c1531-343d-4ace-83b7-d93b7004b1ee
---
# LLMVFX Niagara Module Property Names

## Verified Working Modules (from FallbackModulePaths + 2026-06-02 pin check)

| Module Type | Module Path | Properties (UE 5.7 actual pins) |
|---|---|---|
| SpawnRate | `/Niagara/Modules/Emitter/SpawnRate` | `SpawnRate` (float, via InputMap → EmitterUpdate RIP) |
| **SpawnBurst_Instantaneous** | (NOT `SpawnBurst` — UE 5.7 renamed) | `SpawnCount` (float) — **NO `SpawnTime` pin in 5.7** |
| AddVelocity | `/Niagara/Modules/Spawn/Velocity/AddVelocity` | `Velocity` (Vector3f) — also has `RandomnessMode`/`VelocityMode`/`ConeAngleMode` enum pins but **LLMVFX does not expose enums** |
| GravityForce | `/Niagara/Modules/Update/Forces/GravityForce` | **NO `Gravity` Vector3 pin in 5.7** — only `InputMap` + `Coordinate Space` (Enum) |
| Drag | `/Niagara/Modules/Update/Forces/Drag` | **NO `Drag` float pin in 5.7** — only `InputMap` + `Use Linear Drag` (bool) + `Use Rotational Drag` (bool) |
| SolveForcesAndVelocity | `/Niagara/Modules/Solvers/SolveForcesAndVelocity` | (default template handles) |
| Color | `/Niagara/Modules/Update/Color/Color` | `Color` (LinearColor struct) |
| InitializeParticle | `/Niagara/Modules/Spawn/Initialization/V2/InitializeParticle` | (default template handles) |
| UpdateAge | `/Niagara/Modules/Update/Lifetime/UpdateAge` | (default template handles) |
| ParticleState | `/Niagara/Modules/Update/Lifetime/ParticleState` | (no user props) |

## Vector3f Struct Format
Niagara uses **space-separated** format (NOT comma-separated):
```
"(X=0 Y=0 Z=-980)"
```
NOT `[0, 0, -980]` which causes "expected Vector3f, got array" warning (LLMVFX tolerates it but logs warning).

## RIP Property Name Mapping (LLMVFXGenerator.cpp ApplyPendingParameterMapPropertiesToNodes) — v2-fossil

> **v2 fossil（历史记录）**: `ApplyPendingParameterMapPropertiesToNodes` 整个函数 + Generator 里的 5-property type-table + Velocity 转换块 已被 v3 refactor 整体替换。v3 通过 `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp`) + `FModulePropertyWriter::FormatValue` 处理所有 property name → pin value 映射，不再有 hardcoded 5-property type-table。本节保留作为 v2 type-table 5-property 限制的参考：LLM grep `ApplyPendingParameterMapPropertiesToNodes` 在 `Plugins/LLMVFX/Source/` 会得到 0 hits (silent fail)。

The v2 Generator type-table only recognizes these 5 property names for RIP injection:
- `SpawnRate`, `SpawnCount` → EmitterUpdateScript (float)
- `Velocity`, `Acceleration` → ParticleUpdateScript (vec3)
- `Color` → ParticleUpdateScript (vec4)
- `SpriteSize` → ParticleUpdateScript (vec2)
- `Lifetime` → ParticleUpdateScript (float)

Any other property name in `properties` is silently dropped with log: "Unknown property 'X' (no type mapping) - value dropped".

## UE 5.7 Module Pin Reality (2026-06-02)

The FallbackModulePaths table in LLMVFXGenerator.cpp is **outdated**. Real UE 5.7 pins:
- `GravityForce`: only `InputMap` + `Coordinate Space` (Enum) — no Vector3 Gravity pin
- `Drag`: only `InputMap` + `Use Linear Drag` (bool) + `Use Rotational Drag` (bool) — no float Drag pin
- `SpawnBurst` → `SpawnBurst_Instantaneous` and lost the `SpawnTime` pin
- `AddVelocity` has 9 enum pins (`VelocityMode`, `RandomnessMode`, `ConeAngleMode`, etc.) but LLMVFX doesn't expose any enum setting

**Implication**: You CANNOT make true radial firework (random direction) or apply gravity/drag through LLMVFX standard modules alone. Either:
1. Add a LLMVFX enum-pin setter in StandardModuleBuilder.cpp (would touch the type table to accept enum-named properties)
2. Use CustomHLSL — but CustomHLSL modules in simulationModules/updateModules get misrouted to ParticleSpawnScript and fail to compile (Niagara 5.7 compilation copies HLSL nodes into both Spawn and Update .ush, both fail with "Velocity/NormalizedAge/DeltaTime undeclared")
3. Fall back to single-direction AddVelocity (Z+ only) for "upward fountain" effect

## Common Mistakes

| Wrong | Correct | Reason |
|---|---|---|
| `SpawnBurst` | `SpawnBurst_Instantaneous` | UE 5.7 renamed |
| `SpawnBurst` prop `SpawnTime` | (remove) | Pin removed in 5.7 |
| `GravityForce` prop `Gravity` | (none works) | 5.7 removed Vector3 input |
| `Drag` prop `Drag` | (none works) | 5.7 removed float input |
| `Velocity Strength` | (remove) | AddVelocity uses velocity vector directly |
| `[0, 0, -980]` | `(X=0 Y=0 Z=-980)` | Vector3f struct format |
| `ColorLinear` | `Color` | Module name is just `Color` |
| `ScaleSpriteSize` | (not in fallback) | Module doesn't exist in registry |
| `bUseColor` (renderer) | (remove) | Renderer property not in schema |
| `SortMode: SortOldestFirst` | (remove) | Enum value not recognized |
| `SpawnBurst` property `SpawnRate` | `SpawnCount` | Wrong property name |

## Renderer Properties
NiagaraSpriteRenderer only accepts:
- `Material` (string path)
- `FacingMode`, `Alignment` (enums — but LLMVFX logs warning "Unknown renderer property" and drops them)

Other renderer settings (bUseColor, SortMode, etc.) are not supported in the schema.

## Schema vs Fallback
The `.llmvfxschema` is auto-generated from AssetRegistry and is INCOMPLETE.
Many standard Niagara modules are NOT in the schema but ARE available via hardcoded fallback paths in `LLMVFXGenerator.cpp`.
Always use the module names from the FallbackModulePaths table above.

## particleAttributes vs simulationModules
- `particleAttributes` sets initial particle state (Lifetime, SpriteSize, Color, Velocity)
- `simulationModules` adds behavior modules (SpawnRate, AddVelocity, GravityForce, etc.)
- Both are needed for a working effect

## Velocity Bug Fix (2026-04-25)
**BUG**: LLMVFXGenerator.cpp did NOT convert Velocity JSON arrays to Vector3f format — only SpriteSize and Color were converted.

**SYMPTOM**: Particles had no initial velocity despite `Particles.Velocity: [0, 0, 80]` in JSON.

**FIX**: Added Velocity conversion in LLMVFXGenerator.cpp (after Color conversion):
```cpp
else if (AttrName.Contains(TEXT("Velocity")))
{
 TArray<FString> Parts;
 AttrValue.ParseIntoArray(Parts, TEXT(","));
 if (Parts.Num() >= 3)
 {
 float X = FCString::Atof(*Parts[0].TrimStartAndEnd());
 float Y = FCString::Atof(*Parts[1].TrimStartAndEnd());
 float Z = FCString::Atof(*Parts[2].TrimStartAndEnd());
 FormattedValue = FString::Printf(TEXT("(X=%f Y=%f Z=%f)"), X, Y, Z);
 }
}
```

After fix, run `livecoding` then `vfx generate /Game/VFX/<Name> --from Content/VFX/<Name>.llmvfx`.
