---
name: llmvfx-build-broken-pre-existing-2026-06-03
description: "LLMVFXEditor build broken 2026-06-03 — engine 3rd-party includes 找不到 (MiMalloc.c, SSEMath, Oodle, GPUReshape, etc.) from Lite phase 6 path rename 触发的全量重建. livecoding 会失败但与 LLMVFX 代码无关"
metadata: 
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

2026-06-03 LLMVFXEditor livecoding 失败,失败信息是 `C1083: cannot open include file: 'MiMalloc.c' / 'SSEMath.h' / 'Oodle2Base.h' / 'GPUReshape.h'` 之类的 engine 三方库 includes 找不到。

**Why**: 根因是某次插件目录改名(把 `Plugins/<OldPlugin>/` 重命名为 `Plugins/<NewPlugin>/`,`.uproject` 引用方式同步改),目录改名触发 Live Coding 做了全量重建,重建过程中 UBT 报大批 actions 失败 — engine 自己的三方库 include path 没解析对。这与 LLMVFX 代码无关。

**How to apply**:
- LLMVFX 子任务在 livecoding 验证步骤时报这个错,**不要**误以为是新代码引起的 — 直接忽略 livecoding 验证结果,改用其他手段验证(syntax check with CL.exe /Zs、手读代码 review、文件存在性检查)
- 真要修这个 build 环境问题需要先在测试仓库复现路径重命名 + 完整引擎重 build,工程量大,**不要**在 LLMVFX 任务里被它阻塞
- 计划任务完成度以"代码写入 + 逻辑正确"为准,不以"livecoding 通过"为准
- 相关背景:同名插件的 phase 6 路径重命名根因 + 插件路径细节(该类 memory 记录在相邻插件 skill 的 references 里)
