---
name: llmvfx-inputmap-binding-2026-06-17
description: "2026-06-17 深度调查: LLMVFX 在 Niagara 5.7 上 InputMap 模块参数(SpawnCount/VelocityStrength 等)绑定 5+ 种路径全部失败的真实根因。RIP/Exposed/SetVariables/AddAssignmentTarget/节点 default pin 都不行。"
metadata: 
 node_type: memory
 type: feedback
 originSessionId: 8ef05331-2965-41cd-985b-6b9433c4a86e
---

**症状**: 任何用 InputMap 模块(SpawnBurst_Instantaneous/AddVelocityInCone/GravityForce/Drag/ScaleColor 等)的烟花,Asset 已绑 + 编译 0 错 + 模块全在,运行时都是**单白粒子垂直下坠**(引擎 fallback placeholder)。引擎原生 RadialBurst(也是 InputMap 模块)在同一组件上正常炸开 → 排除 actor/视口/编译环境问题。

**关键事实(2026-06-17 验证)**:
- LLMVFX RIP 路径写入了 `Constants.<Emitter>.<Emitter>.<Prop>`(Emitter. 被重写),命名空间 + 格式正确,但 Niagara 5.7 编译时 InputMap 模块 RIP 不可靠
- LLMVFX System Exposed Parameters 路径:参数只落在 system 级参数集里,没有绑到模块上
- LLMVFX `AddParameterModuleToStack`(创建新 SetVariables 节点):拒绝"无法设置外部常量"——InputMap 属性不是 user param
- LLMVFX `UNiagaraNodeAssignment::AddAssignmentTarget`(加到现有 SetVariables 节点):同样拒绝"无法设置外部常量,类型:int32 变量:Emitter.Spawn Count"
- LLMVFX 直接设模块内部 ParameterMapGet default pin:`GetAllPins()` 拿不到动态 default pin(ParameterMapGet 的 default pin 是 AllocateDefaultPins 动态生成,不在静态 pin 列表)
- LLMVFX `ResolveModulePropertyType` 已能正确返回模块 pin 真实名(`Module.Spawn Count` 带空格 + 类型 int32),但找到 pin 后无法设值

**真正根因(2026-06-17 推断)**:
Niagara 5.7 InputMap 模块的参数(SpawnCount/VelocityStrength 等)默认值存在**模块 .uasset 内部**的 ParameterMapGet default pin 上(`UNiagaraNodeParameterMapGet::GetDefaultPin`,Public 方法但返回动态 pin)。LLMVFX 跨模块无法直接访问,因为:
- `UNiagaraNodeParameterMapGet` 在 NiagaraEditor Private header
- `UNiagaraGraph::FindParameterMapDefaultValuePins(FName)` 没有 NIAGARAEDITOR_API 标记,跨 dll 不可见
- `GetDefaultPin` 需要 `FCompileConstantResolver`(复杂构造)

**唯一可靠的 InputMap 参数绑定路径**(Niagara 编辑器用户改模块参数时用的):找到模块 internal graph,遍历找 ParameterMapGet output pin,调 `MapGet->GetDefaultPin(OutputPin)` 拿动态 default pin,用 `NiagaraSchema->TrySetDefaultValue` 设值。这在 NiagaraEditor 进程内能跑,但跨模块 API 限制使 LLMVFX 难以直接调用。

**Workaround / 替代方案**:
1. **CustomHLSL 烟花**:用 `updateModules: [{ type: CustomHLSL, code: "..." }]` 硬编码所有参数(径向方向/速度/重力/颜色),不依赖任何 InputMap 模块参数绑定。这是当前 LLMVFX 唯一能产出可见非 fallback 烟花的路径。CustomHLSL 走 ParticleUpdate script graph 自己的节点,不走模块 InputMap。
2. **手动在 Niagara 编辑器改 SpawnCount**:用户/协作者在编辑器打开生成的 system,点 SpawnBurst 模块,把 SpawnCount 改成期望值,Compile + Save。如果手动改后能炸开 → 确认是 LLMVFX 生成路径问题,需更深架构重构。
3. **架构级修复**(超出单会话):LLMVFX 需重构生成器,绕开 InputMap 模块,改为手动构造模块节点(像引擎 NiagaraEmitterFactoryNew 那样)或在生成时复制并修改模块 .uasset 副本的 default pin。

**当前状态(2026-06-17 提交后)**:
- RIP 路径已用 `FNiagaraUtilities::ConvertVariableToRapidIterationConstantName` 生成正确格式
- SpawnCount int vs float 类型问题已通过查模块 pin 真实类型修复
- Module.→Emitter. 命名空间已修正
- 但 Niagara 5.7 编译时 InputMap RIP 不生效 → 仍单白粒子
- 所有尝试 SetVariables 注入 InputMap 值的方案都被 Niagara validation 拒绝
- 已回退到 baseline 状态(RIP 路径仍尝试,无 SetVariables 注入),生成能跑但仍 fallback

**Why this matters**: 记忆里多条 RIP 修复记录(velocity-rip-slot-mismatch/emitter-exposed-params-fix/stateless-module-uproperty-fix 等)都指向同一根本问题。LLMVFX 需要在架构层换方案(完全绕开 InputMap 模块参数机制,改为 CustomHLSL 或直接构造模块节点),而不是继续在 RIP/Exposed/SetVariables 层打补丁。

**How to apply**: 任何 LLMVFX "单白粒子下坠" bug 报告,先确认 Asset 已绑(已确认),然后直接走 CustomHLSL workaround 出可见效果;真正的 InputMap 参数绑定需要 LLMVFX 架构级重构。
