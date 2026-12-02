---
name: llmvfx-velocity-rip-slot-mismatch
description: "LLMVFX root cause for \"particles stuck at origin\" (2026-06-02 final): ApplyPendingParameterMapProperties routes Velocity/Acceleration RIP to ParticleSpawnScript (historical 2026-06-02 behavior — canonical function name is `ApplyPendingParameterMapProperties` at L1795-1877 in current codebase, doc fossil `ApplyPendingParameterMapPropertiesToNodes` is wrong function name + beyond EOF line range; current 2026-06-04+ refactor iterates all 4 script slots), but AddVelocity module is ParticleUpdate stage — UE 5.8 (Niagara 5.8) moves the node to Update script at compile time, so RIP never reaches the runtime reader. Plus NiagaraComponent.Asset is null on vfx generate, requiring manual bind."
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

## 真正根因 (2026-06-02 完整链)

**用户报告**："粒子还是原地超大亮点" — 实际意思是粒子完全不动（"原地"） + 看起来很大（"超大亮点"，因 SpriteSize=100 + 喷射距离短）。

**修复链**（三件事都做了才能动起来）：

### 1. LLMVFXGenerator.cpp: RIP 路由错（核心）
`Plugins/LLMVFX/Source/LLMVFXEditor/Private/LLMVFXGenerator.cpp` (注: 原 doc fossil `LLMFXEditor` 漏 V, 真实路径是 `LLMVFXEditor`; 原 line ~3137 是 fossil 误标, file 实际只 2136 行, 真实 function `ApplyPendingParameterMapProperties` 在 **L1795-1877**) 注释写 "AddVelocity.Velocity is set on SpawnScriptProps.Script" — **错的**。原因：

- LLMVFX 走 `ScriptSrc->NodeGraph->GetNodesOfClass` 时，所有 module node（包括 AddVelocity）**先出现在 uncompiled graph 的某个 script slot**
- 但 UE 5.8 (Niagara 5.8) emitter compilation 时，**把 AddVelocity / Gravity / Acceleration 等 Update stage module 从它们所在 script 物理移到 ParticleUpdateScript**
- LLMVFX 不知道这个 move，RIP 写到原位置
- runtime 时 AddVelocity 节点从 ParticleUpdateScript 读 RIP，**那里没有值** → Velocity=0 → 粒子没动

> 历史 note (2026-06-02): 原 doc fossil `ApplyPendingParameterMapPropertiesToNodes` 是 function name 误标, 实际是 `ApplyPendingParameterMapProperties` (无 `ToNodes` 后缀); 原 doc line range `~3016-3303` / `~3137-3150` 超出 file EOF ~880 行是 fossil drift。真实函数定义 L1795 + call site L464 + `AddPendingParameterMapProperty` declaration L1392-1404 全部 1:1 verified。当前 (2026-06-04+) refactor 用 4-slot iteration (L1817-1822 FScriptSlot Slots[]) 替代单一 PreferredSlotLabel 路由。

**修复**：把 `PreferredSlotLabel` 路由从 ParticleSpawnScript 改到 ParticleUpdateScript：
- `Velocity`, `Acceleration` → `ParticleUpdateScript`（Update stage module）
- `Color`, `SpriteSize`, `Lifetime` → 保留 `ParticleSpawnScript`（SetVariables node 留在 Spawn stage）

### 2. NiagaraComponent.Asset 是 null
`vfx generate` 创建 .uasset 但**不绑 actor 的 NiagaraComponent.Asset**。必须手动：
```bash
set /Actor/{name}/NiagaraComponent0/Asset /Game/VFX/{name}.{name}
```
验证：尝试设 'X' 失败时报 "DeserializeProperty ObjectProperty: FAILED to set Asset - all asset loading methods returned nullptr" → Asset 是 null。

### 3. 视觉参数没调对
之前 SpriteSize=100 + Velocity=25 + Lifetime=4s → 4s 飞 100cm，挤在一起 = "超大亮点"。改 SpriteSize=20, Velocity=50/80, Lifetime=4s 后能看见清晰的喷射柱。

## 验证方法

**log 关键字符串**（vfx generate 后 grep）：
- `Set Velocity on ParticleUpdateScript via RapidIterationParameters` ← 路由对
- `Set Velocity on ParticleSpawnScript via RapidIterationParameters` ← 路由错（应被修复）

**PIE 视觉证据**：
- 修复前：单一亮点（粒子没动）
- 修复后：能看到红色/绿色粒子柱从 actor 位置向上飞

## 之前 memory 错的地方

- ❌ "InputMap RIP binding broken" — RIP 写入机制是工作的，但**写错位置**
- ❌ "SetRapidIterationParameter 走 ParticleSpawnScript.RIP" — 是的，但**该走 Update**
- ❌ "fall back 顺序会工作" — 实际上 fxxk：检查 `Velocity -> ParticleSpawn first -> no AddVelocity node -> continue -> try EmitterSpawn -> try EmitterUpdate -> try ParticleUpdate -> SET`，**理论**上能 work，但 RIP **fall back 时不保证 RIP 名字正确**。直接走 UpdateScript 更安全

## 周边踩坑 (2026-06-02)

- **UE 5.8 Python 删了 NiagaraSystem.Emitters**（不是 EmitterHandles，EmitterHandles 是 protected），Python 拿不到 emitter handles
- **`nc.get_instance()` 删了** — UE 5.8 用 `nc.GetSystemInstanceController()` 但这是 shared ptr
- **`vfx inspect --modules` 不返回数据**（preflight 警告 flag 不支持但实际执行没结果） — **[FIXED 2026-06-28]** VfxInspectCommand now properly implements --modules (graph node count per script stage) and --renderers (type classification) flags
- **新 Python 文件触发 "Unknown command: python" bug**（新增的 debug python 脚本都会遇到），reload 列在 help 但调用报 unknown — **需 restart editor**
- **`vfx generate` log 中所有 module node 都在 ParticleUpdateScript**（uncompiled graph 实际是 PUS），stack graph 编译后才真正 split 到各自 stage
- **`[TestEmitter] EmitterSpawnScript has status 0 — forcing recompile`** 总是出现 = 正常（LPS 系统）
- **PIE 截图 2-4s 后拍**：lifetime 太短看不到"流"形态
- **NiagaraActor 复制时**：要重新 set Asset + Location
- **截图是俯视角度**：Z 轴速度飞出的粒子在屏幕外，需调 camera 角度
- **focus /Actor/{name}** 在 PIE 前调用，让 PIE camera 跟随
