---
layout: doc
title: LLM VFX v1.0.0 — generate Niagara Systems from one JSON file, with a new GUI
date: 2026-12-02
tag: Plugin
summary: |
  The first v1.0.0 release candidate of LLM VFX: a single `.llmvfx` JSON file produces
  a real `UNiagaraSystem`, and existing systems export back to JSON. Modules are
  discovered by engine reflection rather than a hardcoded whitelist, a three-stage
  preflight (definition validation → module dependency check with auto-fix →
  post-compile Niagara VM diagnostics) catches problems before anything is written,
  and a compile-and-save gate refuses to write an asset whose compiled VM no longer
  matches its graph. Ships the new LLM VFX Studio panel, one click away from the
  Level Editor main toolbar. UE 5.5 / 5.6 / 5.7 / 5.8 Win64 Development
  BuildPlugin -rocket all pass with 0 errors and 0 warnings in the plugin.
emoji: 🎆
slug: llm-vfx-1.0.0
---

# LLM VFX v1.0.0

> 🎆 **First v1.0.0 release candidate.** Write an effect as one JSON file:
> emitters, modules, renderers and exposed parameters live in `.llmvfx`, and the
> plugin compiles them into a real `UNiagaraSystem` — or exports a system already
> in the engine back to JSON so you can diff it. Plus the new **LLM VFX Studio**
> panel, one toolbar button away. Engine compatibility: 5.5 / 5.6 / 5.7 / 5.8.

## ✨ Core capabilities

- **One JSON file in, Niagara out** — an `.llmvfx` definition becomes a
  `UNiagaraSystem` asset; `vfx export` serializes an asset back to JSON, so the
  round trip is diffable and version-controllable.
- **9 JSON-in / JSON-out subcommands** — `generate`, `export`, `param`, `get`,
  `list-params`, `inspect`, `compile`, `coverage`, `preset`.
- **Reflective module discovery** — every Niagara module the engine registers is
  found automatically, with no hardcoded whitelist to maintain; new modules show
  up when you upgrade the engine. `vfx coverage` reports the module coverage map
  (`totalRegistered` / `byCategory` / `missing` / `unused` / `fallbackOnly`).
- **Three-stage preflight** —
  1. **Stage 1 · definition validation** — reads the definition only, before
     anything is written, and reports errors with actionable suggestions.
  2. **Stage 2 · module dependency check** — checks module dependencies per
     emitter and offers auto-fix actions.
  3. **Stage 3 · post-compile diagnostics** — collects compile errors from the
     Niagara VM after a forced compile; if there are errors, the asset is not
     written.
- **Compile-and-save gate** — a Niagara asset stores two representations of the
  same behavior: the graph (what the stack shows) and the compiled VM (what
  actually runs). The plugin writes to disk only when the two agree. When they
  don't, the asset stays dirty in memory and the command says so, instead of
  shipping a package whose VM still runs the old behavior — a one-shot burst
  emitter that keeps looping forever because its VM is still on the `Infinite`
  branch of EmitterState's `Loop Behavior` switch.
- **Doctor health check** — `vfx inspect <asset> --doctor` grades a system (or a
  whole content directory) by problem count, from asset ground truth rather than
  guesswork.
- **Read-only runtime probe** — `vfx inspect <asset> --runtime` inspects the PIE
  instance bound to that system: execution state, live particle count, live
  age / lifetime ranges. Read-only; it never modifies the asset.

## 🖥️ LLM VFX Studio (the new GUI)

A Slate panel registered as a Nomad tab, so it can dock anywhere in your editor
layout. **Both entry points open the same tab**:

- `Window` → `LLM VFX` in the Level Editor main menu;
- the `LLM VFX` button on the Level Editor **main toolbar**.

Left is **NIAGARA SYSTEMS**: a search box filters by asset name, package path or
object path (case-insensitive), a single click selects a row, a double click opens
it in the asset editor, and `Refresh` re-reads the list from the Asset Registry.
With a row selected you get `Open` (open the asset), `Load JSON` (serialize the
system into the JSON editor), `Export` (write the system out as a `.llmvfx` file)
and `Sync to CB` (reveal and select the asset in the Content Browser — it locates
it, it does not write the JSON back).

Right is **JSON DEFINITION**: `Import .llmvfx` (reads a file into the editor and
**generates nothing**), `Validate JSON` (checks JSON syntax and the `.llmvfx`
schema, and reports the emitter / module / renderer counts), `Format JSON`
(reformats according to the `Pretty Print` toggle) and `Generate Niagara`
(explicitly generates to the target path). Under the buttons sits the **target
preview** line, showing which package path this run would write to. It refreshes
when the JSON text is committed, loaded, validated or generated — not on every
keystroke. The bottom bar holds `Output Path` (default `/Game/VFX/Generated`), the
`Pretty Print` toggle and `Export Module Schema`. The log pane is color-graded
(errors red, warnings amber) and can be `Clear`ed.

**Overwrites ask first**: when an asset of the same name already exists at the
target path, the panel pops a **Yes / No** confirmation before overwriting — it
never overwrites silently.

## 🎯 CustomHLSL and the optional Python preview

- **CustomHLSL modules** — declare the module type as `CustomHLSL` and put your
  HLSL source in the `code` field; the plugin builds a `UNiagaraNodeCustomHlsl`
  node directly. The `Particles.*` namespaced attributes are the supported custom
  HLSL syntax. Preflight rejects `smoothstep`, which VectorVM does not implement,
  and points you at the linear / Hermite equivalents. See
  `Examples/FireworkHLSL.llmvfx`.
- **Optional `vfx_preview` Python ability** — requires LLMEasyShell. One call
  covers PIE setup / spawn / state / destroy (`setup`, `spawn`, `state`,
  `destroy`). The host-side tools `capture_vfx_preview.py`,
  `verify_vfx_preview.py` and `vfx_pixel_diff.py` need Pillow and NumPy; those
  packages are optional, are reported as missing explicitly, and are **never
  installed automatically**. The panel itself renders no viewport and never
  starts PIE on its own.

## 🧪 Verification

**Whole-plugin builds across four engine versions** — UE 5.5 / 5.6 / 5.7 / 5.8,
Win64 Development, `BuildPlugin -rocket`: all four **PASS with 0 errors and
0 warnings in the plugin** (8 min 58 s for the whole round, with one compile log
kept per engine version).

**6 new GUI / toolbar / path tests, all passing** —

| Test | What it covers |
|------|----------------|
| `LLMVFX.Editor.Panel.GuiAcceptance` | Opens the panel and checks the layout and widgets item by item (`Open` / `Load JSON` / `Export` / `Sync to CB` / `Import .llmvfx` / `Validate JSON` / `Format JSON` / `Generate Niagara` / `Export Module Schema` / `Pretty Print` / the output-path field), confirms these are real Slate widgets rather than images, and confirms the toolbar button actually brings the panel up |
| `LLMVFX.Editor.Panel.SmokeGenerate` | Types into the panel's own JSON editor with real Slate input, clicks `Validate JSON`, changes the output path, clicks `Generate Niagara`, checks the asset lands on disk and enters the Asset Registry, then cleans up after itself |
| `LLMVFX.Editor.Toolbar.Registration` | Queries the live `UToolMenus` registry: the button sits in the `LLMVFX` section of `LevelEditor.LevelEditorToolBar.User`, is labelled `LLM VFX`, its icon brush resolves in the editor style, and pressing it opens the panel tab |
| `LLMVFX.Unit.Panel.OutputPathNormalization` | Output-path normalization (leading slash added, backslashes converted, trailing slash dropped) |
| `LLMVFX.Unit.Panel.TargetPathValid` | Valid target paths resolve |
| `LLMVFX.Unit.Panel.TargetPathRejectsInvalidInput` | Invalid target paths are refused |

The engine log records all six as `Test Completed. Result={Success}`. The smoke
test really did write `/Game/VFX/Generated/NS_LLMVFXGuiSmoke` — it was deleted
afterwards, so no leftover asset is left in the project.

## 💥 Breaking changes

**None.** This is the first release candidate; there is no older API to migrate from.

## ⚠️ Known issues

The parts that are still open, stated plainly:

- **13 pre-existing red tests in the plugin test suite are still not fixed**;
  this release did not close them.
- **`LLMVFX.LLMVFXPreflightRuleEngine.BuiltinRules` still crashes with an
  out-of-bounds access on an empty array**: the case sets
  `ModuleUnknownPropertyCount` to 1 without filling `ModuleUnknownKeys`, and the
  rule engine reads `ModuleUnknownKeys[0]` directly while assembling the
  suggestion text. Not fixed.
- **The Fab listing is not submitted yet** — this release is **not** on Fab. The
  Fab listing, the per-engine-version zip hosting, and the hosting of the
  standalone example project are all still pending.
- **Mac and Linux are declared but not built locally**: only Win64 was built on
  this machine. `LLMVFX.uplugin` lists Win64 / Mac / Linux in its
  `PlatformAllowList`, but neither macOS nor Linux has been verified here.
- **The native file dialog behind the panel's `Import .llmvfx` has not been
  exercised end to end**: the automation drives the panel's real Slate widgets,
  and the operating system's file picker is outside that scope.

---

## Install

Drop the `LLMVFX` folder into your project's `Plugins/` directory. The engine
plugins **Niagara** and **EditorScriptingUtilities** are enabled automatically by
`LLMVFX.uplugin`. **LLMEasyShell is optional** — with it installed the plugin
also registers the `vfx` ability and its own `vfx_preview` Python ability; without
it the plugin still builds and runs, and the same `vfx` command surface stays
reachable from Blueprint through `ULLMVFXCommandHandler::ExecuteWithResult`.

The plugin declares exactly one C++ module, `LLMVFXEditor`, of type `Editor` — it
declares **no Runtime C++ module**. Its `Content/` folder does carry content: the
schemas (`NiagaraModuleSchema.llmvfxschema`, `ModuleSpecs.llmvfxspec`,
`PreflightRules.llmvfxspec`) and the optional Python abilities under
`Content/Python/LLMVFXAbilities/`. How that content is treated during cook and
packaging is not claimed here.

Full reference: [LLM VFX →](../../llm-vfx/)
