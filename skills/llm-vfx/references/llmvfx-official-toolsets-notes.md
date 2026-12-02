# 官方 NiagaraToolsets 经验吸收（适度模仿 · 引擎无关部分）

来源：`Engine/Plugins/Experimental/Toolsets/NiagaraToolsets/Content/Python/skills/`
（UE 5.8 实验性官方插件，"A collection of tool calls allowing an AI assistant the
ability to interact with Niagara"。**插件本身 5.8 才有，不能依赖**；本文只吸收与
引擎版本无关的作者经验，供写/审 .llmvfx 时使用。版本结论见文末。）

## 基础（fundamentals.py）

- **Loop Behavior 是头号校验点**：Once / Infinite / Multiple，"Always verify the
  loop behavior matches intent"。burst（打击/死亡/爆炸）→ Once；持续（火焰/idle）→
  Infinite。这正是 2026-09-24 一次修复所针对的「无限循环下落」症状根因之一。
- **stack 顺序规则**：一次性常量 → 对应 scope 的 Spawn；随输入每帧重算 → System/
  Emitter Update；每粒子初始化 → Particle Spawn（InitializeParticle 先于任何 Set/
  override）；Particle Update 内固定顺序 = Forces → Collision → velocity solve
  （**solve 每帧恰好一次**）。
- **随机值**：需求带区间（"10 到 20"）时用模块自带 min/max 模式，别挑单值。
- **坐标系**：最常见的错误是"系统挂在 actor 上所以选 Local Space"——attach 控制
  生成原点，space 控制生成后行为，两回事。默认 World Space，粒子需刚体跟随 actor
  才用 Local。模块可声明独立 space（GravityForce 等的 Coordinate Space pin）。
- **LWC**：Position 类型保持 Position，别转 Vector（除非无解）。
- **HLSL 表达式是最后手段**：优先 dynamic input / 模块配置（LLMVFX 的 CustomHLSL
  对应官方这条——官方也是"能不用就不用"）。
- **CustomHLSL 硬规则**（custom_hlsl.py）：
  - CPU VM 和 GPU 都要能编译；`smoothstep` 等 intrinsic 在 CPU VM 未实现，
    **不能依赖引擎报错**——引擎侧原始行为是静默分叉（CPU VM 与 GPU 侧结果可能不同），
    所以插件在**编译前**用 Stage 1 preflight 规则 `custom_hlsl_smoothstep_unsupported`
    主动拦截并阻断生成。只 stick to 基础 math/trig（sin/cos/rcp/abs/min/max）。
  - 作用域：Particle 表达式可读 Emitter/System；Emitter 表达式**不能**读 Particles。
  - 官方形态是"单 rvalue、无变量声明、无 return"的 inline 表达式；LLMVFX 的
    多语句 CustomHLSL 是模块级扩展，约束按 llmvfx-parser-debug 技能的 Spawn vs
    Update 阶段规则执行。
- **材质**：优先材质实例；粒子双面可见要开 Two Sided；renderer 类型要的正确 usage
  flag（Used with Niagara Sprites/Ribbons/Mesh Particles）最小集；Masked 优先于
  Translucent。
- **验证意图**：改完系统后，追每个 velocity 模块和外观模块的完整输入链，"验证
  resolved 行为匹配 stated intent，而非 authored intent"。

## 渲染器（renderers.py）

- 选型：Sprite=默认（面向相机卡面）；Mesh=大块 3D（碎片/弹片/主体）；Ribbon=拖尾/
  光束（依赖有序粒子）。
- **Light / Decal / Component 三个渲染器 CPU-only，出现即把整个 emitter 锁 CPU**：
  - Light：只做主角点缀，低数量短命，低端平台关掉。
  - Decal：生成后静止，forces/velocity 对它无效（位置在 spawn 定死）。
  - Component：每粒子一个 BP/Actor，非常贵，只做 set piece。
- **静默失败的材质依赖**（LLM 看资产看不见的坑）：
  - Dynamic Material Parameters：材质没声明匹配节点（index + 通道布局对）→ 写入
    **无错误无警告地丢弃**。
  - SubUV/flipbook：渲染器 sub-image 网格 = 纹理、Update 里有 SubUV 动画模块、
    模块的 renderer-info 输入指向消费渲染器——三件事必须同时成立。
- Sort mode 默认 None 且应保持（其他模式加 GPU 开销 + index buffer 内存）。

## 性能（optimization.py）

- **emitter 合并是第一杠杆**，三个模式：一个 emitter 多渲染器（sim 成本付一次）；
  N 个近似 emitter 换成 1 个 emitter + N 个 spawn 模块按 spawn group 区分；跨
  emitter 读用 Attribute Reader 而非 Event Handler（后者每次跨界更贵）。
- GPU 判据：粒子数明显超 ~100 且非 gameplay 关键/轮廓；移动端常 GPU-bound，简单
  sim 留 CPU。
- 大 burst 分帧生成（单帧大 spawn 会 hitch CPU）。
- Bounds：Fixed 最便宜且 CPU/GPU 通吃；Dynamic 仅 CPU 且每帧重算；GPU emitter 要
  per-instance bounds 用 Programmable。
- Effect Types 是共享资产，别擅自新建（与使用方的 FX 规范相关的判定）。

## 与 LLMVFX 架构的关系（为什么"适度"）

| 官方做法 | 是否吸收 | 理由 |
|---|---|---|
| 上面的作者经验（本文） | ✅ 全文吸收 | 纯知识，零依赖 |
| `ApplyStackIssueFix`（借 Niagara 编辑器 stack issue 自动修） | ⭕ 思路已有 | LLMVFX Stage 3 PostCompileCollector 已做同类事（compile events 采集）；保持 |
| 模板复制 + `FNiagaraExt_*` 结构化增量编辑 | ❌ 不抄 | LLMVFX 是 DSL 全量声明式生成（一次成图），不是交互式增量编辑；模板路线与 DSL 语义相抵 |
| 直接调官方插件 API（CreateNiagaraSystem/AddModule…） | ❌ 不用 | 插件 5.8 才有；本技能发版面 5.5-5.8 |
| `FNiagaraExt_StackItemReference` 定位（emitter→group→module） | ⭕ 借鉴思路 | LLMVFX 的诊断定位用 `Emitters[i].Stage[j]`，够用；升级价值低 |

## 版本兼容结论（2026-09-24 实测，覆盖 5.3 / 5.5 / 5.6 / 5.7 / 5.8）

- `SpawnBurst_Instantaneous.uasset`：**5.3 起就叫这个名**（bare `SpawnBurst`
  资产从未存在于任何版本，只是 DSL 文档写法）→ parser canonical 化全版本安全。
- `ENiagara_EmitterStateOptions`（/Niagara/Enums/ 内容枚举，值名 Infinite=0/
  Once=1/Multiple=2 在 DisplayName，entry 名是 NewEnumeratorN）：5.3 起存在 →
  WriteModuleRip 的 LoadObject 路径全版本安全（且 nullptr 失败自动降级到警告）。
- `HasActiveCompilations()`：5.5/5.6/5.7/5.8 都有（注意旧版头文件在 `Classes/`
  不在 `Public/`，grep 别找错地方）。
- 本次 2026-09-24 的全部修复无 5.8-only API，5.5-5.8 直接可用。
