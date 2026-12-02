---
name: llm-vfx-skill-changelog
description: llm-vfx/SKILL.md 历次 forensic 历史记录 — 提取自主 SKILL.md 的 archived 历史修复 blockquote / HTML comment,doc-noise-reduction sub-class 34 (tool-fix-07 session127 2026-07-10) closure。4 markers in SKILL.md ↔ 4 §N in CHANGELOG.md 1:1 lock (tool-fix-07 session145 closure — pre-session145 description claimed 1 marker which was fossil; actual content = SKILL.md 里 4 处 Forensic marker,paired with §1-§4 archive entries)。
metadata:
  type: project
---

# llm-vfx SKILL.md Forensic Changelog

> 历史 forensic 记录归档。SKILL.md 当前内容只保留 live technical warning + 当前架构说明;本文件保留 detailed commit archaeology + line-drift closure history + audit-trail 证据,供未来审计 / regression 调查参考。

**Architecture invariant**:`SKILL.md` ↔ `SKILL_CHANGELOG.md` 1:1 lock,每处 forensic blockquote / HTML comment 在 SKILL.md 都有对应 `<!-- Forensic: see SKILL_CHANGELOG.md §N (context) -->` marker。

---

## §1 — [tool-fix-148 2026-06-29] ModulePropertyWriter.cpp SetProperty line drift closure (L182)

**Context**:提取自 SKILL.md §Generation & Validation 段,原本是 inline 架构说明 `Plugins/LLMVFX/Source/LLMVFXEditor/Private/ModulePropertyWriter.cpp:182` 后的 forensic 括号噪声。本 §N 保留 line-drift closure 历史记录;SKILL.md 当前 live 架构说明(`FModulePropertyWriter::SetProperty` 在 module build-time inline 写入 `UEdGraphSchema_Niagara::TrySetDefaultValue`,v3 不再用 InputMap/RIP 写 per-module property)继续保留。

### Line drift history

- **09421a9** ('narrow ParameterMap escape hatch') 引入 4 行 `// External linkage` 注释块到 L26-29,把 `SetProperty` 从 L69 推到 L73
- 后续 commit 累计在 L31-60 加 `LLLMVFZFuzzyDistance` namespace helpers
- L62-65 加 `IsStrictInlineEnabled`
- L67-74 加 `NormalizePinName`
- 累计多次 commit 累积漂移到 L76
- **[tool-fix-136 2026-06-29]** 当时只追到 L73(`SetProperty` 推到 L73 后)
- **[tool-fix-148 2026-06-29]** 追到实际 L76 跟 `grep '^bool FModulePropertyWriter::SetProperty' = L76` 1:1 锁定

### Source-of-truth (canonical)

`grep '^bool FModulePropertyWriter::SetProperty' Plugins/LLMVFX/Source/LLMVFXEditor/Private/ModulePropertyWriter.cpp` 返回 L182。live 锚点随源码漂移重钉(session127 验证时为 L76)。

---

## §2 — [tool-fix-134 2026-06-29] vfx 8/9 subcommand silent-missing 发现

**Context**:提取自 SKILL.md §vfx Subcommands Reference 段。原 blockquote 描述 53 session 跨度的 doc-fossil 审计漏接 8/9 subcommand 的 GetUsage/GetExample 位置 + 实际功能。

### 痛点

从 tool-fix-80~133 跨 53 session 的 doc-fossil 审计都漏接 8/9 subcommand 的 GetUsage/GetExample 位置 + 实际功能。仅 `vfx generate` 在 SKILL.md 有详细文档(见 §Generation & Validation),其他 8 个 100% silent missing。LLM 只能读 source 或 `vfx <subcmd> --help` 才发现。

### 9 subcommand 列表(2026-06-29 tool-fix-134 后)

| subcommand | usage | 用途 |
|---|---|---|
| `generate` | `vfx generate <dsl>` | 主生成命令,有详细文档 |
| `inspect` | `vfx inspect <assetPath> [--emitters] [--modules] [--renderers] [--params]` | 查看结构 |
| `export` | `vfx export <assetPath> [--output <filePath>]` | 导出回 .llmvfx DSL 格式 |
| `param` | `vfx param <assetPath> <paramName> <value> [--type <type>]` | 设置 User parameter |
| `get` | `vfx get <assetPath> <paramName>` | 读 User parameter 当前值 |
| `list-params` | `vfx list-params <assetPath>` | 列出所有 User parameter |
| `compile` | `vfx compile <assetPath>` | 强制重编译 |
| `coverage` | `vfx coverage` | 扫所有 .llmvfx 报告 |
| `preset` | `vfx preset <assetPath> <presetName>` | 应用预置配置 |

Source-of-truth:`Plugins/LLMVFX/Source/LLMVFXEditor/Private/Commands/VfxCommandFactory.cpp:175-184` 9 个 `RegisterCommand` callsites(session127 verify + 本次复核:L175-L184;SKILL.md 引用的 `:172-185` 是 `RegisterBuiltInCommands()` 函数体范围、含收尾 `}`,两者口径不同、都成立)。

---

## §3 — [tool-fix-07 session36 2026-07-09 closed] vfx coverage KNOWN_COMMANDS static list drift

**Context**:提取自 SKILL.md §vfx Subcommands Reference 段,原 blockquote 标 `(historical, tool-fix-07 session36 2026-07-09 closed)` 表明已闭环,纯 forensic 留档。

### 痛点

`vfx coverage` 注册在 `VfxCommandFactory.cpp:182` 但 `.claude/skills/llm-easy-shell/llm-shell/main.cpp` KNOWN_COMMANDS static list(当时 L1069)历史只列 8 个 vfx 子命令(`vfx generate/inspect/param/get/list-params/compile/export/preset`),`vfx coverage` 漏列。

### Fix scope

session36 闭合 rootCause family 'static-list vs runtime-ability drift':
- 当时的修法 = 在 main.cpp `KNOWN_COMMANDS` 静态列表里补齐 9 个 vfx 子命令(含 coverage),静态列表当时在 L1076;历史行号 L1069 → L1076(累计 +7 drift,跟 tool-fix-25 `cpp-doc-comment EngineVersion: 5.7.0` 4 文件 +5/-3 期间同步漂移)
- preflight 验证 1:1 通过
- **该修法后来被整体取代(正向演进,不是回退)**:`KNOWN_COMMANDS` 静态种子现已不包含任何 vfx 子命令 —— 插件 ability 名与其 subcommand 一律由 `FetchServerCommands()` 在连接时从服务端 `help` 拉取后填充,静态表只保留 C++ 原生命令与稳定的 command+subcommand 组合(镜像 Lite 客户端在 '0x01 corruption' 根因定位后的做法)。也就是说:'static-list vs runtime-ability drift' 这一族最终不是靠'把静态列表补全'收口,而是靠'让静态表不再手写 ability 子命令'收口。

### Runtime e2e verified

`vfx coverage` 不再 preflight 报红,runtime 实际返 `Coverage: 733 registered, 2 missing, 720 unused, 63 missing input defaults, 0 missing material renderers, 7 empty structure, 64 unknown properties` 跟 `VfxCommandFactory.cpp:182 RegisterCommand(TEXT("coverage"), UVfxCoverageCommand::StaticClass())` 1:1 lock。

### Pattern codified

跟 session25 'meta-NOTE line-anchor' 同 cpp-doc-fix family 但 polarity 不同 — session25 是 prose comment,本 fix 是 array literal entry。

---

## §4 — [tool-fix-170 2026-06-29] references '35+' off-by-one doc-fossil closure

**Context**:提取自 SKILL.md §经验库 / Known Pitfalls 段,原 blockquote 描述 tool-fix-170 fix 闭合 references 数量 quantitative claim '35+' off-by-one。

### 痛点

tool-fix-158 (commit 8103ae1 2026-06-29) 修了 llm-vfx 4 references/*.md line count drift + 派生 past-EOF 重算,但漏扫 SKILL.md L615 主体的 references 数量 quantitative claim '35+' off-by-one:filesystem `ls .claude/skills/llm-vfx/references/ | wc -l` = 35(exact),'35+' 隐含 '>35' 不成立。

### Fix scope

1 file llm-vfx/SKILL.md '35+' → '35' (1 line) 跟 tool-fix-170 primary fix 同 family 'doc-fossil count/asset claim drift'。

### Source-of-truth

1 重 lock:`filesystem count` 跟 doc 声明 1:1 锁定 —— tool-fix-170 闭合时 `ls .claude/skills/llm-vfx/references/ | wc -l` = 35,doc '35' 同步;此后 references 又增补,SKILL.md 正文已随实际计数更新为 **37**(本次复核:`ls .claude/skills/llm-vfx/references/ | wc -l` = 37)。计数变动时必须同步 SKILL.md 正文与本 § 的 live 读数,否则复现同一 off-by-one。

---

## Session history

- **session127 (2026-07-10)**: llm-vfx/SKILL.md forensic extraction — 24454B → ~21KB estimated(待 session 末 e2e verify 最终值) + new SKILL_CHANGELOG.md 保留 4 §N entries (~6KB)。沿用 doc-noise-reduction skill-main-doc forensic extraction 模式(同批在多个 LLM 系列 skill 上跑过,单 skill 正文缩减比例 16%–72%),本 skill 是该模式扩展到第 9 个 skill。