# YominUnreal Plugins

> **AI-powered Unreal Engine development tools.**
> Define your intent in JSON — the plugin turns it into a real engine asset.

<p align="center">
  <img src="./docs/public/covers/llm-dynamic-ui/hero.png" alt="YominUnreal Plugins — one chat to rule them all" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/YominUnreal%20Plugins-UMG%20%C2%B7%20Material%20%C2%B7%20StateTree%20%C2%B7%20MetaSound%20%C2%B7%20Niagara-0d6efd?style=for-the-badge&logo=unrealengine&logoColor=white" alt="YominUnreal Plugins — UMG · Material · StateTree · MetaSound · Niagara"/>
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.5%2B-blue.svg)](https://www.unrealengine.com/)
[![Available on Fab](https://img.shields.io/badge/Available%20on-Epic%20Fab-8a3ffc.svg)](https://www.fab.com/listings/d84f1501-b45a-49c2-8069-40132482d0fd)
[![Docs](https://img.shields.io/badge/Docs-VitePress-success.svg)](https://ituiyuio.github.io/Yomin-Fab-LLM-Unreal-Plugin/)

YominUnreal is a suite of five **DSL-driven** Unreal Engine 5 editor plugins. Each one reads a focused JSON dialect and compiles it into a real engine asset — **UMG Widget, Material, StateTree, MetaSound, or Niagara System** — so you (or your LLM copilot) can author complex UE5 content from text instead of clicking through graph editors.

Built for **AI-assisted workflows** and **rapid iteration**. Compose, don't subclass. Round-trip from graph editor back to JSON anytime.

---

## 🎮 Get It On Fab

**Epic Fab** — the official Unreal Engine marketplace. Three listings are live, more are in submission.

| Plugin | Fab Listing |
|--------|-------------|
| **LLM Dynamic UI** | [View on Fab →](https://www.fab.com/listings/d84f1501-b45a-49c2-8069-40132482d0fd) |
| **LLM Material**   | [View on Fab →](https://www.fab.com/listings/109df9bd-955a-420a-ae17-d23e5040f81c) |
| **LLM StateTree**  | [View on Fab →](https://www.fab.com/listings/0e19efd3-6898-4d0f-b7de-5e9fb9a32951) |
| **LLM VFX**        | _Fab listing pending — submission in progress_ |

*LLM MetaSound is currently distributed through this repository only — Fab listing coming soon.*

---

## The Five Plugins

| | Plugin | What It Makes | Highlights | Engine |
|---|--------|---------------|------------|--------|
| 🎨 | **LLM Dynamic UI** | UMG Widget Blueprints | Full UMG + CommonUI, layout / animation / SDF effects | 5.5 – 5.8 |
| 🎭 | **LLM Material**   | Material assets | Expression graph, UE5 **Substrate**, inline `.ush` HLSL | 5.5 – 5.8 |
| 🌲 | **LLM StateTree**  | StateTree AI assets | Tasks, conditions, Utility-AI considerations, parameter binding | 5.5 – 5.8 |
| 🔊 | **LLM MetaSound**  | `UMetaSoundSource` / `UMetaSoundPatch` | Generators, filters, envelopes, mixers, bus IO | **5.7 – 5.8** |
| 🎆 | **LLM VFX**        | `UNiagaraSystem` assets | JSON → Niagara, 3-stage preflight with auto-fix, compile-and-save gate, doctor health check, read-only runtime probe | 5.5 – 5.8 |

Every plugin ships with:
- A **documented DSL** (`.llmui` / `.llmmat` / `.llmstate` / `.llmmetasound` / `.llmvfx`)
- A **JSON ↔ asset round-trip** in the editor panel
- A **schema file** for LLM tool-use and validation

---

## 🧱 Plus: LLM White Box

Not a DSL plugin — a **command surface** for level design. 15 JSON-returning
commands lay out real BSP geometry (rooms, walls, doorways, stairs, subtractive
cuts) in the running editor, with named-group material filtering, BSP recompile,
and a reproducible castle-in-a-valley sample generator. Engine 5.5 – 5.8.

| | Plugin | What it makes | Highlights | Engine |
|---|--------|---------------|------------|--------|
| 🧱 | **LLM White Box** | Native BSP level geometry | 15 commands, one-shot rooms and wall segments, group material filtering, `python castle build` sample generator | 5.5 – 5.8 |

---

## Why YominUnreal?

| | |
|---|---|
| 🤖 **LLM-Native**<br>Structured text is what models produce — no editor scraping | 🔀 **Diffable**<br>Your UMG, Material, AI, audio lives in version control |
| 🧩 **Composable**<br>Combine nodes, don't subclass | 🔄 **Round-Trip**<br>Export any asset back to JSON to iterate with an AI assistant |

---

## 🤖 AI Agent Skills

Eight **AI agent skills** live under the [`skills/`](./skills/) directory — drop-in instructions that LLM-powered coding assistants (Claude Code, Cursor, Codex, OpenCode, etc.) can load to author assets or drive the editor. Point your agent at the right `SKILL.md` and it knows the full DSL schema, supported nodes, and authoring patterns — no editor scraping required.

### 🎨 Asset Authoring Skills (write JSON → editor compiles to asset)

| Plugin | Skill File |
|--------|-----------|
| 🎨 LLM Dynamic UI  | [`skills/llm-dynamic-ui/SKILL.md`](./skills/llm-dynamic-ui/SKILL.md) |
| 🎭 LLM Material    | [`skills/llm-material/SKILL.md`](./skills/llm-material/SKILL.md) |
| 🌲 LLM StateTree   | [`skills/llm-statetree/SKILL.md`](./skills/llm-statetree/SKILL.md) |
| 🔊 LLM MetaSound   | [`skills/llm-metasound/SKILL.md`](./skills/llm-metasound/SKILL.md) |
| 🎆 LLM VFX         | [`skills/llm-vfx/SKILL.md`](./skills/llm-vfx/SKILL.md) |

### 🛠️ Editor Control Skills (drive a running UE editor from the CLI)

| Plugin | Skill File | What it does |
|--------|-----------|--------------|
| 🛠️ LLM Easy Shell      | [`skills/llm-easy-shell/SKILL.md`](./skills/llm-easy-shell/SKILL.md)         | 37 native commands + hundreds of Python sub-commands — spawn actors, edit properties, call blueprint functions, trigger Live Coding, take screenshots |
| 🛠️ LLM Easy Shell Lite | [`skills/llm-easy-shell-lite/SKILL.md`](./skills/llm-easy-shell-lite/SKILL.md) | Read-only subset — 9 safe exploration commands + self-maintenance `livecoding` (alias `reload`, Windows only) + 4 bundled Python abilities (`gamestate`/`mesh_check`/`vfx_coverage` read-only, `simple` is a demo); the PyAbility runtime itself is an open surface, not sandboxed |
| 🧱 LLM White Box       | [`skills/llm-white-box/SKILL.md`](./skills/llm-white-box/SKILL.md)           | BSP level whiteboxing — 15 commands, the two-step rendering rule, and the measured BSP pitfalls that silently produce wrong geometry |

**How to install:** drop the skill folders into your project's `<tool>/skills/` directory (e.g. `<your-ue-project>/.claude/skills/` for Claude Code). See the [full installation guide →](https://ituiyuio.github.io/Yomin-Fab-LLM-Unreal-Plugin/skills/installation).

---

## See It In Action

A `.llmui` login panel → a real UMG Widget Blueprint:

```json
{
  "version": "2.0",
  "name": "LoginScreen",
  "parentClass": "CommonActivatableWidget",
  "rootWidget": {
    "id": "root",
    "type": "VerticalBox",
    "children": [
      { "id": "title", "type": "Text",
        "style": { "fontSize": 28, "fontWeight": "Bold", "color": "#FFD84D" },
        "content": { "text": "Welcome Back" } },
      { "id": "loginBtn", "type": "Button",
        "style": { "normalColor": "#1a66cc", "hoveredColor": "#3388ff", "cornerRadius": 8 },
        "content": { "text": "Login" },
        "events": { "onClick": "OnLoginClicked" } }
    ]
  }
}
```

One click in the editor panel — and the Widget Blueprint is on disk. The other four plugins work exactly the same way.

---

## 📚 Documentation

Full guides, schema references and example projects:

**🌐 https://ituiyuio.github.io/Yomin-Fab-LLM-Unreal-Plugin/**

| | |
|---|---|
| 🎨 **LLM Dynamic UI**<br>UMG Widgets from JSON | 🎭 **LLM Material**<br>Materials from JSON |
| [Get Started →](./docs/llm-dynamic-ui/getting-started.md) | [Get Started →](./docs/llm-material/getting-started.md) |
| 🌲 **LLM StateTree**<br>AI behavior from JSON | 🔊 **LLM MetaSound**<br>Audio graphs from JSON |
| [Get Started →](./docs/llm-statetree/getting-started.md) | [Get Started →](./docs/llm-metasound/getting-started.md) |
| 🧱 **LLM White Box**<br>BSP level whiteboxing for agents | 🎆 **LLM VFX**<br>Niagara Systems from JSON |
| [Overview →](./docs/llm-white-box/index.md) | [Overview →](./docs/llm-vfx/index.md) |
| 🤖 **AI Agent Skills**<br>How to load skills into Claude Code / OpenCode / Cursor / Codex | |
| [Skills Guide →](./docs/skills/index.md) | |

---

## License

[MIT](./LICENSE) © 2026 Yiming Wang &lt;yomin_noahwang@foxmail.com&gt;
