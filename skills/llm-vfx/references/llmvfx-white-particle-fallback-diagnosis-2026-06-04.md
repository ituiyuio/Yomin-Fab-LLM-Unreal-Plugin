---
name: llmvfx-white-particle-fallback-diagnosis-2026-06-04
description: "2026-06-17 修正: '单粒子垂直下坠' 不一定是 Asset 没绑 fallback —— 对照样本(已知烟花)Asset 已绑+编译通过+模块全在 仍单粒子下坠。真根因待定(RIP 参数失效/视口预览/SpawnBurst 时序)。诊断先验证 RIP 实际值。"
metadata: 
 node_type: memory
 type: feedback
 originSessionId: 8ef05331-2965-41cd-985b-6b9433c4a86e
---

**2026-06-17 重大修正**: 之前的诊断公式(asset_path==null → 引擎 fallback)被推翻。实测一个对照样本(用户曾验证可用的烟花) 在 Asset 已绑定 + 编译无错 + 模块全在(emitters/renderers 齐全)的情况下 **依然单粒子垂直下坠**。因此"单粒子下坠"不能简单归因于 Asset 没绑。

**当前已知事实(2026-06-17)**:
- LLMVFX 生成的样本 和 对照样本都表现为单粒子下坠
- 两者结构相同: SpawnBurst_Instantaneous + AddVelocityInCone + GravityForce + Drag + ScaleColor
- vfx export 显示用户指定的数值参数(SpawnCount/VelocityStrength/ConeAngle/Gravity/Drag)在导出 JSON 的 module.properties 里全空 —— Serializer 不序列化 RIP 值,所以 export 无法判断参数是否生效
- generate 日志显示 RIP 写入到全部 4 个 script(ParticleSpawn/Update + EmitterSpawn/Update),key 格式 `Constants.{Emitter}.{Module}.{Prop}`
- 编译无错、模块无报错

**最可能根因(待验证)**: AddVelocityInCone 的 VelocityStrength/ConeAngle RIP 没真正作用到粒子 → 粒子无初速度 → 只有 Gravity → 全部从原点垂直下坠叠成"单粒子"。但对照样本(若参数在 pin 上而非 RIP)也下坠,说明可能还有更底层原因(视口 NiagaraActor 预览不循环重置 SpawnBurst / SimTarget CPU vs GPU / 组件激活时序)。

**修正后的诊断顺序**:
1. 不要再假设 Asset 没绑 —— 先 `call /Actor/{name}/Niagara GetAsset` 确认绑了
2. 用 debug_burst(需修 Python API) 或 python 读取系统编译后 RIP 实际值,确认 SpawnCount/VelocityStrength 是否非 0
3. 对照测试: 用 SpawnRate(连续)替代 SpawnBurst(一次性),排除视口循环预览时序问题
4. 对照测试: 用 CustomHLSL 硬编码径向速度(绕开 AddVelocityInCone 的 InputMap/RIP 绑定)

**Why this matters**: 旧记忆把大多数相似症状都导向"绑 Asset"这条捷径,导致 2026-06-17 在 Asset 已绑的情况下误判,浪费一轮诊断。Asset 绑定仍是必要检查项,但不再充分。

[[llmvfx-velocity-rip-slot-mismatch]] [[llmvfx-v12test3-real-root-cause]] [[llmvfx-emitter-exposed-params-fix]] [[llmvfx-stateless-module-uproperty-fix]]
