---
name: llmvfx-pending-parser-vec3-form
description: "LLMVFX ApplyPendingParameterMapProperties parser bug — `if (ValueStr.Contains(\",\"))` only matched JSON vectors, so Niagara-style `X= Y= Z=` strings fell into the Float branch and Velocity silently became 0.0"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

> **v2 fossil（历史记录）**: `ApplyPendingParameterMapProperties`（LLMVFXGenerator.cpp）整个函数已被 v3 refactor 删除，`ApplyPendingParameterMapPropertiesToNodes` 同样删除。v3 inline-first 路径: `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp`) 直接通过 NiagaraSchema reflection-based pin lookup + `TrySetDefaultValue` 在 module node 上 inline 写，根本不再走 RIP / system-level / node-level 两路径分支。本节保留作为 v2 parser bug 根因分析参考：LLM grep 上述函数名在 `Plugins/LLMVFX/Source/` 会得到 0 hits (silent fail)。

LLMVFX 的 `ApplyPendingParameterMapProperties` [v2-fossil, 已删除]（LLMVFXGenerator.cpp）里有一个会让 Vector 变 Float 0 的 parser bug：

```cpp
// 旧代码
if (ValueStr.Contains(TEXT(",")))
{
 // 解析 Vec3/Vec2/Vec4 ...
}
else
{
 // 任何不包含逗号的字符串都走到 Float 分支
 float fValue = FCString::Atof(*ValueStr); // "(X=0 Y=0 Z=50)" → 0.0
}
```

`.llmvfx` 里 `AddVelocity.Velocity = "(X=0 Y=0 Z=50)"` 这种 Niagara-style 字符串不含逗号，触发 Float 分支，最终 rapid iteration param 被写为 `0.0`。

**Why:** 解析器只看 JSON-style `[0, 0, 100]` 形式，没考虑 Niagara 自己的 `(X=0 Y=0 Z=100)` 字面量格式。`vfx generate` log 里能看到痕迹：`[TestParticle.Velocity] Emitter.Velocity = 0.000000 (Float)`（本应 Vec3）。

**How to apply:** v2 时期已修（2026-06-02）。`bIsVectorLiteral = ValueStr.Contains(",") || (ValueStr.Contains("=") && (ValueStr.Contains("X=") || ...))`，先做 prefix-aware 解析（X=/Y=/Z=/R=/G=/B=/A=），命中 ≥2 个就构造 Vec2/Vec3/Vec4；否则 fall back 到 bare-numeric 逗号解析。v3 进一步通过 `FModulePropertyWriter::SetProperty` 配合 `FormatValue` helper (`ModulePropertyWriter.cpp`) 处理 vector literal,完全跳过 v2 两路径分支。

**重要 (v2 narrative):** v2 修复后两条路径都正常：system-level (`ApplyPendingParameterMapProperties` [v2-fossil]) 和 node-level (`ApplyPendingParameterMapPropertiesToNodes` [v2-fossil]) 都把 Velocity 正确写成 Vector3f。重新生成受影响的 .llmvfx → log 里出现 `[TestParticle] Set Velocity on ParticleSpawnScript via RapidIterationParameters (aliased to node 'AddVelocity', type=Vector3f)`。修复前生成的旧 system 里 Velocity 仍是 Float 0 — 用户看到的"一个巨亮圆形粒子"多半就是那份旧产物。v3 重构后此 bug 在架构层完全消除 (不再有两路径分支)。

**周边踩坑 (2026-06-02 验证期发现)：**
- `llm-shell vfx generate ...` 会被 client 截短为 `vfx`（只取第一个非 flag arg），必须用 `llm-shell -c "vfx generate ..."` 传完整命令 — 否则 log 看到 `Processing command: vfx` 然后 Python vfx 接管并报"this module only supports --list and --parse"
- Python ability 缓存：`bPythonAbilitiesRegistered=true` 后新加的 .py 不会被 dispatcher 看到。Workaround: 完整重启编辑器（`--restart` 走 Build.bat 在精简构建路径下可能卡在大批量编译 action 上失败，干净路径是手动 Build.bat 然后直接启 UnrealEditor）
- 验证视觉要 PIE，不能用 editor viewport（headless 模式 0×0）。`python editor screenshot path=... source=pie` 可以截到 PIE 视口，但 UMG/HUD/Slate 不包含

