# 无限下落 / 粒子瀑布 — 根因：ApplyDefaultTemplateInPlace 缺 UpdateAge/Color

*2026-09-25 · 症状 = 所有 LLMVFX 生成特效退化成「无限循环一个粒子垂直下落」或「粒子瀑布」*

> **⚠️ 2026-12-01 更正 —— 标题与正文第 2 条（Color）的因果已被推翻，正文其余部分（UpdateAge 缺失）仍然成立。**
>
> 本文件是当时的经历记录，原文保留不改，但下面这条更正优先于它：
>
> - **「缺 `Color` → 粒子始终引擎默认白色，`Particles.Color` / `InitializeParticle.Color` 写入无效」不成立。**
>   `InitializeParticle` 就是出生色来源：DSL 的 `Particles.Color` 写进它自己的 RIP 输入（`Constants.<Emitter>.InitializeParticle.Color`），
>   引擎彩色 burst 模板（`Templates/Emitters/SimpleSpriteBurst.uasset`、`OmnidirectionalBurst.uasset`、`Templates/Systems/RadialBurst.uasset`）
>   的模块集也只有 `InitializeParticle` + `ScaleColor` + `ParticleState` + `SolveForcesAndVelocity`，**并不需要**额外的 `Color` 模块才能有颜色。
> - **真正制造全白的是这次「修复」本身。** 正文「末尾追加 `Color`（若缺）」追加的是引擎模块 `/Niagara/Modules/Update/Color/Color`，
>   它的官方语义就是 *Directly sets Particles.Color*，且 LLMVFX 不给它写任何 property ⇒ 取引擎默认 LinearColor = **白**；
>   又因为它排在 Update 链**尾**，每帧把 `Particles.Color` 覆写成白，依次盖掉 ①`InitializeParticle` 的出生色 ②`ScaleColor` 的淡出 ③CustomHLSL 的色彩动画。
>   即：**不是「缺 Color 致恒白」，是「多了 Color 致恒白」。**
> - **当初注入的来源被误读了**：`ApplyDefaultTemplateInPlace` 的注释说「factory-faithful baseline (`NiagaraEmitterFactoryNew.cpp:270-272`)」，
>   但那三行（UpdateAge → Color → SolveForcesAndVelocity）是**空白 emitter 工厂**的基线 —— 该路径没有出生色源，`Color` 才是唯一色源。
>   把它搬到已经有 `InitializeParticle` 出生色源的模板路径上，就是语义错位。
> - **现状结论（2026-12-01）**：取消隐式 `Color` 注入 —— 修复已落地于工作树（`ApplyDefaultTemplateInPlace` 不再注入 Color、`FLLMVFXDefaultTemplate::CreateStandard/CreateBurst` 也不再带 Color 模块，回归测试 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/Tests/LLMVFXImplicitColorTest.cpp`）；显式写 `Color` 模块仍支持（作者自担覆盖语义，须自己保证它排在改色模块之后），淡出走 `ScaleColor`。
>   因此本文件「修复后 modules 应为 9（含 UpdateAge+Color）」这条**验收口径也随之作废** —— 取消隐式注入后应为 8（+UpdateAge，无 Color）。
> - **存量不会自愈**：隐式节点已经落进 uasset，重编译删不掉它，必须用修正后的管线整条重新 generate
>   （自查方法：离线扫描带 LLMVFX RIP 签名的 uasset，grep `/Niagara/Modules/Update/Color/Color`，命中数 = 受污染资产数）。
>   —— 任何以「N 枚」为分母的比率只代表**当时扫描口径**，不得当现役基数引用；资产数量随内容目录整理而变，
>   判定标准是上面那条 grep 命中，而不是任何一次盘点出来的绝对数字。
> - **本文件「其它并存问题」第 1 条（编译 >30s 时跳过同步 save）也已过期**（2026-12-01）：交互态的等待环现在必须驱动
>   `FAssetCompilingManager::Get().ProcessAsyncTasks(true)` 且预算 120s —— 旧环根本推不动 Niagara 异步编译，结果是恒 `Save gate: Defer`、资产不落盘。
> - **验证边界**：Stage 3 PostCompileCollector 与 `vfx inspect --doctor` 只能证明「编译 0 错 + 图结构完整」，
>   **不能证明视觉色彩正确** —— 全白是运行时属性覆写，编译期零报错，doctor 判它健康。
>   色彩正确性只能靠 PIE 实拍 / 逐帧取 `Particles.Color` 验证。

## 症状

- burst（烟花/打击）看起来在无限循环重放，粒子叠在原点或持续下落
- 连续（雨/火焰）看起来像白色粒子瀑布
- 颜色/年龄曲线（CustomHLSL 的 `Particles.NormalizedAge`）不生效

## 根因（已修）

`ULLMVFXGenerator::ApplyDefaultTemplateInPlace` 只自动注入了：

| 阶段 | 注入模块 |
|---|---|
| EmitterUpdate | EmitterState（LoopBehavior=Once/Infinite）、SpawnRate（缺 spawn 时） |
| Spawn | InitializeParticle、SystemLocation |
| Update | ParticleState、SolveForcesAndVelocity |

**缺了** `FLLMVFXDefaultTemplate::CreateStandard/CreateBurst` 里有的：

1. **`UpdateAge`** — 没有它 `Particles.Age/NormalizedAge` 恒为 0
   - ParticleState 无法按 Lifetime 杀粒子 → 粒子永不消亡
   - CustomHLSL 的 age 曲线（颜色渐变、速度衰减）全部塌缩
   - SpawnRate 特效粒子无限堆积 = **粒子瀑布**
   - burst 特效粒子永不消亡 + Gravity = **无限下落**
2. **`Color`** — 没有它粒子始终引擎默认白色，`Particles.Color` / InitializeParticle.Color 写入无效

对照：`LLMVFXGeneratorTest.cpp:1013/1089` 的注释本来就期望 auto-add `UpdateAge`，但实现漏了。

## 修复（2026-06-04 当时的修法；其中末尾追加 `Color` 已被 2026-12-01 撤销，见文首更正条）

`LLMVFXGenerator.cpp` `ApplyDefaultTemplateInPlace`：

- Update 头部插入 `UpdateAge`（若缺）
- 末尾追加 `Color`（若缺）
- 扫描改用 `GetAllModules()`（防 simulationModules 路由后重复注入）

实测 `modules` 计数：两个测试特效 **7 → 9**（+UpdateAge +Color）。

## 配套

- Preflight 新增 `emitter_missing_updateage` Warning（`FLLMVFXPreflightCheck.cpp`）
- `vfx inspect` 的 JSON 现在写入 Message（LLMEasyShell 只透出 message/output）
- 探针：`<project>/Scripts/vfx_probe.py`（dump 四槽 RIP + 模块 pin）

## 其它并存问题（非本次主因，但会放大症状）

1. **编译 >30s 时跳过同步 save**（`LLMVFXGenerator.cpp:397-421`）— 资产留脏，探针 `load_asset` 读到空壳（emitters=0）。日志会提示 `save /Game/...`。
2. **Stage 3 PostCompileCollector 超时 5s** 过短，CustomHLSL 系统经常 bailing。
3. **Parser L1 属性发现失败**（`Property 'Lifetime' not found in module 'InitializeParticle' inputs`）— 校验噪声，WriteModuleRip 仍成功；根因是 L1 registry 未枚举 V2 InitializeParticle 子输入。
4. **`vfx inspect` 之前只回 "Inspection complete"** — 结构化 JSON 在 `data` 字段，壳不透出。

## NiagaraToolsets 借鉴结论（维持既有判断）

- ✅ 吸收知识：LoopBehavior 校验、stack 顺序、LWC、材质 usage、**验证 resolved 行为而非 authored intent**
- ❌ 不直接依赖插件 API（5.8-only，本项目 5.5-5.8）
- ⭕ 可借鉴 `GetSystemTopology` / stack issue 自动修思路 → LLMVFX Stage 3 PostCompileCollector 已有同类
- 探针应对照「生成意图 vs 图内 RIP 实值」，这正是 `vfx_probe.py` 的用途

## 复现 / 验证

```bash
# 验收口径（2026-12-01 更新）：取消隐式 Color 注入后应为 8（+UpdateAge，无 Color）；
# 旧的「9（含 UpdateAge+Color）」口径已作废，见文首更正条。
# 目标资产名自行指定；源文件用插件自带的 RainTest.llmvfx（也可换成自己的 .llmvfx）。
vfx generate /Game/<YourSystem>/NS_TestRain --from Plugins/LLMVFX/Examples/RainTest.llmvfx
python vfx_probe /Game/<YourSystem>/NS_TestRain   # 先 save 再探
```

若 `vfx_probe` 报 `emitters=0`：资产未 save（编译超时），先 `save /Game/<YourSystem>/NS_TestRain`。
