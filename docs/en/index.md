---
layout: home

hero:
  name: YominUnreal Plugins
  text: AI-powered Unreal Engine Development Tools
  tagline: Define your intent in JSON, let the plugin handle the rest
  actions:
    - theme: brand
      text: Get Started
      link: /en/llm-dynamic-ui/
    - theme: alt
      text: View on GitHub
      link: https://github.com/ituiyuio/Yomin-Fab-LLM-Unreal-Plugin

features:
  - icon: 🧱
    title: LLM White Box
    details: BSP level whiteboxing. 15 commands lay out real BSP geometry — rooms, walls, doorways, stairs, subtractive cuts — each returning JSON, plus a reproducible valley-and-castle sample level.
    link: /en/llm-white-box/
    linkText: Explore

  - icon: 🎨
    title: LLM Dynamic UI
    details: DSL-Driven UMG Widget Generation System. Generate complete UMG Widget Blueprints from JSON with layout, animations, and SDF visual effects.
    link: /en/llm-dynamic-ui/
    linkText: Explore

  - icon: 🎭
    title: LLM Material
    details: JSON-Driven Material Generation System. Create Material Blueprint assets from JSON definitions with full Substrate support and custom HLSL shader functions.
    link: /en/llm-material/
    linkText: Explore

  - icon: 🌲
    title: LLM StateTree
    details: JSON-driven StateTree Asset Generator. Generate StateTree Blueprint assets from JSON with schema auto-inference and live preview for AI behavior trees.
    link: /en/llm-statetree/
    linkText: Explore

  - icon: 🔊
    title: LLM MetaSound
    details: JSON-driven MetaSound Audio Asset Generator. Generate UMetaSoundSource and UMetaSoundPatch assets from JSON with auto-connected nodes.
    link: /en/llm-metasound/
    linkText: Explore

  - icon: 🎆
    title: LLM VFX
    details: JSON-driven Niagara System Generator. Build UNiagaraSystem assets from .llmvfx definitions, with a 3-stage preflight, auto-fix, and a compile-and-save gate that refuses to persist a desynchronized asset.
    link: /en/llm-vfx/
    linkText: Explore
---

<section class="shell-section">
  <h2 class="shell-section-title">LLM Easy Shell</h2>
  <p class="shell-section-tagline">Drive the Unreal Editor from any LLM agent — full read/write or read-only safe subset.</p>
  <div class="shell-grid">
    <a class="shell-card" href="/en/llm-easy-shell/">
      <div class="shell-card-icon">💻</div>
      <h3 class="shell-card-title">LLM Easy Shell</h3>
      <p class="shell-card-desc">TCP shell interface for driving the Unreal Editor from any external client. 35+ editor commands, 25+ Python abilities, ports 15151–15200.</p>
      <span class="shell-card-link">Explore →</span>
    </a>
    <a class="shell-card" href="/en/llm-easy-shell-lite/">
      <div class="shell-card-icon">🔍</div>
      <h3 class="shell-card-title">LLM Easy Shell Lite</h3>
      <p class="shell-card-desc">Read-only TCP bridge between any LLM agent and the Unreal Editor. 9 commands, ports 15201–15250, 2 engine plugin deps, free.</p>
      <span class="shell-card-link">Explore →</span>
    </a>
  </div>
</section>

<div style="text-align: center; padding: 2rem 0; color: #888;">
All plugins share the same paradigm: <strong>define your intent in JSON</strong>, and let the plugin handle the rest.
</div>

<LatestNews :count="3" />
