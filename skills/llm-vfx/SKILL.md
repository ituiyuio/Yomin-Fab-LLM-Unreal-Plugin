---
name: llm-vfx
description: |
  Niagara VFX DSL 生成技能。当用户需要：
  (1) 创建粒子效果、特效系统的 DSL 定义（.llmvfx 文件）
  (2) 将特效描述转换为 llmvfx JSON 格式
  (3) 理解 Niagara 模块系统和粒子属性
  (4) 需要特效代码示例（火焰、烟雾、爆炸、魔法等）
  (5) 修改或扩展现有 llmvfx 文件
  请使用此技能。
---

# LLM VFX - Niagara System DSL

## File Format

VFX 定义使用 `.llmvfx` 扩展名，格式为 JSON。

## Reference Files

**Niagara Module Schema**: `Plugins/LLMVFX/Content/Schemas/NiagaraModuleSchema.llmvfxschema` - 包含所有 Niagara Spawn/Update 模块的完整定义、属性类型、默认值

**导出 Schema**: 在编辑器中点击 "Export Module Schema" 按钮生成最新模块定义

**子 Skill**: 另见 [llmvfx-parser-debug](llmvfx-parser-debug/SKILL.md) - 排查 .llmvfx 解析失败时的诊断步骤。

### 完整结构

```json
{
  "$schema": "https://example.com/schemas/llmvfxschema-v1.json",
  "name": "EffectName",
  "version": "1.0",
  "description": "Effect description",
  
  "userParameters": [...],
  "emitters": [...]
}
```

## Core Concepts

### 视觉构成契约（默认不要只交付一团喷发）

编译成功只证明图能运行，不证明它是一个合格的游戏特效。写 DSL 前先写出事件语义与时间结构，再选图元；不要把不同事件做成同一份 `SpawnBurst + AddVelocityInCone + Drag + ScaleColor` 的换色副本。

- **英雄技能 / 升级 / Boss 阶段**：默认使用 3–5 个有分工的发射器，至少覆盖「预兆 / 主体 / 余韵」中的两个时间阶段。例如地面符文 + 螺旋 Ribbon + 核心闪光 + 抛射余烬。
- **普通命中 / 攻击**：可以更短，但至少让主体与辅助粒子在轮廓或时间上不同。斩击优先考虑 Ribbon 的扫掠轮廓；实体碎块使用 Mesh；Sprite 负责闪光、符文与软粒子；Light 只做点缀，不承担形状。
- **环境 / 天气**：允许单发射器，但必须有明确的空间分布、粒子相位/尺寸/速度变化，不能把所有粒子叠在系统原点。
- **`DefaultSpriteMaterial` 只用于诊断探针**。生产特效必须选择或生成与形状相符的材质，并在编辑器中启用对应 Niagara usage。显式材质路径错误必须修复，不能接受静默回退到默认圆点。
- **生命周期曲线用归一化年龄计算绝对值**，例如 `Particles.SpriteSize = BaseSize * (1.0 - age)`。不要用每帧 `*=` 充当曲线；那会随帧率改变并产生不可控的指数塌缩。
- **用 `UniqueID` 做确定性的相位、方向与尺寸差异**，不要给所有粒子完全相同的参数。需要随机外观时使用 hash/frac，而不是依赖未接入的随机表达式。
- **世界空间绝对运动必须锚到播放位置**：先写 `Particles.Position = Engine.Owner.Position;`，再用 `Particles.Position += LocalOffset;` 加偏移。直接每帧写固定 Position 会把效果拉回世界原点。
- **验收必须包含真实画面**：至少检查出现时刻、中段轮廓、衰减与 Once 完成。`vfx inspect --doctor`、模块数量、uasset 落盘都不能代替视觉验收。

**分层实样的参照位置**：插件自带示例目录 `Plugins/LLMVFX/Examples/` 里是最小可运行 DSL（如 `SimpleSparkle.llmvfx`），可直接 `vfx generate` 成资产或改写成自己的效果。**本技能不附带任何现成的 VFX 资产**（uasset / 材质 / 关卡都不带）——下文的 `<YourSystem>` 一律是占位符（表示你自建的 NiagaraSystem），需要你自己先按「Generation & Validation」段的 `vfx generate` 示例把资产生成出来，再拿它当参照。你的工程里若建了隔离预览资产（例如 `/Game/<YourSystem>/<YourSystem>` + 同名隔离预览关卡 + `Materials/*.llmmat` 程序化材质），就以它为参照对照「分层 + 锚点」写法。预览关卡使用 GameModeBase，避免工程自带的玩家/CameraDirector 干扰。学习它的分层与锚点写法，不要原样复制成所有事件的唯一模板。

### User Parameters

运行时可控参数，**必须使用 `User.` 前缀**：

```json
"userParameters": [
  {
    "name": "User.SpawnRate",
    "type": "Float",
    "default": 100.0
  },
  {
    "name": "User.Color",
    "type": "Vector4",
    "default": [1.0, 0.5, 0.0, 1.0]
  }
]
```

**Types:** `Float`, `Int`, `Bool`, `Vector2`, `Vector3`, `Vector4`, `Color`。**`Vector4` 与 `Color` 不可混用**（2026-12-01 修正：此前 builder 把两者合流成同一条 R/G/B/A 输出分支）：`Vector4` → Niagara `Vector4f`(`FVector4f`)，pin 文本 `X=.. Y=.. Z=.. W=..`；`Color` → `LinearColor`(`FLinearColor`)，pin 文本 `R=.. G=.. B=.. A=..`。写错**不报错**，只会被静默丢弃（pin 保持 0 值，shader 收到 `float4(0,0,0,0)` —— 症状：颜色参数全黑/全透明）。

### Emitter Structure

```json
{
  "name": "EmitterName",
  "enabled": true,
  "particleAttributes": {...},
  "spawnModules": [...],
  "updateModules": [...],
  "simulationModules": [...],
  "emitterUpdateModules": [...],
  "renderers": [...]
}
```

> **Note:** `spawnModules` + `updateModules` 是推荐的规范格式（按 stage 分类）。`simulationModules` 是便捷快捷方式 — 解析器会根据 registry 元数据自动路由每个模块到正确的 stage。`emitterUpdateModules` 是 emitter 级别的 update 模块（区别于 particle 级别的 `updateModules`）。

### Particle Attributes

```json
"particleAttributes": {
  "Particles.Lifetime": 3.0,
  "Particles.SpriteSize": [10.0, 10.0],
  "Particles.Color": [1.0, 1.0, 1.0, 0.8],
  "Particles.Velocity": [0, 0, 100],
  "Particles.Mass": 1.0,
  "Particles.RandomSeed": "Random(0, 1000)"
}
```

**Common Attributes:**
- `Particles.Lifetime` - 生命周期(秒)
- `Particles.SpriteSize` - 精灵尺寸 [X, Y]
- `Particles.Color` - 颜色 [R, G, B, A]
- `Particles.Velocity` - 初速度 [X, Y, Z]
- `Particles.Mass` - 质量
- `Particles.UniqueID` - 唯一ID
- `Particles.Position` - 位置
- `Particles.NormalizedAge` - 归一化年龄(0-1)

## Spawn Modules

### SpawnRate

```json
{
  "type": "SpawnRate",
  "enabled": true,
  "properties": {
    "SpawnRate": 50.0
  }
}
```

### SpawnBurst_Instantaneous

```json
{
  "type": "SpawnBurst_Instantaneous",
  "properties": {
    "SpawnCount": 100,
    "SpawnTime": 0.0
  }
}
```

> **Schema canonical name**: UE 5.7+ Niagara 重命名了此模块为 `SpawnBurst_Instantaneous`, SKILL.md / `.llmvfxschema` / Preflight coverage 全部按 canonical 报告。generator alias map 仍兼容 bare `SpawnBurst` (旧名) → 同模块, 但 schema 验证/Preflight 会按 canonical 输出。详见 `references/llmvfx-module-names.md` 的 Common Mistakes 表。

## Update Modules

### GravityForce

```json
{
  "type": "GravityForce",
  "properties": {
    "Gravity": [0, 0, -980]
  }
}
```

### AddVelocity

```json
{
  "type": "AddVelocity",
  "properties": {
    "Velocity": [0, 0, 50]
  }
}
```

### CustomHLSL

```json
{
  "type": "CustomHLSL",
  "name": "EffectName",
  "enabled": true,
  "code": "
    // HLSL code here
    Particles.Position.z += Engine.DeltaTime * 50.0;
  "
}
```

**Available Variables in HLSL:**
- `Engine.DeltaTime` - 帧间隔时间。**UE 5.8 实测：裸 `Engine.DeltaTime` / `Engine.Time` 未声明（'undeclared' at NiagaraEmitterInstance.ush），必须写 `Engine.` 前缀**（2026-09-25 全库修复）
- `Engine.Time` - 全局时间（同上，必须带前缀）
- `Particles.*` - 粒子属性。**不要在动态 if/else 分支里写粒子属性**（整条 `Particles.Color = ...` 或分量写）——VM 无法把分支内的值合并回分支外，报 "branch_flatten_temp has no valid offset" 或 "Component selction_result of variable selction_result has no valid offset"（selection 临时量变体）；需要分支语义就写成完全无分支的 step/lerp 算术。**触发条件是分支、不是分量写本身** —— 分支外的 `Particles.Position.x = ...` 实测 0 错（2026-12-01 实测）。旧写法曾被隐式 `Update/Color/Color` 的死代码消除掩盖，2026-12-01 移除该模块后才暴露（2026-09-25 全库修复 → 2026-12-01 再修正）
- `User.*` - 用户参数（需在 DSL `userParameters` 声明，生成器会创建到 ExposedParameters——2026-09-25 前 SetUserParameters 是空壳，声明了也不生效）。**声明类型决定 pin 文本格式**：`Vector4` → `X=.. Y=.. Z=.. W=..`，`Color` → `R=.. G=.. B=.. A=..`（写错不报错，只会被静默丢弃 ⇒ shader 收到 `float4(0,0,0,0)`）
- `snoise(float3)` - Simplex noise 函数
- `lerp(a, b, t)` - 线性插值
- `saturate(x)` - 限制到 0-1
- `length(v)`, `normalize(v)` - 向量运算

## Renderers

### Sprite Renderer

```json
{
  "type": "NiagaraSpriteRenderer",
  "enabled": true,
  "properties": {
    "Material": "/Game/Materials/M_Effect",
    "FacingMode": "FaceCamera",
    "Alignment": "Unaligned",
    "SortMode": "SortByDepth",
    "bUseColor": true
  }
}
```

**FacingMode:** `FaceCamera`, `Velocity`, `Custom`
**Alignment:** `Unaligned`, `Aligned`
**SortMode:** `SortByDepth`, `SortYoungestFirst`, `SortOldestFirst`

### Mesh Renderer

```json
{
  "type": "NiagaraMeshRenderer",
  "properties": {
    "Mesh": "/Game/Meshes/SM_Cube",
    "Material": "/Game/Materials/M_Cube"
  }
}
```

### Ribbon Renderer

> 下面的 `Material` 是**占位路径**，必须替换成你自己创建/选用的 Ribbon 材质资产（并启用 Niagara Ribbons usage）。本技能不附带现成 Ribbon 材质；路径写错时 `vfx generate` 会以 `Failed to load object for renderer property 'Material'` 失败，**不会**静默回退到默认圆点。

```json
{
  "type": "NiagaraRibbonRenderer",
  "properties": {
    "Material": "/Game/Materials/M_Ribbon",
    "FacingMode": "Screen",
    "Shape": "MultiPlane",
    "MultiPlaneCount": 2,
    "TessellationMode": "Custom",
    "TessellationFactor": 8,
    "bLinkOrderUseUniqueID": true,
    "bCastShadows": false
  }
}
```

Ribbon 的发射器仍然生成一串粒子；在 `CustomHLSL` 中用 `Particles.UniqueID` 计算路径，写 `Particles.RibbonLinkOrder`（浮点顺序）与 `Particles.RibbonWidth`（世界宽度）。不写 `RibbonID` 时整枚发射器是一条带；多条独立带优先拆成多个 emitter。路径若使用绝对坐标，必须锚到 `Engine.Owner.Position`。

## System Properties

```json
"systemProperties": {
  "Duration": 0.0,
  "Loop": true,
  "MaxInstances": 1,
  "WarmupTime": 1.0
}
```

> **Runtime support (tool-fix-92 P0 doc-fossil):** Of the 4 fields above, only **`WarmupTime`**
> is currently wired to a real UE 5.8 API (`UNiagaraSystem::SetWarmupTime`). The other 3
> (`Loop`, `Duration`, `MaxInstances`) emit an explicit `LogLLMVFXEditor: Warning` and are
> silently skipped — they were previously corrupting `WarmupTime` with inverted logic
> (`Loop=true` → kept current value, `Loop=false` → forced to 0). Configure those 3 via:
> - **`Loop`**, **`Duration`** → per-Emitter `EmitterState` module's `LoopBehavior`
>   (`Infinite` / `Once` / `Multiple`) and `LoopDuration` properties.
> - **`MaxInstances`** → the system's `UNiagaraEffectType` asset, *Scalability Settings
>   → Max Effect Type Instances*.

## Example: Fire

> 以下是帮助理解字段的最小语法例，不是可直接整库套用的视觉模板。实际交付仍需遵守上方的视觉构成契约，并替换诊断用默认材质。

```json
{
  "$schema": "https://example.com/schemas/llmvfxschema-v1.json",
  "name": "FireEffect",
  "version": "1.0",
  "description": "Realistic fire with smoke",

  "userParameters": [
    { "name": "User.Intensity", "type": "Float", "default": 1.0 },
    { "name": "User.Color", "type": "Vector4", "default": [1.0, 0.6, 0.1, 0.9] }
  ],

  "emitters": [
    {
      "name": "Flames",
      "enabled": true,
      "particleAttributes": {
        "Particles.Lifetime": 1.5,
        "Particles.SpriteSize": [30, 30],
        "Particles.Color": [1.0, 0.6, 0.1, 0.9]
      },
      "spawnModules": [
        {
          "type": "SpawnRate",
          "properties": { "SpawnRate": 80 }
        }
      ],
      "updateModules": [
        {
          "type": "CustomHLSL",
          "name": "FireBehavior",
          "code": "
            float t = Engine.Time;
            float age = Particles.NormalizedAge;
            
            // 向上飘动
            Particles.Position.z += Engine.DeltaTime * (30.0 + age * 20.0);
            
            // 噪声扰动
            float noiseX = snoise(float3(Particles.Position.xy * 0.05, t * 0.5));
            float noiseY = snoise(float3(Particles.Position.xy * 0.05 + 100.0, t * 0.5));
            Particles.Position.x += noiseX * Engine.DeltaTime * 10.0;
            Particles.Position.y += noiseY * Engine.DeltaTime * 10.0;
            
            // 颜色随生命周期变化：黄 -> 橙 -> 红
            float4 yellow = float4(1.0, 0.9, 0.2, 1.0);
            float4 orange = float4(1.0, 0.5, 0.0, 0.8);
            float4 red = float4(1.0, 0.1, 0.0, 0.0);
            
            float4 early = lerp(yellow, orange, saturate(age / 0.3));
            float4 late = lerp(orange, red, saturate((age - 0.3) / 0.7));
            Particles.Color = lerp(early, late, step(0.3, age));
            
            // 尺寸由年龄直接求值，不做帧率相关的逐帧累乘
            Particles.SpriteSize = float2(30.0, 30.0) * (1.0 - age * 0.3);
          "
        }
      ],
      "renderers": [
        {
          "type": "NiagaraSpriteRenderer",
          "properties": {
            "FacingMode": "FaceCamera",
            "bUseColor": true
          }
        }
      ]
    }
  ]
}
```

## Example: Smoke

```json
{
  "name": "SmokePuff",
  "version": "1.0",
  "emitters": [
    {
      "name": "Smoke",
      "particleAttributes": {
        "Particles.Lifetime": 4.0,
        "Particles.SpriteSize": [50, 50],
        "Particles.Color": [0.5, 0.5, 0.5, 0.6]
      },
      "spawnModules": [
        { "type": "SpawnRate", "properties": { "SpawnRate": 20 } }
      ],
      "updateModules": [
        {
          "type": "CustomHLSL",
          "code": "
            float age = Particles.NormalizedAge;
            
            // 缓慢上升
            Particles.Position.z += Engine.DeltaTime * 40.0;
            
            // 扩散（4 秒生命周期内由 50 增至 90）
            Particles.SpriteSize = float2(50.0, 50.0) * (1.0 + age * 0.8);
            
            // 淡出
            Particles.Color.a = 0.6 * (1.0 - age * 0.8);
            
            // 旋转（角度制）
            Particles.SpriteRotation = age * 200.0;
          "
        }
      ]
    }
  ]
}
```

## Example: Explosion

```json
{
  "name": "Explosion",
  "version": "1.0",
  "emitters": [
    {
      "name": "Burst",
      "particleAttributes": {
        "Particles.Lifetime": 1.0,
        "Particles.SpriteSize": [20, 20],
        "Particles.Color": [1.0, 0.8, 0.2, 1.0]
      },
      "spawnModules": [
        {
          "type": "SpawnBurst_Instantaneous",
          "properties": { "SpawnCount": 200, "SpawnTime": 0.0 }
        }
      ],
      "updateModules": [
        {
          "type": "CustomHLSL",
          "code": "
            float age = Particles.NormalizedAge;
            
            // 径向高速扩散；不要 normalize 本示例中从未初始化的 Velocity
            float id = float(Particles.UniqueID);
            float z = sin(id * 1.754877366);
            float radial = sqrt(max(0.0, 1.0 - z * z));
            float angle = id * 2.39996323;
            float3 dir = float3(radial * cos(angle), radial * sin(angle), z);
            float speed = 200.0 * (1.0 - age);
            Particles.Position += dir * Engine.DeltaTime * speed;
            
            // 尺寸快速缩小
            Particles.SpriteSize = float2(20.0, 20.0) * (1.0 - age * 0.5);
            
            // 颜色：亮黄 -> 暗红 -> 消失
            Particles.Color = lerp(
              float4(1.0, 0.9, 0.3, 1.0),
              float4(0.5, 0.1, 0.0, 0.0),
              age
            );
          "
        }
      ]
    }
  ]
}
```

## Example: Magic Sparkles

```json
{
  "name": "MagicSparkles",
  "version": "1.0",
  "emitters": [
    {
      "name": "Sparkles",
      "particleAttributes": {
        "Particles.Lifetime": 2.0,
        "Particles.SpriteSize": [8, 8],
        "Particles.Color": [0.2, 0.8, 1.0, 1.0]
      },
      "spawnModules": [
        { "type": "SpawnRate", "properties": { "SpawnRate": 30 } }
      ],
      "updateModules": [
        {
          "type": "CustomHLSL",
          "code": "
            float t = Engine.Time;
            float id = float(Particles.UniqueID);
            
            // 螺旋运动，锚到系统播放位置
            float radius = 50.0;
            float angle = id * 0.1 + t * 2.0;
            Particles.Position = Engine.Owner.Position;
            Particles.Position += float3(cos(angle) * radius, sin(angle) * radius, Particles.Age * 20.0);
            
            // 闪烁
            float twinkle = sin(t * 8.0 + id) * 0.5 + 0.5;
            Particles.Color.a = twinkle;
            
            // 尺寸脉动
            Particles.SpriteSize = float2(8.0, 8.0) * (0.8 + twinkle * 0.4);
          "
        }
      ]
    }
  ]
}
```

## Example: Liquid Glass (Procedural Surface)

```json
{
  "name": "LiquidGlass",
  "version": "2.0",
  "userParameters": [
    { "name": "User.ShapeSize", "type": "Vector3", "default": [200, 150, 15] },
    { "name": "User.CornerRadius", "type": "Float", "default": 30 },
    { "name": "User.MorphIntensity", "type": "Float", "default": 0.15 },
    { "name": "User.HoverIntensity", "type": "Float", "default": 0.0 }
  ],
  "emitters": [
    {
      "name": "Surface",
      "particleAttributes": {
        "Particles.Lifetime": 1.0,
        "Particles.SpriteSize": [4, 4],
        "Particles.Color": [0.92, 0.96, 1.0, 0.35]
      },
      "spawnModules": [
        { "type": "SpawnRate", "properties": { "SpawnRate": 2048 } }
      ],
      "updateModules": [
        {
          "type": "CustomHLSL",
          "code": "
            // Grid spawn
            int GridResX = 64;
            int GridResY = 48;
            int GridIndex = Particles.UniqueID % (GridResX * GridResY);
            float2 GridUV = float2(
              (GridIndex % GridResX) / float(GridResX - 1),
              (GridIndex / GridResX) / float(GridResY - 1)
            );
            
            // Base position
            float3 BasePos;
            BasePos.x = (GridUV.x - 0.5) * User.ShapeSize.x;
            BasePos.y = (GridUV.y - 0.5) * User.ShapeSize.y;
            BasePos.z = 0.0;
            
            // Corner radius masking
            float2 AbsPos = abs(BasePos.xy);
            float2 CornerDist = AbsPos - (User.ShapeSize.xy * 0.5 - User.CornerRadius);
            float CornerSDF = length(max(CornerDist, 0.0));
            float CornerMask = CornerSDF < User.CornerRadius ? 1.0 : 0.0;
            
            // Flowing noise
            float t = Engine.Time * 0.8;
            float2 NoisePos = GridUV * 2.0 + float2(t * 0.05, t * 0.03);
            float FlowZ = snoise(NoisePos) * User.MorphIntensity * User.ShapeSize.z;
            
            // Hover bulge
            float3 MorphOffset = float3(0, 0, FlowZ);
            if (User.HoverIntensity > 0.01) {
              float2 CenterDir = GridUV - 0.5;
              float CenterDist = length(CenterDir);
              float HoverShape = exp(-CenterDist * CenterDist * 8.0);
              MorphOffset.z += HoverShape * User.HoverIntensity * User.ShapeSize.z * 0.5;
            }
            
            MorphOffset.z *= CornerMask;
            Particles.Position = Engine.Owner.Position;
            Particles.Position += BasePos + MorphOffset;
            Particles.Color.a = 0.35 * CornerMask;
          "
        }
      ]
    }
  ]
}
```

## Reference: HLSL Functions

| Function | Description |
|----------|-------------|
| `snoise(float3)` | Simplex noise, returns -1 to 1 |
| `lerp(a, b, t)` | Linear interpolation |
| `saturate(x)` | Clamp to 0-1 |
| ~~`smoothstep(a, b, x)`~~ | **VectorVM 未实现**（Niagara VectorVM 的 op 表里没有 smoothstep）。**不要依赖引擎报错**：CPU VM 与 GPU 侧可能静默分叉，所以插件在**编译前**用 Stage 1 preflight 规则 `custom_hlsl_smoothstep_unsupported` 主动拦截，报 `CustomHLSL module '$name' uses smoothstep, which VectorVM does not implement` 并阻断生成。先算 `float t = saturate((x - a) / (b - a));`，需要 Hermite 曲线再写 `t * t * (3.0 - 2.0 * t)`；材质 Custom 节点不受此限制 |
| `clamp(x, min, max)` | Clamp to range |
| `abs(x)` | Absolute value |
| `sin(x)`, `cos(x)` | Trigonometric functions |
| `length(v)` | Vector length |
| `normalize(v)` | Normalize vector |
| `dot(a, b)` | Dot product |
| `cross(a, b)` | Cross product |
| `pow(x, y)` | Power |
| `exp(x)` | Exponential |
| `log(x)` | Natural logarithm |
| `sqrt(x)` | Square root |
| `frac(x)` | Fractional part |
| `floor(x)` | Floor |
| `ceil(x)` | Ceiling |
| `round(x)` | Round to nearest |
| `min(a, b)`, `max(a, b)` | Min/Max |

## Reference: Niagara Variables

| Variable | Type | Description |
|----------|------|-------------|
| `Engine.DeltaTime` | Float | Frame time in seconds |
| `Engine.Time` | Float | Global time |
| `Engine.Owner.Position` | Position | 播放组件的世界位置；世界空间绝对运动的锚点 |
| `Particles.Position` | Position | Particle position；赋值 `Engine.Owner.Position` 后用 `+= float3(...)` 加局部偏移 |
| `Particles.Velocity` | Vector3 | Particle velocity |
| `Particles.Color` | Vector4 | RGBA color —— 注意它在 Niagara 侧是 **LinearColor**（HLSL 用 `.r/.g/.b/.a`），与 `userParameters` 里声明为 `Vector4` 的参数（FVector4f，`.x/.y/.z/.w`）不是同一种类型 |
| `Particles.SpriteSize` | Vector2 | Size XY |
| `Particles.Lifetime` | Float | Max lifetime |
| `Particles.Age` | Float | Current age |
| `Particles.NormalizedAge` | Float | Age/Lifetime (0-1) |
| `Particles.UniqueID` | Int | Unique particle ID |
| `Particles.Mass` | Float | Mass for physics |
| `Particles.SpriteRotation` | Float | Sprite 角度制旋转；UE 5.8 不要写旧 `Particles.Rotation` |
| `Particles.SpriteFacing` | Vector3 | 自定义 Sprite 朝向；渲染器使用 `CustomFacingVector` |
| `Particles.RibbonWidth` | Float | Ribbon 宽度；Ribbon 渲染器会声明该可选属性 |
| `Particles.RibbonLinkOrder` | Float | Ribbon 粒子连接顺序 |
| `Particles.UV` | Vector2 | Texture UV |
| `User.*` | Any | User parameters |

## Tips

1. **Use User Parameters** for values that need runtime adjustment
2. **Normalize Age** for lifetime-based effects: `float age = Particles.NormalizedAge;`
3. **Noise Scale** matters: try 0.1 for large movements, 1.0+ for fine detail
4. **Performance**: Keep particle count under 5000 (SpawnRate × Lifetime)
5. **Corner Masking** for rounded UI shapes using SDF

## Generation & Validation（v3 inline-first + Stage 3 post-compile）

<!-- Forensic: see SKILL_CHANGELOG.md §1 (tool-fix-148 line drift closure) -->

> **架构变更（2026-06-04 整体替换 v2 fossil）**：v3 不再用 InputMap / RapidIterationParameters / `ApplyPendingParameterMapProperties` 写 per-module property。每 module property 由 `FModulePropertyWriter::SetProperty`(`Plugins/LLMVFX/Source/LLMVFXEditor/Private/ModulePropertyWriter.cpp:182`)在 module build-time 直接 inline 写入 `UEdGraphSchema_Niagara::TrySetDefaultValue`,runtime 不依赖 RIP。InputMap/RIP 保留**仅**给 `User.*` 系统级参数。子技能 [llmvfx-parser-debug](llmvfx-parser-debug/SKILL.md) 有完整 v2→v3 症状对照表 + Stage 3 PostCompileCollector 行为说明。

**`vfx generate` 输出格式**（实际代码 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Commands/VfxGenerateCommand.cpp`）：
- 成功：`Generated {AssetPath} (emitters=N, modules=M, renderers=R)`
- Stage 1 preflight 阻断：`Preflight: N error(s) found, generation aborted` + JSON `data.preflight.stage1` 数组
- 目标编译前置守卫：所有 Generate 入口在覆盖/重建前检查目标的 `HasOutstandingCompilationRequests(false)`，同时识别已排队与在飞的 Niagara VM 编译。忙时快速失败，`Errors` 含稳定标识 `LLMVFX_TARGET_COMPILING`；不等待、不取消编译、不修改旧资产，完成后可原命令重试。`--no-compile` 也会改图，因此同样受守卫保护；其它目标不被全局锁住。
- Stage 2 auto-fix 摘要：尾部 `[preflight stage2: N auto-fixes applied]` + 每行 `- inserted <Module> in <Emitter> (<Reason>)` / `- reordered N modules in <Emitter> (<Reason>)`
- Stage 2 diag 摘要：尾部 `[preflight stage2: N diag(s) (E err, W warn)]`
- Stage 3 编译错误采集：尾部 `[preflight stage3: N diags, Xms]`
- Niagara VM 编译错误：尾部 `[niagara compile: E errors, W warnings]`
- 致命 Stage 3 错误阻断：`{原 message} [blocked by Stage 3: N compile error(s)]`
- 编译仍在进行 / 保存门禁 `Defer` / 显式渲染器属性或资源路径错误：**命令失败**，不得返回 `Generated`。`Defer` 表示资产只留在脏内存中，必须按错误文本执行 `vfx compile` → 等待 → `save`。

**关键 CVar**（runtime 行为控制）：
- `LLMVFX.Generator.StrictInline=1`（默认）— missing pin 报 `LLMVFX_ERROR` 强制 abort emitter；`=0` 改 `LLMVFX_WARN` 兜底（**不推荐**，会引入 silent fail）
- `LLMVFX.Stage3.PostCompileValidation=1`（默认）— 编译后采集 Niagara VM 错误；`=0` 关闭（仅作诊断逃生口，不会绕过图与 VM 同步的保存门禁）

**配套坑**：`vfx generate` **不会自动绑 actor.NiagaraComponent.Asset**（Asset 保持 null）。PIE 无效果时检查（`{name}` 换成你实际的系统名与资产名）：
```bash
set /Actor/{name}/NiagaraComponent0/Asset /Game/{name}.{name}
```

## Python PIE Preview Ability

插件托管 `Content/Python/LLMVFXAbilities/abilities/vfx_preview.py`。在 LLMEasyShell 中执行 `python reload` 后，可用 `python vfx_preview setup|spawn|state|destroy` 做瞬时 PIE 探针操作：固定相机、隐藏默认 Pawn、清理指定样本、生成一个 Niagara 组件、写运行时参数、读状态和销毁。会话存 `unreal` 模块，重复 spawn 自动替换旧组件；不使用 Temp request/response 文件，不 seek、不 sleep、不保存关卡或资产。

跨帧等待与截图由插件宿主工具负责，避免阻塞游戏线程：

```bash
python Plugins/LLMVFX/Content/Python/LLMVFXAbilities/tools/capture_vfx_preview.py --plan Plugins/LLMVFX/Examples/PreviewPlans/RichCapabilityProbe.json --out-dir Screenshots/vfx-preview/rich-capability-probe --results Temp/llmvfx-preview-example/results.json --contact-sheet Screenshots/vfx-preview/rich-capability-probe/contact_sheet.png
python Plugins/LLMVFX/Content/Python/LLMVFXAbilities/tools/verify_vfx_preview.py --plan Plugins/LLMVFX/Examples/PreviewPlans/RichCapabilityProbe.json --results Temp/llmvfx-preview-example/results.json --report Temp/llmvfx-preview-example/verify.json
```

运行前需在 plan 对应关卡中启动 PIE。截图走异步下一帧 + 宿主落盘检测；Once 验出现/中段/衰减/完成，环境验稳定帧。像素工具需要 Pillow/NumPy，只明确报缺依赖、不自动安装。像素非空仍不能代替人眼看形状与材质。实测：离线 60 条通过，插件示例真实 PIE **7/7** 帧通过。

## vfx Subcommands Reference

vfx ability 注册 9 个 subcommand (`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Commands/VfxCommandFactory.cpp:172-185` `RegisterBuiltInCommands`), `vfx generate` 详尽文档见 [Generation & Validation](#generation--validationv3-inline-first--stage-3-post-compile) 段, 其他 8 个 subcommand 用法/示例/用途:

| subcommand | usage | example | 用途 |
|---|---|---|---|
| `inspect` | `vfx inspect <assetPath\|folder> [--emitters] [--modules] [--renderers] [--params] [--deep] [--doctor] [--runtime]` | `vfx inspect /Game/<YourSystem>/<YourSystem> --runtime` | 查看结构；`--runtime` 在 PIE 中只读检查指定系统的组件、system/emitter 状态、粒子 Age/Lifetime，并带引擎 `fx.Niagara.DumpComponents ... full` 转储（含 Emitter.Age/LoopCount/ExecutionState） |
| `export` | `vfx export <assetPath> [--output <filePath>]` | `vfx export /Game/NS_Test --output C:/Temp/export.llmvfx` | 导出回 .llmvfx DSL 格式 (用于 diff / 保存 / 翻译) (`VfxExportCommand.cpp`) |
| `param` | `vfx param <assetPath> <paramName> <value> [--type <type>]` | `vfx param /Game/NS_Test ShapeSize "100,100,10" --type vec3` | 设置 User parameter (支持 float / vec3 / color / bool / int) (`VfxParamCommand.cpp`) |
| `get` | `vfx get <assetPath> <paramName>` | `vfx get /Game/NS_Test ShapeSize` | 读 User parameter 当前值 (`VfxGetCommand.cpp`) |
| `list-params` | `vfx list-params <assetPath>` | `vfx list-params /Game/NS_Test` | 列出所有 User parameter 名字 + 类型 + 值 (`VfxListParamsCommand.cpp`) |
| `compile` | `vfx compile <assetPath>` | `vfx compile /Game/NS_Test` | 强制重编译 (绕过 cached 空 state, PIE 之前必跑) (`VfxCompileCommand.cpp`) |
| `coverage` | `vfx coverage` | `vfx coverage` | 扫所有 .llmvfx 报告 missing input defaults / missing material renderers / empty structure / unknown properties (`VfxCoverageCommand.cpp`) |
| `preset` | `vfx preset <assetPath> <presetName>` | `vfx preset /Game/NS_Test fire` | 应用预置配置; Available: `sparkle` / `fire` / `smoke` / `liquid` / `explosion` (每种 preset 配 SpawnRate + Lifetime) (`VfxPresetCommand.cpp`) |

> **示例路径约定**：表内 `<YourSystem>` 是占位符，表示你自建的 NiagaraSystem（资产名与系统名同名）。本技能**不附带任何现成的 VFX 资产**——先按下面「vfx generate 编译与保存契约」段的 `vfx generate` 示例把 `/Game/<YourSystem>/<YourSystem>` 生成出来，`inspect` / `--doctor` 示例才能直接照抄。

### vfx inspect --doctor（批量体检探针，2026-09-25）

> `<YourSystem>` / `<YourFolder>` 同样是占位符：先用上面的 `vfx generate` 示例生成 `/Game/<YourSystem>/<YourSystem>`，再对它做体检；`<YourFolder>` 换成你自己放 VFX 资产的目录。

```bash
vfx inspect /Game/<YourSystem>/<YourSystem> --doctor   # 单资产
vfx inspect /Game/<YourFolder> --doctor                # 整目录递归 (AssetRegistry)
```

按资产本体（非 DSL）报每 emitter 健康度，检测"无限循环单粒子垂直下落 / 瀑布"病态签名：
- `no_spawn_source` — EmitterUpdate 链缺 SpawnRate/SpawnBurst（不喷粒子或残留兜底）
- `burst_loop_infinite` — 一次性爆发 emitter 的 Loop Behavior=Infinite（无限循环症状）
- `spawn_module_in_update` — Spawn 阶段模块（如 AddVelocity）跑在 Update 链里（每帧累加速度 = 旧路由 fossil 的签名）
- `no_particle_state` / `no_solve_forces` — 粒子永不死 / 重力速度不积分
- `renderer has no Material` / `compile != UpToDate`
- info 级：orphan RIP 键组（死数据，重生成清除）、duplicate ParticleState（5.7+ UpdateAge→redirect 合并痕迹）
- **它不能证明视觉正确性**：颜色/透明度错误属运行时属性覆写（例如 Update 链尾的 `Color` 模块把 `Particles.Color` 写成白），编译期零报错、doctor 照样全绿。色彩只能在 PIE 实拍或逐帧读 `Particles.Color` 里判。

### vfx generate 编译与保存契约（2026-11-08）

默认 `vfx generate` 会强制失效旧图编译缓存，请求 Niagara 重编译，并等待编译完成；只有图与 VM 同步且没有编译错误时才保存。不同步或保存失败会明确报警，不会把陈旧 VM 当成新结果落盘。等待有两条路径（2026-12-01 修正）：

- **automation**：引擎官方 `WaitForCompilationComplete()`（自限）。
- **交互编辑器**：**120s** 有界泵送环。环内除 `PollForCompilationComplete` 外**必须**调用 `FAssetCompilingManager::Get().ProcessAsyncTasks(true)` —— Niagara 异步编译的完成信号要靠资产编译管理器排空 GameThread 队列，不驱动它则环永远等不到编译完成，日志尾部恒 `Save gate: Defer`（资产留脏、看着像"生成了但没保存"）。旧文档里的「30s 有界轮询」与「编译 30s 超时无害」已作废（实测长 CustomHLSL 编译 >40s）。

```bash
vfx generate /Game/<YourSystem>/<YourSystem> --from Plugins/LLMVFX/Examples/SimpleSparkle.llmvfx
```

> 目标路径 `/Game/<YourSystem>/<YourSystem>` 是占位符：`<YourSystem>` 换成你要生成的系统名（生成出来的资产与系统同名）。源文件 `Plugins/LLMVFX/Examples/SimpleSparkle.llmvfx` 是**插件自带的最小可运行示例**（真实存在），可直接用，也可以换成自己的 `.llmvfx`。**这是本技能里唯一"自带"的东西——它只是 DSL 文本，不含任何现成 uasset / 材质 / 关卡。**

burst 的隐式 EmitterState 默认同时使用 `LoopBehavior=Once` 与 `LifeCycleMode=Self`；引擎默认的 `System` 会跟随系统级 Infinite 循环。作者显式指定 `LifeCycleMode=System` 时不覆盖。

`--no-compile` 现在表示**只建图，不编译也不保存**，不能再用于批量生成后直接落盘。需要持久化时，走默认 `vfx generate`，或在该命令之后执行 `vfx compile <asset>`，等待编译完成，再执行 `save <asset>`。`vfx inspect --doctor` 只检查资产结构，不能替代 PIE 中的一次性生命周期验证。

`InitializeParticle` 的 Lifetime、SpriteSize、Color 等属性必须写入模块自己的 Niagara RIP 输入（`Constants.<Emitter>.<Module>.<Pin>`）。不要用 `AddParameterModuleToStack` 再生成 ParameterMap→SetVariables 赋值节点：历史事故中它用 `Module.Particles.Lifetime=0` 覆盖真实生命周期，使粒子不死、系统永不完成。单纯重编译存量资产无法移除这类节点，必须从修正后的管线重新生成。

粒子颜色只有两个来源，生成器**不再隐式注入 Update 链的 `Color` 模块**（2026-12-01 修复已落地：`ApplyDefaultTemplateInPlace` 不再注入 Color，`FLLMVFXDefaultTemplate::CreateStandard/CreateBurst` 也不再带 Color 模块，回归测试 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Tests/LLMVFXImplicitColorTest.cpp`）：① `InitializeParticle` 的 `Color` 属性 —— 出生色，写入 `Constants.<Emitter>.InitializeParticle.Color`；② `ScaleColor` / `CustomHLSL` 在 Update 链里的改色。引擎模块 `/Niagara/Modules/Update/Color/Color` 的语义是 *Directly sets Particles.Color* 且默认 LinearColor 为白，只要它排在改色模块之后就会每帧把 `Particles.Color` 覆写成白 ⇒ 粒子恒白（历史上 LLMVFX 曾隐式注入它并挂在 Update 链尾，这是全白根因）。需要固定色时显式写 `Color` 模块并设置其 `Color` 属性（覆盖语义自负，必须排在改色模块之后），淡出用 `ScaleColor`（支持 `Scale RGB` / `Scale Alpha` / `Scale RGBA` / `Color Scale`）。存量资产里若已有该隐式节点，重编译删不掉它，必须从修正后的管线重新生成。

<!-- Forensic: see SKILL_CHANGELOG.md §2 (tool-fix-134 8/9 subcommand silent-missing) -->

<!-- Forensic: see SKILL_CHANGELOG.md §3 (tool-fix-07 session36 vfx coverage KNOWN_COMMANDS drift closure) -->


## 生成器与工具面已知陷阱（根因 + 修法）

> 本节只保留**可复用的根因与修法**。资产数量、语料清单、具体特效命名等工程台账不进本文件 —— 需要时用 `vfx inspect --doctor` / `vfx coverage` 在你自己的工程里现查。

### ① `CustomHLSL` 的 update 模块可能被静默丢弃

生成器的 `AddModulesToEmitter` 曾用 **ModuleType** 建「已路由到 spawn」的跳过集合，于是 `spawnModules` 里只要含**一个** `CustomHLSL`，**所有 `updateModules` 的 CustomHLSL 会被丢掉**（实测生成物里 spawn 侧 CustomHLSL 计数 1、update 侧计数 0）。改成按 **AllModules 下标**（实例身份）建集合后修复：`vfx generate` 的 modules 计数 7 → 8，update 侧 CustomHLSL 进资产。**触发条件 = spawnModules 含 CustomHLSL**，与该写法无关的资产行为不变。

### ② `delete_asset` 留下的「幻影资产」会让批量写盘静默丢文件

`delete_asset` 只把包从盘上摘掉，内存里的 UObject + UPackage 还在且都带 `RF_Transient` ⇒ `save_asset` / `save_loaded_asset` 一律拒收（"is not a valid asset" / "Asset is not registered"）⇒ 填得再满也**存不进盘**；而 `asset_tools.create_asset` 撞上同名残留 ⇒ UE 弹**模态**「覆写现有Object」⇒ 编辑器游戏线程被卡死。修法 = 先把残留**改名**让出命名空间（对象 + 包各一次）再 create，且**严格检查 `save_asset` 返回值**（旧代码不查 ⇒ 幻影被当成成功，磁盘上少了文件而脚本照样报 ALL PASS）。

### ③ `User.*` 运行时参数到不了 shader（需显式 opt-in）

`CustomHLSLModuleBuilder` 把 DSL 里的 `User.X` 占位符**还原成裸名** `X` ⇒ 编译器把它当成带静态默认值的签名输入 ⇒ **编译期常量**；运行期 `SetVariable*(L"User.X")` 写进了组件的 override store（可读回），但粒子仍吃静态默认值。**修法**：模块 `properties` 里写 `"RuntimeUserParams": true` 时，占位符**还原成全名** `User.X` ⇒ Niagara 翻译器的 `FinalResolveNamespacedTokens`（只在签名带 ParameterMap 输入/输出时触发 —— 本 builder 一直带着）把它解析成 **parameter-map 读** ⇒ 运行期可覆写。**默认路径逐字不变**（把规则反转成默认会改掉既有资产的行为）。DSL 侧写法：

```json
{
  "name": "WeatherFade",
  "type": "CustomHLSL",
  "properties": { "RuntimeUserParams": true },
  "code": "Particles.Color = User.Color; Particles.Lifetime = User.Lifetime;"
}
```

> · `User.Color` 声明为 **Vector4** 时，HLSL 取分量必须写 `.x/.y/.z/.w`（写 `.rgb` 是错的；`.a` 只对 `Particles.Color` 成立）。
> · 运行期参数化的环境 / 天气类系统常见做法：**系统固定最大 SpawnRate**，低档位**不做动态分支**，改用确定性 hash/keep 把被裁掉档位对应的粒子尺寸/alpha 置 0 ⇒ **档位差异体现在可见粒子数**，而不是发射率本身；`CustomHLSL` 直写 `Particles.Color` / `Particles.SpriteSize` / `Particles.Lifetime`，**不用 `ScaleColor` 逐帧乘法**（避免隐式 `Update/Color/Color`）。

### ④ `vfx inspect --doctor` 的判级口径

- **0 problem 即 healthy**；info（*orphan RIP 键组* 等）是**建议级、单独计数、不参与判级**。
- 逐枚判级行与批量汇总由同一个 `FLLMVFXDoctorVerdict`（`Plugins/LLMVFX/Source/LLMVFXEditor/Public/VfxDoctorVerdict.h`）渲染 ⇒ **汇总与明细恒一致**；回归腿 `LLMVFX.Unit.Inspect.DoctorVerdictGrading` + `LLMVFX.Integration.Inspect.DoctorBatchSummaryMatchesDetail`。

### ⑤ 交付前的统一不变量

生产 renderer **一律显式材质、0 处 `DefaultSpriteMaterial`**；一次性 emitter 一律 `Once` + `LifeCycleMode=Self` + `LoopDuration = 粒子寿命`，环境 / 天气类 `Infinite`；所有 emitter 位置锚 `Engine.Owner.Position`（**不逐帧 `*=` 尺寸 / 透明度**）；随机 hash **非负**且确定性。

## 经验库 / Known Pitfalls

`references/` 目录汇总了 37 个历次 VFX 踩坑（Niagara 5.7+ 编译 / 模块路由 / v3 inline-first 边界 case / parser bug / Stage 2/3 preflight 实施记录），按文件名直接 grep。常见主题：

- 模块路由 (AddVelocity → Update vs Spawn)：`llmvfx-addvelocity-inputmap-bug.md`, `llmvfx-v12test3-real-root-cause.md`, `llmvfx-velocity-rip-slot-mismatch.md`（**最后一项 v2-fossil，已被 v3 整体替换，仅作历史参考**）
- Niagara 5.7 InputMap 绑定 5+ 路径全失败 workaround（v2 时代，最后一根稻草推动 v3 inline-first 设计）：`llmvfx-inputmap-binding-2026-06-17.md`
- Stage 2/3 preflight 完整实施记录（5 PRs + 18 commits + 4 段 dedup + CVar rollback）：`llmvfx-preflight-w10-w14-complete-2026-06-04.md`, `llmvfx-preflight-w18-3-pre-dep-reorder-2026-06-04.md`, `llmvfx-preflight-w22-niagara-compile-parity-2026-06-04.md`, `llmvfx-preflight-w24-5-stage2-hook-2026-06-04.md`
- W22.5 Niagara VM 编译错误人话翻译（4 个 regex）：`llmvfx-preflight-w22-niagara-compile-parity-2026-06-04.md`
- Schema 噪声（NaN/Inf/typedef equality）：`llmvfx-schema-fp-noise-rootcause.md`, `llmvfx-schemacolor-typedef-equality-bug.md`
- Build pre-existing 错误（LiveCoding 撞 shader）：`llmvfx-build-broken-pre-existing-2026-06-03.md`, `llmvfx-w23-defer-build-blocked-2026-06-04.md`
- Parser bug（module category / vec3 form / stateless UPROPERTY / namespace 双前缀）：`llmvfx-module-category-fix.md`, `llmvfx-pending-parser-vec3-form.md`, `llmvfx-stateless-module-uproperty-fix.md`, `llmvfx-v12t3-namespace-double-prefix-2026-06-03.md`

<!-- Forensic: see SKILL_CHANGELOG.md §4 (tool-fix-170 references 35+ off-by-one closure) -->

---

<!-- canonical audit count: doc-audit.py --summary runtime; single source of truth (no paired-sync needed) -->
