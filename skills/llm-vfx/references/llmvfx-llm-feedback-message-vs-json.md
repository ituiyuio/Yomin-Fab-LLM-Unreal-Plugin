---
name: llmvfx-llm-feedback-message-vs-json
description: "LLMVFX VfxGenerateCommand LLM feedback path: changes must hit BOTH FVfxCommandResult.ToLLMJson() AND CmdResult.Message (CLI returns Message, not JSON)"
metadata: 
 node_type: memory
 type: feedback
 originSessionId: e1ddc657-9ec7-4d7a-8f74-7a591e869a67
---

LLMVFX VfxGenerateCommand 的 LLM feedback 通道必须双写：FVfxCommandResult.ToLLMJson() 的 JSON payload **和** CmdResult.Message（纯文本）。

**Why:** CLI dispatcher 返回 `{"success": bool, "output": <CmdResult.Message + captured logs>}`，LLM 只能看到 Message 字段。某一轮实现把 auto-fix 摘要只加到 ToLLMJson().output，LLM 看不到纯文本 → 总结被埋在 JSON 里但 LLM 调用不会主动读。

**How to apply:** 任何新增的 LLM-facing 信息（warnings, preflight summaries, auto-fix reports, error explanations）都要同时追加到 `CmdResult.Message`。VfxGenerateCommand.cpp 已有的 stage 1 preflight warnings 块和 stage 2 auto-fix summary 块（line 365-392）就是参照样本。Auto-fix 格式：

```
[preflight stage2: N auto-fixes applied]
 - inserted X in Y (reason)
 - reordered N modules in Y (reason)
```

[[llmvfx-preflight-w10-w14-complete-2026-06-04]]
