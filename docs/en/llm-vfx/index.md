---
outline: [2, 3]
---

# LLM VFX

> JSON-driven Niagara System generation for Unreal Engine 5 — a `.llmvfx` JSON
> definition is parsed, validated, compiled and written out as a `UNiagaraSystem`
> asset, with a reverse export back to JSON.
> The plugin declares one C++ module, `LLMVFXEditor` (`Type: Editor`), and **no runtime module**.

**Quick value:** 9 JSON-in / JSON-out subcommands (`generate` · `export` ·
`param` · `get` · `list-params` · `inspect` · `compile` · `coverage` · `preset`)
· 3-stage preflight with auto-fix · compile-and-save gate · `vfx inspect
--doctor` health grading · read-only `--runtime` Play In Editor probe ·
UE 5.5 / 5.6 / 5.7 / 5.8.

---

## Core Features

- **JSON → Niagara** — describe emitters, modules, renderers and exposed
  parameters in a `.llmvfx` file; the plugin builds a real `UNiagaraSystem`.
- **Bidirectional** — export an existing Niagara System back to `.llmvfx` JSON
  so the definition can be diffed and version-controlled.
- **Reflective module discovery** — every Niagara module registered with the
  engine is discovered automatically. There is no hard-coded whitelist to
  maintain when a new engine version ships new modules.
- **3-stage preflight** — stage 1 validates the definition, stage 2 checks
  per-emitter module dependencies and proposes auto-fixes, stage 3 harvests
  Niagara VM compile errors after the forced compile. A stage 3 error blocks
  persistence.
- **Compile-and-save gate** — the asset is written to disk **only** when its
  compiled VM still matches its graph. Otherwise the asset stays dirty in
  memory and the command says so, instead of shipping a package whose VM
  still runs the old behaviour.
- **Doctor health check** — `vfx inspect --doctor` grades a system (or a whole
  content folder) by problem count, read from asset ground truth.
- **Runtime probe** — `vfx inspect --runtime` is a read-only probe of the Play
  In Editor instances bound to a system: execution state, live particle counts
  and live age / lifetime ranges.
- **Editor GUI — LLM VFX Studio** — one Slate panel, reachable from
  `Window` → `LLM VFX` and from the Level Editor main toolbar; both open the
  same Nomad tab. A searchable Niagara System list with `Open` / `Load JSON` /
  `Export` / `Sync to CB`, a JSON editor with `Import .llmvfx` /
  `Validate JSON` / `Format JSON` / `Generate Niagara`, a target preview, the
  output path, the pretty-print toggle, module schema export and a
  colour-coded log.
- **Content Browser integration** — context-menu entries for import, export
  and schema generation.
- **Parameter presets** — `sparkle`, `fire`, `smoke`, `liquid`, `explosion`,
  applied as `User.*` parameter values.
- **Optional LLMEasyShell integration** — when LLMEasyShell is installed the
  plugin registers a `vfx` ability plus a plugin-hosted `vfx_preview` Python
  ability. Without it the plugin still builds and runs, and the same command
  surface stays reachable from Blueprint.

---

## Quick Preview

```json
{
  "name": "SimpleSparkle",
  "emitters": [
    {
      "name": "Sparkle",
      "lifetime": 1.5,
      "spawnRate": 50,
      "modules": [
        { "type": "InitializeParticle", "lifetime": { "min": 0.5, "max": 1.5 } },
        { "type": "AddVelocity",        "velocity": { "x": 0, "y": 0, "z": 200 } },
        { "type": "GravityForce",       "gravity":  { "x": 0, "y": 0, "z": -980 } }
      ],
      "renderers": [
        { "type": "SpriteRenderer", "material": "/Engine/EngineMaterials/DefaultSpriteMaterial" }
      ]
    }
  ]
}
```

The same definition, driven from an agent through the optional LLMEasyShell
ability:

```bash
> vfx generate /Game/VFX/Sparkle --from Plugins/LLMVFX/Examples/SimpleSparkle.llmvfx
{"success": true, "output": "...", "error": ""}

> vfx inspect /Game/VFX/Sparkle --doctor
VERDICT HEALTHY: 0 problem(s), 2 info
```

---

## Technical Information

**Features:** JSON-driven Niagara System generation from `.llmvfx` definitions; bidirectional JSON ↔ UNiagaraSystem conversion; reflective discovery of engine-registered Niagara modules; 3-stage preflight (definition validation / module-dependency check with auto-fix / post-compile diagnostic harvest); compile-and-save gate that refuses to write an asset whose compiled VM no longer matches its graph; doctor health check; read-only Play In Editor runtime probe; LLM VFX Studio Slate panel (Level Editor `Window` menu and main toolbar); Content Browser import/export entries; named parameter presets; optional LLMEasyShell ability integration.

**Code Modules:** LLMVFXEditor (Editor)

**Number of Blueprints:** 0

**Number of C++ Classes:** 21

**Network Replicated:** No

**Supported Development Platforms:** Windows: Yes, Mac: Yes, Linux: Yes

**Supported Target Build Platforms:** Windows, Mac, Linux (the plugin declares one C++ module, `LLMVFXEditor`, with `Type: Editor` — it declares no runtime module)

**Documentation Link:** [LLM VFX guide](https://ituiyuio.github.io/Yomin-Fab-LLM-Unreal-Plugin/llm-vfx/) (this page) — `Documentation.md` in the plugin folder ships the same content

**Example Project:** A standalone example project — a `.uproject` descriptor that declares LLMVFX as a dependency and does **not** bundle the plugin itself — is being prepared for this release. Its hosted download link (Google Drive / Dropbox / OneDrive) will be published in the Fab listing's **Example Project** field at submission time; there is no permanent link yet. The plugin's bundled `Examples/` folder contains ready-made `.llmvfx` definitions and is **not** a substitute for that standalone project.

**Important/Additional Notes:** Requires the engine plugins **Niagara** and **EditorScriptingUtilities**, both of which ship with UE 5.5 / 5.6 / 5.7 / 5.8 and are enabled automatically by the `.uplugin`. **LLMEasyShell is optional**: when it is installed the plugin registers the `vfx` ability and the plugin-hosted `vfx_preview` Python ability; without it the plugin still builds and runs, and the same `vfx` command surface remains reachable from Blueprint through `ULLMVFXCommandHandler::ExecuteWithResult`. The host-side preview tools (`capture_vfx_preview.py`, `verify_vfx_preview.py`, `vfx_pixel_diff.py`) require **Pillow** and **NumPy**; those packages are optional, are reported as missing explicitly, and are **never installed automatically**. Supported engine versions: UE 5.5, 5.6, 5.7 and 5.8 — one Fab Project Version and one package per engine version. All documentation is in English.

---

## Build Environment

### Required Host Plugins

Two engine plugins must be enabled in the host project before the plugin can be
compiled. Both ship with Unreal Engine 5.5–5.8 and do not have to be downloaded
separately:

| Plugin | Why | Who enables it |
|--------|-----|----------------|
| **Niagara** | Required for `UNiagaraSystem`, the emitter / script / renderer types, and the Niagara parameter store. | **This plugin**, automatically — listed in `LLMVFX.uplugin` under the `Plugins` key with `Enabled: true`. |
| **EditorScriptingUtilities** | Required for editor-time asset operations (`EditorAssetLibrary`). | **This plugin**, automatically — same mechanism. |

Either way, the host project can enable them explicitly:

```json
"Plugins": [{ "Name": "Niagara", "Enabled": true }]
```

```json
"Plugins": [{ "Name": "EditorScriptingUtilities", "Enabled": true }]
```

> When the plugin is installed through the Unreal Editor's Plugins browser, the
> editor detects these engine plugins and prompts to enable them.

**Optional integration (not a dependency):** `LLMEasyShell` is detected at build
time by `CheckModuleExists("LLMEasyShell")` in `LLMVFXEditor.Build.cs`. When
present, the module compiles with `WITH_LLMEASYSHELL=1` and registers the `vfx`
ability plus the plugin-hosted `vfx_preview` Python ability. When absent, the
macro is `0`, no LLMEasyShell header is included, and the plugin builds and runs
unchanged.

### Module Dependencies

The plugin declares one module, `LLMVFXEditor` (`Type: Editor`), in
`Source/LLMVFXEditor/LLMVFXEditor.Build.cs`:

**Public dependencies:**
- `Core`, `CoreUObject`, `Engine` — base runtime types
- `Slate`, `SlateCore`, `InputCore` — the editor GUI panel (Slate widget class + `SListView` for the asset list)
- `Json`, `JsonUtilities` — `.llmvfx` parsing and schema serialization
- `Niagara`, `NiagaraCore` — Niagara data types and core infrastructure
- `NiagaraShader` — `NiagaraShared.h` (`FNiagaraCompileEvent`), included by `Public/Preflight/FLLMVFXPostCompileCollector.h`
- `UnrealEd`, `AssetTools` — editor-only, but public because the plugin's own public headers derive from `UFactory` (UnrealEd) and `FAssetTypeActions_Base` (AssetTools); a public header may not depend on a module that is only a private dependency

**Private dependencies:**
- `EditorSubsystem` — `UEditorSubsystem` base class
- `ToolWidgets`, `ToolMenus` — Slate controls and menu registration
- `EditorScriptingUtilities` — asset operations
- `AssetRegistry` — asset queries and Niagara module discovery
- `PropertyEditor` — property editing
- `Projects` — Plugin Manager
- `ApplicationCore` — clipboard operations
- `NiagaraEditor` — `UNiagaraScriptSource`, `UNiagaraGraph`, `NiagaraEditorUtilities`
- `Sequencer` — `ISequencerModule.h`, pulled in transitively by `NiagaraEditorUtilities.h`
- `RHI` — `GIsNullRHI` for CLI mode detection
- `ContentBrowser` — Content Browser sync
- `DesktopPlatform` — `IDesktopPlatform` (file open dialogs)

**Conditional dependency:**
- `LLMEasyShell` — added only when `CheckModuleExists("LLMEasyShell")` succeeds

The module sets `PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs` and
`bEnableExceptions = true`.

### C++ Header Requirements

The plugin source includes engine headers explicitly rather than relying on
transitive PCH includes, which is required for a clean `-rocket` (IWYU) build.
If you reuse parts of this plugin's code in another module, cover the same set
of dependencies or add the includes directly:

| Header | Module |
|--------|--------|
| `NiagaraSystem.h`, `NiagaraEmitter.h`, `NiagaraEmitterHandle.h`, `NiagaraTypes.h`, `NiagaraParameterStore.h`, `NiagaraScript.h`, `NiagaraVariant.h`, `NiagaraCommon.h`, `NiagaraConstants.h`, `NiagaraComponent.h` | `Niagara` |
| `NiagaraShared.h` | `NiagaraShader` |
| `NiagaraGraph.h`, `NiagaraScriptSource.h`, `NiagaraNodeFunctionCall.h`, `NiagaraNodeOutput.h`, `EdGraphSchema_Niagara.h` | `NiagaraEditor` |
| `NiagaraRendererProperties.h`, `NiagaraSpriteRendererProperties.h`, `NiagaraMeshRendererProperties.h`, `NiagaraRibbonRendererProperties.h`, `NiagaraLightRendererProperties.h` | `Niagara` |
| `ViewModels/Stack/NiagaraStackGraphUtilities.h`, `NiagaraEditorUtilities.h` | `NiagaraEditor` |
| `AssetRegistry/AssetRegistryModule.h`, `AssetRegistry/IAssetRegistry.h` | `AssetRegistry` |
| `AssetRegistry/AssetData.h` | `CoreUObject` |
| `EditorAssetLibrary.h` | `EditorScriptingUtilities` |
| `IAssetTools.h`, `AssetToolsModule.h`, `AssetTypeActions_Base.h` | `AssetTools` |
| `PackageTools.h`, `FileHelpers.h`, `Editor.h`, `Subsystems/AssetEditorSubsystem.h`, `Factories/Factory.h` | `UnrealEd` |
| `EdGraph/EdGraph.h`, `EdGraph/EdGraphNode.h`, `EdGraph/EdGraphPin.h` | `Engine` |
| `EditorSubsystem.h` | `EditorSubsystem` |
| `ToolMenus.h` | `ToolMenus` |
| `Dom/JsonObject.h`, `Dom/JsonValue.h`, `Serialization/JsonReader.h`, `Serialization/JsonSerializer.h`, `Serialization/JsonWriter.h` | `Json` |
| `DesktopPlatformModule.h`, `IDesktopPlatform.h` | `DesktopPlatform` |
| `Misc/AutomationTest.h` | `Core` (automation tests only) |

### Verifying a Clean Build

1. **Delete `Intermediate/`, `Binaries/`, `Build/`, `Saved/`** folders inside
   the plugin directory — these are regenerated on each compile and must not be
   included in distributions.
2. Run a full rebuild from a **clean Intermediate state** with the Automation
   Tool, using `-rocket` to mirror the Fab scanner configuration (IWYU +
   shipping ABI):
   ```
   cd "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles"
   RunUAT.bat BuildPlugin -plugin="D:/path/to/LLMVFX.uplugin" -package="D:/Temp/LLMVFX" -platform=Win64 -configuration=Development -rocket
   ```
   Repeat with `UE_5.5`, `UE_5.6` and `UE_5.7` in the path to verify every
   engine version you publish — each engine version ships as its own package
   with its own Fab Project Version. The plugin path must be outside the engine
   directory.
3. Confirm zero errors and zero warnings (deprecation warnings such as `C4996`
   are treated as errors by marketplace scanners).
4. `BuildPlugin -package` builds into a fresh temporary host project under the
   `-package` directory, so the plugin's own `Intermediate/` is not reused and
   does not need to be cleared beforehand.

### UE Version Compatibility

- **Supported:** UE 5.5, 5.6, 5.7, 5.8 (one clean `BuildPlugin -rocket` pass per
  engine version)
- The plugin uses `CoreMinimal.h` as its PCH entry point and includes engine
  headers explicitly, so it does not depend on engine PCH transitives.
- Behavioural note: UE 5.5 does not export
  `FNiagaraStackGraphUtilities::GetStackFunctionInputs` (Epic added the
  `NIAGARAEDITOR_API` export macros in UE 5.6), so on UE 5.5 the pin-type
  resolver skips that one fallback tier and relies on the L1 module registry
  plus `UEdGraphPin` introspection. The resolver keeps the same tier order on
  every supported version.
- Behavioural note: from UE 5.7 on, the `UpdateAge` Niagara module is an
  `ObjectRedirector` to `ParticleState`. The generator template injects a single
  age module so the update chain does not end up with two nodes writing
  particle lifetime state.

---

## Features

| Feature | Description |
|---------|-------------|
| JSON → Niagara | Generate a `UNiagaraSystem` from a `.llmvfx` JSON definition (emitters, modules, renderers, exposed parameters) |
| Bidirectional | Export an existing Niagara System back to `.llmvfx` JSON for diffing and version control |
| Reflective module discovery | Every Niagara module registered with the engine is discovered automatically — no hard-coded whitelist |
| 3-stage preflight | Stage 1 definition validation, Stage 2 module-dependency check with auto-fix, Stage 3 post-compile diagnostic harvest |
| Compile-and-save gate | The asset is written to disk only when its compiled VM still matches its graph |
| Doctor health check | `vfx inspect --doctor` grades a system (or a whole content folder) by problem count, read from asset ground truth |
| Runtime probe | `vfx inspect --runtime` is a read-only probe of the Play In Editor instances bound to a system |
| Editor GUI | `LLM VFX Studio` Slate panel — open it from `Window` → `LLM VFX` or from the Level Editor main toolbar: searchable Niagara System list with `Open` / `Load JSON` / `Export` / `Sync to CB`, JSON editor with `Import .llmvfx` / `Validate JSON` / `Format JSON` / `Generate Niagara`, target preview, output path, pretty print, module schema export and a colour-coded log |
| Content Browser integration | Context-menu entries "Import .llmvfx File", "Export to .llmvfx" and "Generate Schema" |
| Parameter presets | `sparkle`, `fire`, `smoke`, `liquid`, `explosion` — applied as `User.*` parameter values by `vfx preset` (command-only; the panel has no preset buttons) |
| Command surface | 9 subcommands: `generate`, `export`, `param`, `get`, `list-params`, `inspect`, `compile`, `coverage`, `preset` |
| Module coverage report | `vfx coverage` reports `totalRegistered`, `byCategory`, `missing`, `unused` and `fallbackOnly` |
| Optional PIE preview | Plugin-hosted `vfx_preview` Python ability (needs LLMEasyShell) for one-shot PIE spawn / state / destroy |

---

## File Formats

| Extension | Role |
|-----------|------|
| `.llmvfx` | The effect definition — JSON: emitters, modules, renderers, parameters |
| `.llmvfxschema` | Module type schema exported from the Asset Registry (`Content/Schemas/NiagaraModuleSchema.llmvfxschema`) |
| `.llmvfxspec` | Preflight rule pack (`Content/Schemas/PreflightRules.llmvfxspec`) — the 5 built-in rules, 3 of them also mirrored in JSON for documentation |
| `.uasset` | The generated `UNiagaraSystem` |

Bundled examples (`Plugins/LLMVFX/Examples/`): `SimpleSparkle.llmvfx`,
`FireworkTest.llmvfx`, `FireworkHLSL.llmvfx`, `FountainTest.llmvfx`,
`RainTest.llmvfx`, plus the preview plan `PreviewPlans/RichCapabilityProbe.json`.

---

## Command Reference

All commands are dispatched through `ULLMVFXCommandHandler`
(`ExecuteWithResult(Command, ArgsJson, ResultJson)`) and return JSON of the
shape `{"success": bool, "output": string, "error": string}`. The command set is
registered in `UVfxCommandFactory::RegisterBuiltInCommands`.

| Subcommand | Usage | Description |
|------------|-------|-------------|
| `generate` | `vfx generate [assetPath] --from <llmvfxFile> [--no-compile]` | Generate a Niagara System from a `.llmvfx` definition. When `assetPath` is omitted it is derived from the source file location under `Content/`. |
| `export` | `vfx export <assetPath> [--output <filePath>]` | Export a Niagara System back to `.llmvfx` JSON, to a file or to the response. |
| `param` | `vfx param <assetPath> <paramName> <value> [--type <type>]` | Set a `User.` parameter. Types: `float`, `int`, `bool`, `vec2`, `vec3`, `vec4`. |
| `get` | `vfx get <assetPath> <paramName>` | Look up a `User.` parameter and report its name, type and current value. |
| `list-params` | `vfx list-params <assetPath>` | List every `User.` parameter of a Niagara System. |
| `inspect` | `vfx inspect <assetPath> [flags]` | Report the structure of a Niagara System. Flags: `--emitters`, `--modules`, `--renderers`, `--params`, `--deep`, `--doctor`, `--runtime`. |
| `compile` | `vfx compile <assetPath>` | Force a recompile of the asset (`RequestCompile(true)`). |
| `coverage` | `vfx coverage` | Report the module coverage map: `totalRegistered`, `byCategory`, `missing`, `unused`, `fallbackOnly`. |
| `preset` | `vfx preset <assetPath> <presetName>` | Apply a named preset: `sparkle`, `fire`, `smoke`, `liquid`, `explosion`. |

**Help:** `vfx help` prints the command list, `vfx help --schema` adds the module
schema summary, and `vfx help <ModuleName>` prints the inputs, outputs and
script path of one Niagara module.

**Asset paths** use the `/Game/...` form. Paths coming from a shell are
normalized before use.

### Compile and save contract

A Niagara asset stores two representations of the same behaviour: the **graph**
(what the stack shows) and the **compiled VM** (what actually runs). They agree
only if the VM was baked after the last graph edit. `vfx generate` therefore:

1. invalidates Niagara's cached compile ids
   (`UNiagaraSystem::ForceGraphToRecompileOnNextCheck`) and requests a forced
   compile (`RequestCompile(true)`);
2. waits for the compile with a two-environment wait: under
   `GIsAutomationTesting` it uses Niagara's own `WaitForCompilationComplete`
   (the only public API that drives `QueryCompileComplete(true)`, and
   self-limited by the engine in automation); in the interactive editor it uses
   a bounded pumping loop (120 s budget) whose body runs
   `FAssetCompilingManager::Get().ProcessAsyncTasks(true)`,
   `PollForCompilationComplete` and `ProcessThreadUntilIdle` in turn — the raw
   wait is an unbounded game-thread deadlock there, while polling without
   pumping leaves the compile queued forever: Niagara signals completion
   through `FNiagaraSystemCompilingManager::QueueGameThreadFunction`, and only
   `FAssetCompilingManager` drains that queue. On timeout it logs and
   proceeds — the save gate refuses a desynchronized asset either way;
3. runs the Stage 3 compile validation before saving;
4. **saves only if the compiled VM matches the graph.** Otherwise the asset is
   left dirty in memory and the command says so, instead of writing a package
   whose VM still runs the old behaviour (for example a one-shot burst emitter
   that keeps looping because the VM still runs the `Infinite` branch of
   `EmitterState`'s `Loop Behavior` switch).

`vfx generate --no-compile` therefore means "build the graph only": no compile
is requested and **nothing is written to disk**. The sanctioned follow-up is:

```
vfx compile /Game/VFX/Sparkle     # forced recompile
                                   # wait for it to finish
save /Game/VFX/Sparkle
```

Stage 3 post-compile validation is gated by the console variable
`LLMVFX.Stage3.PostCompileValidation` (default `1`; set `0` to skip it).

### One-shot completion contract

For a burst without an explicit lifecycle owner, the generator defaults
`Loop Behavior` to `Once` **and** `Life Cycle Mode` to `Self`; the engine's
default `System` mode follows the system's loop policy instead. An explicit
`LifeCycleMode=System` in the DSL is preserved.

A generated effect has to actually stop at runtime. The chain is
`FNiagaraSystemInstance::HandleCompletion()` → every `FNiagaraEmitterInstance`
must reach `ENiagaraExecutionState::Complete` → the `EmitterState` module
(Life Cycle Mode = *Self*) only completes the emitter once
`Engine.<Emitter>.NumParticles` reaches zero, i.e. once every particle has died
according to `Particles.Lifetime`.

`Particles.Lifetime` must therefore reach the VM as a real, finite number.
LLMVFX writes module properties to their native inputs
(`Constants.<Emitter>.<Module>.<Pin>`). The legacy `SetVariables` assignment
path duplicated those writers and is no longer generated. This structural guard
is independent of the runtime completion test: neither one proves the other's
invariant.

---

## Diagnostics

### Preflight stages

| Stage | Scope | Behaviour |
|-------|-------|-----------|
| 1 | Definition | Read-only validation of the parsed `.llmvfx` definition against the module registry and the rule engine. Errors abort generation before anything is written. |
| 2 | Module dependencies | Per-emitter dependency check; produces diagnostics and auto-fix actions (`InsertModule`, `ReorderModules`). |
| 3 | Post-compile | Harvests Niagara VM compile errors and warnings after the forced compile, deduplicated against stages 1 and 2. A stage 3 error blocks persistence. |

The preflight result is serialized as a single well-formed JSON object under
`data.preflight` (`stage1`, `stage2`, `stage3`), together with `data.autoFixes`.

### Doctor health check (`vfx inspect <assetPath> --doctor`)

The doctor probe grades a Niagara system from asset ground truth — it reads the
emitter graph, not the compiled VM — and reports:

* no spawn source in the emitter-update chain (the emitter spawns nothing);
* a burst emitter stuck on `Loop Behavior = Infinite`;
* an empty spawn stage, or no `/Modules/Spawn/` module in the particle spawn chain;
* no age module (`ParticleState` / `UpdateAge`) or no `SolveForcesAndVelocity` in the update chain;
* a spawn-phase module misrouted into the update chain (velocity accumulating every frame);
* a duplicated age module;
* a missing renderer, or a renderer without a material;
* a spawn or update script whose compile status is not `UpToDate`.

Findings are split in two: **problems** mean the asset is actually broken,
**info** lines are advisory observations (orphan rapid-iteration key groups, "no
`InitializeParticle` in the spawn chain"). **The grade is the problem count
only** — a system with zero problems is `HEALTHY` regardless of the info count:

```
VERDICT HEALTHY: 0 problem(s), 2 info
```

Passing a content folder instead of an asset path grades every `UNiagaraSystem`
under that path (recursive) and prints a batch summary.

### Runtime probe (`vfx inspect <assetPath> --runtime`)

`--runtime` is a read-only probe of the Play In Editor instances bound to a
system. It reports the system instance's actual and requested execution state
and whether it is complete; per emitter, the execution state, the live
`NumParticles` and the live `Particles.Age` / `Particles.Lifetime` ranges
(CPU-simulated emitters only — GPU-simulated and stateless emitters have no CPU
particle data to read); and the engine's own dump for the system, captured from
`fx.Niagara.DumpComponents`.

It never changes runtime state, and states explicitly what it could not do:
`no_pie` (no Play In Editor session), `no_matching_instance` (no component in
PIE is bound to the system) or `no_live_instance` (components exist but none has
a live system instance).

Two engine-level constraints shape the implementation:

* `FNiagaraSystemInstanceController` carries no module API macro, so its
  out-of-line `DebugDump()` is not exported from the Niagara module and cannot
  be linked from this plugin. The probe therefore runs
  `fx.Niagara.DumpComponents filter=<System> full` and captures the `LogNiagara`
  output for the duration of the call. The engine's own `filter=` is a substring
  match, so the capture is narrowed to the blocks whose `Asset '<name>'` matches
  the requested system exactly.
* Particle attributes are read through the exported data set layout, not
  through Niagara's `FNiagaraDataSetDebugAccessor` — that struct has no module
  API macro either, so using it from this plugin compiles but fails to link.
  The probe reads `FNiagaraDataSetCompiledData.Variables` /
  `.VariableLayouts` and the buffer directly.

---

## Editor Integration

### LLM VFX Studio (Slate panel)

The plugin's editor GUI is a Slate panel titled **LLM VFX Studio**. It is
registered as a Nomad tab, so it can be docked anywhere in the editor layout,
and **both entry points open the same tab**:

- **Window → LLM VFX** — the Level Editor main menu entry.
- **The `LLM VFX` button on the Level Editor main toolbar.**

The menu entry, the tab and the toolbar button are labelled **LLM VFX**; the
panel's own title bar reads **LLM VFX Studio**.

![The LLM VFX button on the Level Editor main toolbar — a three-star sparkle icon](/llm-vfx/toolbar-llm-vfx-button.png)

*Toolbar entry: the `LLM VFX` button on the Level Editor main toolbar (sparkle icon) opens the same Nomad tab as `Window` → `LLM VFX`.*

![Actual LLM VFX Studio panel screenshot — NIAGARA SYSTEMS list on the left (host project assets redacted), JSON DEFINITION editor and LOG on the right, Output Path, Pretty Print and Export Module Schema at the bottom](/llm-vfx/llm-vfx-studio-panel.png)

*Panel screenshot (status `Generated`): a searchable Niagara Systems list with `Open` / `Load JSON` / `Export` / `Sync to CB` on the left, the JSON editor and its log on the right, the output path, the pretty-print toggle and the module schema export at the bottom. **The host asset list and count are redacted** (Project asset list redacted / Count redacted).*

**Header**

- Asset counter — `{n} of {total} Niagara Systems`: how many entries match the
  search filter, out of all the Niagara Systems in the project.
- Status — the outcome of the last operation (`Ready`, `Loaded`, `Valid`,
  `Invalid`, `Failed`, `Cancelled`, `Generated`), green on success and red on
  failure. `Cancelled` means the overwrite confirmation was answered **No**.

**Left — NIAGARA SYSTEMS**

| Action | Result |
|--------|--------|
| Search box | Filters the list by asset name, package path or object path (case-insensitive) |
| Single click | Selects a row; the selected object path is shown under the list |
| Double click | Opens the selected Niagara System in the asset editor |
| `Refresh` | Re-reads the Niagara Systems from the Asset Registry |

**Selected-asset buttons** (enabled only while a row is selected)

| Button | Result |
|--------|--------|
| `Open` | Opens the selected Niagara System in the asset editor |
| `Load JSON` | Serializes the selected system into the JSON editor |
| `Export` | Writes the selected Niagara System to a `.llmvfx` file on disk |
| `Sync to CB` | **Locates the asset in the Content Browser** — it reveals and selects it there. It does **not** write the JSON back into the asset |

**Right — JSON DEFINITION**

| Button | Result |
|--------|--------|
| `Import .llmvfx` | Reads a `.llmvfx` / `.json` file into the editor. **Nothing is generated — the log says so** |
| `Validate JSON` | Checks the JSON **syntax** and the **`.llmvfx` schema** (the same parser the generator uses) and reports the emitter / module / renderer counts. It is **not** the full 3-stage preflight and it is **not** a promise that the asset compiles |
| `Format JSON` | Rewrites the JSON in the editor using the current `Pretty Print` setting — indented when it is checked, condensed when it is not |
| `Generate Niagara` | Generates the Niagara System from the JSON definition |

The line under the buttons is the **target preview**: the package path the
`Generate Niagara` action would write to (`Target: /Game/VFX/Generated/<name>`),
`Target: (no JSON loaded)` while the editor is empty, and `Target: <reason>`
when the path cannot be resolved.

**Target rules** — the asset name comes from the definition's top-level
`"name"` field and the package path is `<Output Path>/<name>`:

- the output folder is normalized to `/Game/<folder>` (a leading slash is
  added, backslashes become slashes, a trailing slash is dropped) and it must
  live under `/Game`;
- the name must not contain `.` and the resulting path must be a valid long
  package name;
- when an asset of that name already exists, the panel asks **Yes / No** before
  overwriting it — it never overwrites silently.

**Right lower — LOG**

- One timestamped line per event. Errors are red, warnings are amber, plain
  messages use the normal foreground color.
- `Clear` empties the log.

**Bottom bar**

| Control | Meaning |
|---------|---------|
| `Output Path:` | The content folder the generated Niagara System is written to (default `/Game/VFX/Generated`) |
| `Pretty Print` | The layout used by `Load JSON`, `Format JSON` and `Export` |
| `Export Module Schema` | Writes the Niagara module schema to the plugin's schema folder (`Content/Schemas/NiagaraModuleSchema.llmvfxschema`) |

**Round trip**

1. `Load JSON` — the selected system's JSON lands in the editor.
2. Edit the JSON in the editor.
3. `Generate Niagara` — writes it to the target path. The same name in the same
   output folder overwrites the existing asset, after a **Yes / No**
   confirmation.
4. `Export` — writes the selected system to a `.llmvfx` file.
5. `Import .llmvfx` — reads that file back into the editor; nothing is
   generated.

There is **no** separate button that writes the editor's JSON back into an
existing asset: the edited JSON reaches an asset only through
`Generate Niagara` at the resolved target path.

**Panel import vs. Content Browser import**

- The panel's `Import .llmvfx` only reads the file into the editor — it
  generates nothing.
- The Content Browser entry `Import .llmvfx File` (right-click any asset)
  imports the file and **generates the Niagara System directly**.

**Presets are not part of the panel.** `sparkle`, `fire`, `smoke`, `liquid`
and `explosion` are applied with `vfx preset <assetPath> <presetName>` — see
the command reference above.

**No embedded viewport.** The panel does not render the effect and it never
starts Play In Editor on its own. To look at a generated effect at runtime,
use the optional `python vfx_preview` ability described below — that path is
independent of this panel.

### Content Browser

- **Content Browser → Niagara System context menu** — `Export to .llmvfx`,
  `Generate Schema`.
- **Content Browser → asset context menu** — `Import .llmvfx File`, which
  imports the file and generates the Niagara System directly.

The module schema written by `Generate Schema` or by the panel's
`Export Module Schema` is `Content/Schemas/NiagaraModuleSchema.llmvfxschema`;
the module registry is populated by reflective discovery over the Asset
Registry once it has finished scanning.

---

## Optional Integrations

### LLMEasyShell ability (optional)

When `LLMEasyShell` is installed, the plugin registers an ability named `vfx`
with the `LLMEasyShellSubsystem` (via reflection, so no LLMEasyShell header is
included) and attaches `ULLMVFXCommandHandler` as its command handler. Without
LLMEasyShell, the same command surface is callable from Blueprint through
`ULLMVFXCommandHandler::ExecuteWithResult(Command, ArgsJson, ResultJson)`.

### `vfx_preview` Python ability (optional)

Hosted in `Content/Python/LLMVFXAbilities/`, discovered by LLMEasyShell's
`python reload`. One instant PIE operation per call; the ability never waits on
the game thread:

```
python vfx_preview setup camera=VFXProbe_ControlCamera remove_sample=/Game/Features/VFX/Samples/NS_RichCapabilityProbe
python vfx_preview spawn asset=/Game/Features/VFX/Samples/NS_RichCapabilityProbe dist=460
python vfx_preview state
python vfx_preview destroy
```

`spawn` supports `param.<Name>=<type>:<value>` and `params_b64`; runtime
parameters are applied before activation. The session is tracked on the
`unreal` module, so repeated spawns replace the previous component without
temporary request files. No level or asset is saved, and the ability does not
seek, sleep, or take screenshots.

### Host-side preview tools (optional)

`Content/Python/LLMVFXAbilities/tools/` holds `capture_vfx_preview.py`,
`verify_vfx_preview.py` and `vfx_pixel_diff.py`. These run on the host, outside
the editor process, and own cross-frame waiting and asynchronous screenshots:

```
python Plugins/LLMVFX/Content/Python/LLMVFXAbilities/tools/capture_vfx_preview.py \
  --plan Plugins/LLMVFX/Examples/PreviewPlans/RichCapabilityProbe.json \
  --out-dir Screenshots/vfx-preview/rich-capability-probe \
  --results Temp/llmvfx-preview-example/results.json \
  --contact-sheet Screenshots/vfx-preview/rich-capability-probe/contact_sheet.png
python Plugins/LLMVFX/Content/Python/LLMVFXAbilities/tools/verify_vfx_preview.py \
  --plan Plugins/LLMVFX/Examples/PreviewPlans/RichCapabilityProbe.json \
  --results Temp/llmvfx-preview-example/results.json \
  --report Temp/llmvfx-preview-example/verify.json
```

Start PIE in the plan's level before capture; the host does not start or stop PIE
and does not switch levels. **Pillow** and **NumPy** are required only by the
pixel / contact-sheet tools. They are optional: the tools report a missing
package explicitly and **never install it**. A non-empty pixel diff is not a
substitute for looking at the PNG.

---

## How to Use

1. Install the plugin through the Epic Games Launcher / Fab. `Niagara` and
   `EditorScriptingUtilities` are enabled automatically.
2. Open the panel: `Window` → `LLM VFX`, or click `LLM VFX` on the Level
   Editor main toolbar. Both entry points open the same **LLM VFX Studio**
   Nomad panel.
3. Pick an asset: type in the search box to filter the Niagara Systems,
   single-click to select one, double-click to open it, and press `Refresh` to
   re-scan the project.
4. Round-trip a definition: `Load JSON` pulls the selected system into the
   JSON editor, `Export` writes it to a `.llmvfx` file, and `Import .llmvfx`
   reads a file back into the editor. `Sync to CB` only locates the asset in
   the Content Browser.
5. Edit and generate: edit the JSON, check it with `Validate JSON` (syntax +
   `.llmvfx` schema), tidy it with `Format JSON` (it follows `Pretty Print`),
   then press `Generate Niagara`. The target is `<Output Path>/<name>`;
   overwriting an existing asset asks **Yes / No** first. `Export Module
   Schema` refreshes the plugin's module schema.
6. Or use the Content Browser: right-click a Niagara System for
   `Export to .llmvfx` / `Generate Schema`, or right-click any asset for
   `Import .llmvfx File` — that entry generates the asset directly, unlike the
   panel's `Import .llmvfx`, which only reads the file in.
7. Or drive it from an agent: with LLMEasyShell installed, run
   `vfx generate /Game/VFX/Sparkle --from <file>.llmvfx` through the `vfx`
   ability. Without LLMEasyShell, call
   `ULLMVFXCommandHandler::ExecuteWithResult` from Blueprint.
8. Verify the result: `vfx inspect <assetPath> --doctor` for a health report,
   `vfx inspect <assetPath> --runtime` for the live state of a Play In Editor
   instance.

> The panel has no embedded viewport and does not start Play In Editor. For a
> runtime look at an effect, use the optional `python vfx_preview` ability.

---

## Testing

Automation tests live under `Source/LLMVFXEditor/Private/Tests/`. Two of them
encode the runtime invariants described above:

- `LLMVFX.Integration.Runtime.OneShotEmitterCompletes` — measures the real
  runtime state (emitter execution state and particle counts), not the
  component's "active" flag;
- `LLMVFX.Unit.Generator.NoParameterMapAssignmentWriter` — the structural
  invariant, runs without PIE.

Six more tests cover the panel and the toolbar: `LLMVFX.Editor.Panel.GuiAcceptance`,
`LLMVFX.Editor.Panel.SmokeGenerate`, `LLMVFX.Editor.Toolbar.Registration`, plus
`LLMVFX.Unit.Panel.OutputPathNormalization`,
`LLMVFX.Unit.Panel.TargetPathValid` and
`LLMVFX.Unit.Panel.TargetPathRejectsInvalidInput`.

**Validation boundary** — `Import .llmvfx` opens a modal OS file dialog that
automation cannot answer, so the "pick a file" step is not covered end to end:
the GUI test feeds the JSON in through the panel's `SetJsonInput()` instead,
which is the very call the Import button makes once a file has been picked.

A PowerShell runner and a Python orchestrator are provided in `Scripts/`
(`RunLLMVFXTests.ps1`, `llmvfx_test_orchestrator.py`, `coverage_analyzer.py`).

---

*LLM VFX v1.0.0 | YominUnreal*
