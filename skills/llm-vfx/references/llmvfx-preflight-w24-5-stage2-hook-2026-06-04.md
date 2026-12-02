---
name: llmvfx-preflight-w24-5-stage2-hook-2026-06-04
description: "W24.5 Stage 2 hook integration into VfxGenerateCommand + 'Failed to parse command result JSON' 双重 object bug 根因"
metadata:
 node_type: memory
 type: feedback
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

W24.5 完成两个工作：(a) Generator->Generate() 收集 ModuleDepInspector 内部 DepDiags + PreDepDiags 到 FLLMVFXGenerateResult::Stage2Diags，VfxGenerateCommand 用来 dedup Stage 3 编译错误 + LLM feedback + BuildPreflightJsonBlock stage2 段。(b) 修复基线 system 一直返回 `"Failed to parse command result JSON"` 的根因：VfxGenerateCommand 之前在 Stage 1+2 pass-through 块和 Stage 3 块各调一次 BuildPreflightJsonBlock，每次返回一个完整 root JSON object，append 到 CmdResult.JsonOutput 后变成两个独立 object，LLMEasyShell 的 JsonReader 拒收 → 整个 ResultJson 被丢弃。

**Why:** W17.3 follow-up 加 stage2 auto-fix 摘要、Stage 3 集成加 stage3 JSON 时都是独立 append 模式，基线 system 之前能跑只是因为 stage1+2 都为空，两个对象都退化成 `{"stage1":[],"stage2":[],"summary":{}}`。W24.5 真实让 stage1+stage2 都有内容（基线 stage2 有 1 个 module_pre_dep_reordered info diag），两个 object 不能再被空 de-dup 兜住，bug 立刻暴露。

**How to apply:**
- CmdResult.JsonOutput 必须是**单个** root JSON object。多次 BuildPreflightJsonBlock 调用必须合并，不要 append。
- 当前 fix 模式：Stage 1+2 提前 emit 一次（generator 失败 / Stage 3 disabled 也能保 preflight 信息），Stage 3 块 overwrite JsonOutput with single stage1+2+3 object。
- 同理:任何 hand-rolled JSON serialization (如 FVfxCommandResult::ToLLMJson) 的字段 escape 必须包括 `\\` → `\\\\` (不只是 `"` 和 `\n`);VfxTypes.h:260 的 `error` 字段、:262 的 `message` 字段、:281 的 errors 数组等都没 escape 反斜杠,未来加 Windows 路径 / 用户的 .llmvfx 含 `\` 可能再次爆。
- 调试这种 bug 最高效的方法:把 ResultJson 写到 `Saved/` 磁盘文件(比 UE_LOG 不截断),看实际内容就能立刻看到 double-object。

验证状态:
- `vfx generate NS_Baseline --from Baseline.llmvfx` → success=true (修复前 false)
- `vfx generate NS_TestEmptyRenderer --from empty.llmvfx` → success=true (未破坏)
- LLMVFXDiag.json 现在是 1 个 root object (修复前 2 个)

[[llmvfx-preflight-w10-w14-complete-2026-06-04]] [[llmvfx-llm-feedback-message-vs-json]]
