# Architecture

PRISM Terminal is built as a native **2-pass Vulkan (`wgpu 0.19`)** application in Rust (`winit 0.30`, `glyphon 0.5`, `alacritty_terminal 0.24`, `glam 0.28`).

```mermaid
flowchart LR
    PTY["PTY Engine<br/>(alacritty_terminal 0.24)"]
    Cache["Dirty-Cache Gate<br/>(atomic generation)"]
    P1["Pass 1: Offscreen 2D<br/>(glyphon 0.5 + ANSI cells)"]
    P2["Pass 2: 3D Glass Scene<br/>(bevel_glass.wgsl + Depth32Float)"]
    HUD["HUD & Settings Overlay<br/>(Ctrl+, / Context Menu)"]
    Surface["Wayland PreMultiplied<br/>(+ Hyprland Blur)"]

    PTY --> Cache
    Cache -->|"dirty"| P1
    P1 --> P2
    P2 --> HUD
    HUD --> Surface
```

---

## 1. PTY Engine & Workspace Tracking (`src/pty.rs`, `src/workspace.rs`)

- Spawns your real `$SHELL` inside `alacritty_terminal 0.24` with full 24-bit Truecolor, bracketed paste, TUI mouse tracking, and scrollback history.
- Tracks live working directories via `/proc/<pid>/cwd` and resolves Git branch names from `.git/HEAD` — including **Git worktrees and submodules** (`gitdir:` file indirection).
- Increments a lock-free atomic `generation()` counter whenever terminal output arrives, enabling Pass 1 to skip idle panels completely.

---

## 2. Pass 1: Offscreen 2D Panel Rendering (`src/panel_pass.rs`, `src/panel_cache.rs`)

- Each panel renders into its own offscreen **RGBA8** texture: tab bar, bell/activity dots, ANSI background/foreground cells, text selection, search highlights, GPU scrollbar, and `glyphon 0.5` text.
- **Dirty-cache gating:** If a panel's PTY `generation()`, scroll offset, selection, or theme hasn't changed, Pass 1 does **zero GPU work** and skips `session.snapshot()`.
- Unified `CellMetrics` guarantees exact alignment between Pass 1 text rendering, PTY grid dimensions, and UV-to-cell mouse hit-testing (`src/selection.rs`).

---

## 3. Pass 2: 3D Beveled Glass & HUD (`src/scene_pass.rs`, `src/mesh.rs`, `src/shaders/bevel_glass.wgsl`)

- **Geometry (`src/mesh.rs`):** Procedural watertight 45° chamfered/beveled glass slab mesh with per-vertex normals for front face, bevel edges, and back rim.
- **Shader (`bevel_glass.wgsl`):** Computes Fresnel grazing reflections, dual specular Blinn-Phong glints, active-panel rim glow, and glass density/opacity compositing.
- **Uniforms (`GlassUniforms`):** 224-byte (`16`-byte aligned) GPU uniform buffer carrying camera/model matrices, time, active/focus state, and all `v0.4.0` Glass FX parameters (`glass_density`, `window_opacity`, `fresnel_strength`, `glow_intensity`, `reflection_strength`, `border_brightness`, `reduced_transparency`).
- **Depth & Sorting:** Uses `Depth32Float` depth buffering and back-to-front sorting so translucent slabs composite cleanly, snapping the active panel dead-center to `0°` for razor-sharp text legibility.
- **Overlays (`src/hud.rs`, `src/settings_panel.rs`):** Bottom HUD pills, right-click context menu, `F12` help modal, and the `Ctrl+,` Glass Settings Panel are composited over the 3D scene.

---

## 4. Modular `src/` Layout

| Module | Responsibility |
| :--- | :--- |
| `src/main.rs` & `src/lib.rs` | Entry point, `winit 0.30` event loop, public library exports |
| `src/app_actions.rs` & `src/app_input.rs` | Command dispatch, keyboard/mouse/touch routing, clipboard & URL actions |
| `src/config.rs` | `PrismConfig` (`serde` + `toml`), CLI parser, clamping, atomic saves |
| `src/theme.rs` | `ThemeProfile`, 4 built-in presets, `ThemePatch` (`base` inheritance), Omarchy accent sync |
| `src/settings_panel.rs` | Interactive `Ctrl+,` Settings Panel UI, sliders, font discovery (`fc-list`), import/export |
| `src/layout.rs` | `Orbit3D`, `Flip3D`, `Grid`, and `Focus` camera & panel transforms |
| `src/picking.rs` | 3D ray/UV picking for panels, tabs, HUD pills, and context menus |
| `src/touch.rs` | Zero-GPU `TouchManager` state machine (tap, double-tap, swipe inertia, pinch) |
| `src/i18n.rs` | Zero-dependency 5-language localization (`en`, `pl`, `de`, `es`, `fr`) |

---

## 5. Automated GPU Testing (Mesa Lavapipe)

`tests/gpu_pipeline.rs` exercises the full 2-pass `wgpu` pipeline end-to-end: compiling both WGSL shaders, rendering offscreen + 3D beveled glass, and asserting non-zero output pixels. It prefers a hardware Vulkan GPU and automatically falls back to a software ICD such as **Mesa Lavapipe** (accurately classified via `wgpu::DeviceType`). Both GitHub CI and Release workflows install `mesa-vulkan-drivers` and run `tests/gpu_pipeline.rs` alongside `cargo test --lib --bins` before building release binaries.
