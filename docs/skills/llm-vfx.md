---
outline: [2, 3]
---

# LLM VFX

Niagara VFX skill for LLM agents. Teaches the agent the **`.llmvfx` DSL** — the
JSON dialect the LLM VFX plugin compiles into a real `UNiagaraSystem` — together
with the **9 `vfx ...` commands**, the **compile-and-save gate**, and the Niagara
pitfalls that yield a system which compiles clean but never finishes, never
changes colour, or renders as invisible white dots.

> **Skill file:** [`skills/llm-vfx/SKILL.md`](https://github.com/ituiyuio/Yomin-Fab-LLM-Unreal-Plugin/blob/main/skills/llm-vfx/SKILL.md)
> · **Sub-skill:** [`skills/llm-vfx/llmvfx-parser-debug/SKILL.md`](https://github.com/ituiyuio/Yomin-Fab-LLM-Unreal-Plugin/blob/main/skills/llm-vfx/llmvfx-parser-debug/SKILL.md) — the v2 → v3 symptom table for `.llmvfx` parse failures
> · **References:** [`skills/llm-vfx/references/`](https://github.com/ituiyuio/Yomin-Fab-LLM-Unreal-Plugin/tree/main/skills/llm-vfx/references) — 37 post-mortem notes, greppable by filename

---

## When the Agent Loads It

The agent loads this skill when the user asks to:

- Author or edit a `.llmvfx` definition — fire, smoke, explosion, magic, weather
- Turn a described effect into JSON that the plugin can compile
- Understand Niagara modules, particle attributes, and renderer types
- Fix a `.llmvfx` that fails to parse, or a Niagara System that compiles but
  behaves wrong (white particles, immortal particles, invisible ribbon)

**Triggers:** `.llmvfx`, Niagara, VFX, particle effect, emitter, CustomHLSL,
`SpawnRate`, `SpawnBurst`, ribbon, sprite / mesh renderer, `vfx generate`,
`vfx inspect`.

**Does NOT trigger** for: material / UMG / StateTree / MetaSound / BSP work —
those have their own skills.

---

## Prerequisites

| Requirement | Notes |
|-------------|-------|
| UE 5.5 – 5.8 | Engine version (all four compile clean) |
| **LLM VFX plugin** | The `.llmvfx` compiler. The engine plugins `Niagara` and `EditorScriptingUtilities` are enabled automatically by the plugin descriptor. |
| **LLM Easy Shell** *(optional)* | Registers the `vfx` ability so an agent can drive `vfx generate` / `inspect` / `compile` from the CLI. Without it the plugin still builds and runs, and the same command surface stays reachable from Blueprint through `ULLMVFXCommandHandler::ExecuteWithResult`. |
| **Editor must be running** | Shell commands RPC to a live editor process |

---

## The `.llmvfx` DSL

A `.llmvfx` file is UTF-8 JSON. Top level:

```json
{
  "$schema": "https://example.com/schemas/llmvfxschema-v1.json",
  "name": "EffectName",
  "version": "1.0",
  "description": "Effect description",
  "userParameters": [ ... ],
  "emitters": [ ... ]
}
```

**User parameters** must carry the `User.` prefix — that prefix is what puts them
on the asset's Exposed Parameters, not just in the graph:

```json
"userParameters": [
  { "name": "User.SpawnRate", "type": "Float",   "default": 100.0 },
  { "name": "User.Color",     "type": "Vector4", "default": [1.0, 0.5, 0.0, 1.0] }
]
```

Types are `Float`, `Int`, `Bool`, `Vector2`, `Vector3`, `Vector4`, `Color`.
**`Vector4` and `Color` are not interchangeable** — `Vector4` compiles to
`FVector4f` (pin text `X=.. Y=.. Z=.. W=..`), `Color` to `FLinearColor`
(pin text `R=.. G=.. B=.. A=..`). Getting this wrong does **not** raise an error:
the value is silently dropped and the shader receives `float4(0,0,0,0)`.

**Emitter** — stage-classified module lists are the canonical shape:

```json
{
  "name": "EmitterName",
  "enabled": true,
  "particleAttributes": { ... },
  "spawnModules":      [ ... ],
  "updateModules":     [ ... ],
  "simulationModules": [ ... ],
  "emitterUpdateModules": [ ... ],
  "renderers": [ ... ]
}
```

`simulationModules` is a convenience shortcut — the parser routes each module to
the right stage from registry metadata. `emitterUpdateModules` holds emitter-level
update modules, as opposed to particle-level `updateModules`.

**Particle attributes** (the ones that come up most): `Particles.Lifetime`,
`Particles.SpriteSize`, `Particles.Color`, `Particles.Velocity`, `Particles.Mass`,
`Particles.Position`, `Particles.NormalizedAge`, `Particles.UniqueID`.

**Modules** the skill documents in detail: `SpawnRate`, `SpawnBurst_Instantaneous`
(the canonical UE 5.7+ name; the bare `SpawnBurst` alias still maps to the same
module), `GravityForce`, `AddVelocity`, and `CustomHLSL`.

**Renderers**: `NiagaraSpriteRenderer`, `NiagaraMeshRenderer`,
`NiagaraRibbonRenderer`. A ribbon emitter still spawns a stream of particles —
compute the path from `Particles.UniqueID` and write `Particles.RibbonLinkOrder`
and `Particles.RibbonWidth` in `CustomHLSL`.

---

## The 9 Commands

All nine are dispatched by `ULLMVFXCommandHandler` and return
`{"success": bool, "output": string, "error": string}`.

| Subcommand | What it does |
|------------|--------------|
| `generate` | Compile a `.llmvfx` into a `UNiagaraSystem`. `vfx generate [assetPath] --from <file.llmvfx>` |
| `inspect` | Report structure — `--emitters`, `--modules`, `--renderers`, `--params`, `--deep`, `--doctor`, `--runtime` |
| `export` | Export an existing Niagara System back to `.llmvfx` JSON |
| `param` | Set a `User.` parameter (`float` / `int` / `bool` / `vec2` / `vec3` / `vec4`) |
| `get` | Read a `User.` parameter's current value |
| `list-params` | List every `User.` parameter with name, type, and value |
| `compile` | Force a recompile of an asset (`RequestCompile(true)`) |
| `coverage` | Report module coverage — `totalRegistered`, `byCategory`, `missing`, `unused`, `fallbackOnly` |
| `preset` | Apply a named preset: `sparkle`, `fire`, `smoke`, `liquid`, `explosion` |

`vfx help` prints the command list, `vfx help --schema` adds a module schema
summary, `vfx help <ModuleName>` prints one Niagara module's inputs, outputs and
script path.

Through LLM Easy Shell (optional):

```bash
LITE=skills/llm-easy-shell/llm-shell/llm-shell

$LITE -q -j -c "vfx generate /Game/VFX/Sparkle --from D:/path/SimpleSparkle.llmvfx"
$LITE -q -j -c "vfx inspect /Game/VFX/Sparkle --doctor"
$LITE -q -j -c "vfx list-params /Game/VFX/Sparkle"
```

---

## The GUI — LLM VFX Studio

The plugin's editor GUI is a Slate panel titled **LLM VFX Studio**. It registers
as a Nomad tab, so it can be docked anywhere in the editor layout. **Two entry
points open the same tab:**

- **`Window` → `LLM VFX`** in the Level Editor main menu.
- **The `LLM VFX` button on the Level Editor main toolbar.**

The menu entry, the tab, and the toolbar button are all called *LLM VFX*; the
panel's own title bar reads *LLM VFX Studio*.

| Region | Controls |
|--------|----------|
| Top bar | Asset count (`{n} of {total} Niagara Systems`) and the last operation's status (`Ready`, `Loaded`, `Valid`, `Invalid`, `Failed`, `Generated`) — green on success, red on failure |
| Left — **NIAGARA SYSTEMS** | Search box (filters by asset name, package path, or object path), single-click selects, double-click opens the asset editor, `Refresh` re-reads the Asset Registry |
| Left buttons | `Open` · `Load JSON` (serialise the selected system into the JSON editor) · `Export` (write the system out as a `.llmvfx` file) · `Sync to CB` (**reveals** the asset in the Content Browser — it does **not** write JSON back into the asset) |
| Right — **JSON DEFINITION** | `Import .llmvfx` (reads the file into the editor — **generates nothing**) · `Validate JSON` (syntax + `.llmvfx` schema, reporting emitter / module / renderer counts) · `Format JSON` (rewrites per the `Pretty Print` setting) · `Generate Niagara` (writes the system) |
| Right, below the buttons | Target preview — the package path `Generate Niagara` would write to, e.g. `Target: /Game/VFX/Generated/<name>` |
| Bottom right — **LOG** | One timestamped line per event, colour-graded (errors red, warnings amber), with a `Clear` button |
| Bottom bar | `Output Path:` (default `/Game/VFX/Generated`) · `Pretty Print` · `Export Module Schema` (writes `Content/Schemas/NiagaraModuleSchema.llmvfxschema`) |

Overwriting an existing asset of the same name always raises a **Yes / No**
confirmation first — the panel never overwrites silently.

**The panel has no embedded viewport** and does not start Play In Editor. To see
an effect at runtime, use the optional `python vfx_preview` ability below — that
path is independent of the panel.

The Content Browser has its own entries: right-click any asset →
`Import .llmvfx File` (imports **and generates**), right-click a Niagara System →
`Export to .llmvfx` and `Generate Schema`.

---

## Optional: LLM Easy Shell

**LLMEasyShell is optional.** When it is installed, the plugin registers a `vfx`
ability by reflection (so it never has to include LLMEasyShell headers) and
binds `ULLMVFXCommandHandler` as its command handler. When it is not installed,
the plugin still compiles and runs, and the same `vfx` command surface remains
reachable from Blueprint via
`ULLMVFXCommandHandler::ExecuteWithResult(Command, ArgsJson, ResultJson)`.

The plugin also ships a `vfx_preview` Python ability
(`Content/Python/LLMVFXAbilities/abilities/vfx_preview.py`), discovered by
LLMEasyShell's `python reload`. Each call performs one instantaneous PIE action
and never blocks the game thread:

```bash
python vfx_preview setup camera=VFXProbe_ControlCamera
python vfx_preview spawn asset=/Game/Features/VFX/Samples/NS_RichCapabilityProbe dist=460
python vfx_preview state
python vfx_preview destroy
```

`spawn` accepts `param.<Name>=<type>:<value>` and `params_b64`; runtime
parameters are applied before activation. The session is stored on the `unreal`
module, so a repeated spawn replaces the previous component. It saves no level
and no asset, and it does not seek, sleep, or screenshot.

---

## Niagara Pitfalls (measured, not assumed)

| Pitfall | Rule |
|---------|------|
| **`Engine.` prefix is mandatory** | In UE 5.8 a bare `Engine.DeltaTime` / `Engine.Time` is undeclared (`NiagaraEmitterInstance.ush`). Always write the `Engine.` prefix. |
| **No particle writes inside a branch** | A whole `Particles.Color = ...` (or a component write) inside a dynamic `if`/`else` fails with `branch_flatten_temp has no valid offset` / `Component selction_result ... has no valid offset`. Express branch semantics as branch-free `step` / `lerp` arithmetic. Writing `Particles.Position.x = ...` *outside* a branch is fine. |
| **`Vector4` ≠ `Color`** | Wrong type is silently dropped, not rejected — the shader sees `float4(0,0,0,0)` (black / fully transparent). `Vector4` → `.x/.y/.z/.w`, `Color` → `.r/.g/.b/.a`. |
| **`Particles.Color` is a LinearColor in Niagara** | Use `.r/.g/.b/.a` on it. A `userParameters` entry declared as `Vector4` is an `FVector4f` — use `.x/.y/.z/.w` there. Same shader, two different types. |
| **`User.*` inside `CustomHLSL` is a compile-time constant by default** | The placeholder is restored to the bare name, so Niagara treats it as a signature input. Opt in per module with `"properties": { "RuntimeUserParams": true }` to keep the full `User.X` name, which the parameter-map resolver then makes runtime-overridable. |
| **Only `WarmupTime` of `systemProperties` is wired** | `Loop`, `Duration` and `MaxInstances` emit `LogLLMVFXEditor: Warning` and are skipped. Use the per-emitter `EmitterState` module's `LoopBehavior` / `LoopDuration` for the first two, and the system's `UNiagaraEffectType` scalability setting for `MaxInstances`. |
| **`--no-compile` means "graph only"** | It builds the graph, compiles nothing, and writes nothing to disk. To persist: `vfx compile <asset>`, wait for the compile to finish, then `save <asset>`. |
| **`vfx generate` does not bind the component** | `actor.NiagaraComponent.Asset` stays `null`. If PIE shows nothing, set it — e.g. `set /Actor/{name}/NiagaraComponent0/Asset /Game/Features/VFX/{name}.{name}`. |
| **`DefaultSpriteMaterial` is a diagnostic probe only** | A production effect needs a real material matching the shape, with the corresponding Niagara usage enabled in the editor. An explicit but wrong material path must be fixed — never accept the silent fallback to the default dot. |
| **Curves use normalised age, not per-frame `*=`** | `Particles.SpriteSize = BaseSize * (1.0 - age)` is frame-rate independent. A per-frame multiply is not, and collapses unpredictably. |
| **Absolute world motion must be anchored** | Write `Particles.Position = Engine.Owner.Position;` first, then `Particles.Position += LocalOffset;`. Writing a fixed Position every frame drags the effect back to the world origin. |
| **`smoothstep` is not available in the Vector VM** | It fails with `VM does not have a valid operation`. Compute `float t = saturate((x - a) / (b - a));` and, if a Hermite curve is needed, `t * t * (3.0 - 2.0 * t)`. |
| **`Particles.SpriteRotation`, not `Particles.Rotation`** | UE 5.8 only exposes the former for sprite rotation. |
| **A compiled system can still be wrong** | Colour and transparency errors are runtime attribute overwrites (an `Update`-chain `Color` module rewriting `Particles.Color` to white) — zero compile-time errors, and `--doctor` still reports healthy. Only a real PIE frame (or reading `Particles.Color` frame by frame) proves the colour. |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Preflight: N error(s) found, generation aborted` | Stage 1 rejected the definition — nothing was written. Fix the reported definition errors first. |
| `Save gate: Defer` | The compiled VM did not match the graph, so the asset was **not** saved. Run `vfx compile <asset>`, wait for it to finish, then `save <asset>`. |
| `LLMVFX_TARGET_COMPILING` | The target asset still has an outstanding Niagara compile. The command fails fast without waiting, cancelling, or touching the old asset — retry the same command once it settles. |
| `'NormalizedAge' undeclared` / `'Time' undeclared` | A `CustomHLSL` module sits in `spawnModules` but uses time-varying variables. Move it to `updateModules`, or load the `llmvfx-parser-debug` sub-skill. |
| `branch_flatten_temp has no valid offset` | A particle attribute is written inside a dynamic branch. Rewrite it branch-free. |
| `error="Unknown command: vfx"` after a Live Coding reload | Live Coding does not re-register the ability info JSON. Restart the editor (`llm-shell --restart`). |
| Particles are all white | A `Color` module sits after the module that recolours them, or an implicit `Update/Color/Color` node is still in the asset. Re-generate from the fixed pipeline — recompiling alone will not remove it. |
| Particles never die | The lifetime never reached the VM as a finite number. Module properties must land in the module's own Niagara RIP inputs (`Constants.<Emitter>.<Module>.<Pin>`); the old ParameterMap → `SetVariables` assignment path is no longer generated. |
| `vfx inspect --doctor` is green but the effect looks wrong | Expected — `--doctor` reads the graph, not the runtime. Colour and alpha are runtime-only facts. |

---

*LLM VFX v1.0.0 | YominUnreal*
