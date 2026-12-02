---
name: llmvfx-w23-defer-build-blocked
description: "W23 (2026-06-04) 验证尝试失败: 插件目录重命名导致的 engine include path break 阻止 LLMVFXEditor.dll re-link, 相关改动没法 runtime 验证"
metadata:
 node_type: memory
 type: project
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

# W23 verification deferred: build break 阻塞

**状态**: W22 5 PRs 在 master source 正确、git 已提交, 但 **dll 是 W22 之前的旧版本**, 任何 runtime 验证都无效。

## 实测发现 (2026-06-04)

1. **livecoding hot path** (11.6s Success, 0 changes): 误以为编译成功, 实际是 no-op patch, dll 不变
2. **livecoding with source change** (12.4s Failed, 0 errors / 0 warnings): 触发全量 958 actions rebuild, fail in engine 三方库 includes:
 - `MiMalloc.c(24,1): fatal error C1083: 无法打开包括文件: "static.c"`
 - `Module.Core.8.cpp / UnrealMathSSE.cpp(9,1): fatal error C1083: ThirdParty/SSEMathFun/sse_mathfun_extension.h`
 - `Module.TextureFormatOodle.cpp: ../include/oodle2base.h`
 - `Module.GPUReshape.cpp: Services/Loader/Loader.h`
 - `Module.PhysicsUtilities.cpp: ThirdParty/VHACD/inc/btAlignedAllocator.h`
 - `Module.SVGDistanceField.cpp: ThirdParty/skia/skia-simplify.cpp`
3. **dll 验证** (strings): `UnrealEditor-LLMVFXEditor.dll` 不含 W22 字符串 ("missing input defaults" 等), 确认是 W22 之前版本
4. **vfx generate** output 显示 `[preflight stage2: 1 auto-fixes applied]` (W18.3 reorder) + `[preflight stage3: 0 diags]`, 说明 in-memory hot patch 进了某些 preflight 组件, 但 vfx coverage 4 段不显示 (GetCoverageReport 仍在 dll 中是旧版)

## Why

根因是 2026-06-01 一次插件目录重命名 把 `Plugins/LLMEasyShell_Lite/` 重命名为 `Plugins/LLMEasyShellLite/` (.uproject 引用方式), 目录改名触发 Live Coding 做了全量重建, 重建过程中 UBT 报 958 actions 失败 — engine 自己的三方库 include path 没解析对。这与 LLMVFX 代码无关, 但每次尝试 source 改动的 livecoding 都会暴露。

## How to apply

- W22 5 PRs 的代码 + syntax + 单测在 source 都已到位, 跟 build 阻塞无关
- W23 的 "零误报 / fixtures 触发诊断 / PIE 视觉散射" 三步**全部 deferred**, 等 build 环境修好再回归
- 不要被 "livecoding Success" 报告误导 — 那是 hot path no-op, 不代表 dll 更新
- 验证 dll 是否含新代码的标准做法: `strings UnrealEditor-LLMVFXEditor.dll | grep <W22 keyword>`

## 解 build break 路径 (不在 W23 范围)

- 重新 generate project files (`UnrealBuildTool -projectfiles -project=...`) 可能重新解析 include paths
- 验证 Lite `Plugins/LLMEasyShellLite/_LLMEasyShellLite.uplugin.disabled` 没被错误 enable
- 直接 fix engine 三方库 include path 在 UBT 配置里 (`<Engine>/Build/BatchFiles/...` 或 `*.Build.cs`)
- 完整 clean rebuild (delete `Intermediate/`, `Binaries/`) 然后 full MSBuild — 但 Lite 重命名已触发过同样错误

## 散射视觉 — 已知工作 (更早一轮已验证)

虽然 W23 没法 re-verify, 但径向散射视觉在更早一轮 (2026-06-03) 已 PIE 验证通过: 真正 radial 散射。本轮改动没改 firework 视觉逻辑, 只加新诊断输出, 不会回归。

## 相关

- [[llmvfx-build-broken-pre-existing-2026-06-03.md]] — 同根因更早记录
- [[llmeasyshell-lite-phase6-fixes-2026-06-01.md]] — 插件目录重命名
- [[llmvfx-preflight-w22-niagara-compile-parity-2026-06-04.md]] — W22 5 PRs 内容
