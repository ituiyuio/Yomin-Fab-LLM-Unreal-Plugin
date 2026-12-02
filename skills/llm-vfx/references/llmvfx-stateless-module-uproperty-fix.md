---
name: llmvfx-stateless-module-uproperty-fix
description: "LLMVFX AddVelocityInCone is a GRAPH-BASED NiagaraScript (not stateless module). L2 RIP fix has wiring bug: pending key has no emitter prefix, so emitter match fails. Real fix needs different mechanism."
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# LLMVFX 真正根因(2026-06-02 重新验证,user 质疑后)

## 关键发现(基于 Python 直接探测)

`/Niagara/Modules/Spawn/Velocity/AddVelocityInCone.AddVelocityInCone` 在 UE 5.7 是 **`NiagaraScript`** (graph-based module),不是 stateless module:

```
[DUMP_RIP_PROBE] AddVelocityInCone class=NiagaraScript
[DUMP_RIP_PROBE] MRO: ['NiagaraScript', 'NiagaraScriptBase', 'Object', '_ObjectBase', '_WrapperBase', 'object']
```

**我之前判断"stateless module 不用 RIP"是错的**。AddVelocityInCone 仍然是 graph-based `NiagaraScript`。它确实有 RIP(在它自己的 script 上)。

## UE 5.7 中 stateless module 也是存在的

- 引擎内部类 `UNiagaraStatelessModule_AddVelocity` (位于 `Source/Niagara/Internal/Stateless/Modules/`)
- 用于 GPU Compute Shader 路径(看 `NiagaraStatelessSimulationDefault.usf`)
- 但 `/Niagara/Modules/Spawn/Velocity/AddVelocityInCone.uasset` 是 graph-based 资产,不是 stateless wrapper

## L2 RIP 修复为何仍无效

> **[tool-fix-118 2026-06-28] v2 fossil**: `ApplyPendingParameterMapProperties` / `ApplyPendingParameterMapPropertiesToNodes` / `WritePendingToScriptRIP` / `AddPendingParameterMapProperty` 全部 v2 RIP-based path 函数 已被 v3 refactor 整体替换 — commit 32915d1 `delete v2 fossil paths`。v3 inline-first 路径: `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp` — 行号随重构漂移,按函数名 grep 定位) 在 module build-time inline 写入,根本不再用 RIP / RapidIterationParameters / InputMap 任何中间机制。本文为历史 forensic record (originSessionId e1ddc657),保留作为 v2 RIP-based path 根因分析参考,LLM grep 上述函数名 在 Plugins/LLMVFX/Source/ 会得到 0 hits (silent fail)。

虽然 graph-based 理论上有 RIP,但 L2 fix 代码有 wiring bug:

**`ApplyPendingParameterMapProperties` [v2-fossil, deleted by 32915d1] 解析 key 格式错误** (LLMVFXGenerator.cpp:2493-2503 [line past EOF 857, file 现 1636 行 — [tool-fix-158 2026-06-29] line count drift closure: 原 doc `past EOF 785, file 现 1708 行` 是 tool-fix-148 之前 fossil, 09421a9 refactor shrink 72 行到当前 1636 行; `2493-1636=857` 重算; 跟 tool-fix-148 修了 llmvfx-parser-debug/SKILL.md:132 同期 pattern 'partial-fix 漏扫 cross-source 锚定', 4 个 references 文件漏扫]):
```cpp
// Pending key 实际是 "Velocity"(模块属性名),不是 "TestEmitter.Velocity"
if (Key.Contains(TEXT(".")))
{
 EmitterName = Key.Left(DotPos);
 PropertyName = Key.Mid(DotPos + 1);
}
else
{
 EmitterName = TEXT(""); // ← BUG! 应该是用当前 emitter name
 PropertyName = Key;
}
```

`WritePendingToScriptRIP` [v2-fossil, deleted by 32915d1] 然后用 `Handle.GetName().ToString().Equals("", ...)` 永远不匹配 → 啥也不写。

**L1 路径(ApplyPendingParameterMapPropertiesToNodes) [v2-fossil, deleted by 32915d1] 也无效** (LLMVFXGenerator.cpp:2890 [line past EOF 1254, file 现 1636 行 — [tool-fix-158 2026-06-29] line count drift closure: 原 doc `past EOF 1182` 是 tool-fix-148 之前 fossil, `2890-1636=1254` 重算]):
- 只 hardcode 处理 `bIsSpawnRate` 和 `bIsSpawnCount`
- `Velocity` / `ConeAngle` / `VelocityType` 等 AddVelocityInCone 属性直接被跳过

**结果**:无论 L1 还是 L2,AddVelocityInCone 的 Velocity/ConeAngle 都没被设置到任何地方。

## 真正的修复方向

**核心问题**:AddVelocityInCone 是 graph-based,它的 input pin 实际叫 `Input Map`(complex type,不是简单 Vec3/float pin),无法像 SpawnRate 那样直接设 pin default value。

需要走 RIP 路径,但要修复 key 格式 bug:
1. **L2 修复强化**:`AddPendingParameterMapProperty` [v2-fossil] 调用时用 `Emitter.Property` 格式(目前只有 `Property`)
 - 或者:WritePendingToScriptRIP [v2-fossil] 增加 fallback —— 第一个 emitter 也写
2. **L3 新增路径**:用 `UNiagaraNodeFunctionCall::FindInputPinByName` 找到 `Input Map` pin,改它的 linked-to-graph 结构
3. **L4 简单暴力**:绕过 LLMVFX 流程,直接操作生成的 .uasset 的 module node,把 Velocity/ConeAngle 当作 module-local literal value
4. **L5 重写 .llmvfx**:用 CustomHLSL 替代 AddVelocityInCone,直接 `Particles.Velocity = HLSL`

## v3 实际状态
v3 架构通过 `FModulePropertyWriter::SetProperty` (`Private/ModulePropertyWriter.cpp` — 行号随重构漂移,按函数名 grep 定位) inline 写入模块节点的 input pin default value,从根本消除 v2 的 key 解析 + RIP routing + ParameterStore 错位等所有问题。本文描述的 L1-L5 修复方案不再适用 — 实际 fix 是 v3 refactor 整套替换,见 `FModulePropertyWriter.h` `SetProperty` / `SetPropertyCheckedBySpec` / `EnumerateInputPins` 3 个 public API。

## 验证方式

确认 AddVelocityInCone 是 graph-based 的 Python 代码:
```python
avc = unreal.load_object(None, "/Niagara/Modules/Spawn/Velocity/AddVelocityInCone.AddVelocityInCone")
print(type(avc).__name__) # → "NiagaraScript"
```

## 架构偏好(通用)
- 面向对象
- 组合优于继承
- 不增加不必要的实体
- 重构时偏好"数据驱动 + 反射",不是"每个 module 手写适配"

## 相关
- [[llmvfx-emitter-exposed-params-fix]] — 之前的 L1+L2 错误假设(写 RIP 就够),L2 已通过引擎源码确认无效
- [[llmvfx-velocity-rip-slot-mismatch]] — 之前类似 RIP routing 问题
- [[llmvfx-module-category-fix]] — 早期 parser bug

## 关键发现 (stateless module 调查)

`UNiagaraStatelessModule_AddVelocity::BuildEmitterData` (UE 5.7) **直接从 UPROPERTY 读值**:
```cpp
PhysicsBuildData.VelocityRange = BuildContext.ConvertDistributionToRange(LinearVelocityDistribution, ...);
PhysicsBuildData.ConeVelocityRange = BuildContext.ConvertDistributionToRange(ConeVelocityDistribution, ...);
PhysicsBuildData.ConeOuterAngle = ConeAngle;
```

`LinearVelocityDistribution` / `ConeVelocityDistribution` / `ConeAngle` 都是模块的 `UPROPERTY` 字段,**不在 graph 里**作为 input pin 暴露。`AddVelocityInCone` 模块在 graph 中只有 1 个 input pin (`InputMap`)。

## 后果

1. **L2 修复(写 `UpdateScript.RIP` 名字 `Constants.<Emitter>.Module.<Prop>`)完全无效** —— stateless module 编译时读 UPROPERTY,运行时也不会回头查 RIP。
2. **LLMVFX pending properties 写了等于白写** —— 写到了 `System->ExposedParameters` 和 `UpdateScript->RapidIterationParameters`,但 stateless module 不读这些。
3. **`.llmvfx` 用户属性名"Velocity"是 LLMVFX 习惯,但实际 UE 5.7 stateless module 用 "LinearVelocityDistribution" / "ConeVelocityDistribution" (scalar) + "ConeAngle" (float) + "ConeRotation" (rotator)**。

## 用户 .llmvfx 的实际需求

用户写的 `Velocity=[0,0,250]`, `ConeAngle=70` 在 UE 5.7 stateless module 中:
- `Velocity` 不是 UPROPERTY 名
- `VelocityType=InCone` 是默认值外的另一个枚举
- 真实需要的属性: `VelocityType=InCone`, `ConeVelocityDistribution=500.0` (scalar), `ConeAngle=70.0`, `ConeRotation=(0,0,0)`

## 真正的修复方向 (L3+)

LLMVFX 必须 **直接 set stateless module 的 UPROPERTY**(绕过 graph pin + 绕过 RIP):
1. 找到 `NiagaraNodeFunctionCall` 的 `FunctionCall` 指针
2. 强转成 `UNiagaraStatelessModule_AddVelocity*` (或通过反射)
3. `SetLinearVelocityDistribution(...)` / `SetConeAngle(...)` 等 setter

或者: **LLMVFX 在 module type 注册时建立 LLMVFX-user-name → module-UPROPERTY-name 映射**(`Velocity` → `LinearVelocityDistribution` 或 `ConeVelocityDistribution` 看 VelocityType)。

## 架构偏好(通用)
- 面向对象
- 组合优于继承
- 不增加不必要的实体
- 重构时偏好"数据驱动 + 反射",不是"每个 module 手写适配"

## 相关
- [[llmvfx-emitter-exposed-params-fix]] — 之前的 L1+L2 错误假设(写 RIP 就够),L2 已通过引擎源码确认无效
- [[llmvfx-velocity-rip-slot-mismatch]] — 之前类似 RIP routing 问题
- [[llmvfx-module-category-fix]] — 早期 parser bug
