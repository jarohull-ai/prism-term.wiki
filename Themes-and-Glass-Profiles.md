# Themes & Personal Glass Profiles (`v0.4.0`)

PRISM Terminal `v0.4.0` introduces **Personal Glass Profiles**: a full `serde`/`toml` theme engine with 4 built-in presets, partial TOML inheritance, a live Glass Settings Panel (`Ctrl+,`), and accessibility controls.

---

## 4 Built-In Presets

Cycle presets live with `Ctrl+Shift+P` or pass `--theme <name>` on the CLI:

| Slug | Display Name | Character |
| :--- | :--- | :--- |
| `omarchy-ice` | **Omarchy Ice** *(default)* | Deep-navy ASTRA glass (`#08101c`) synced live to Omarchy's active accent (fallback `#4fc3ff`). |
| `obsidian-smoke` | **Obsidian Smoke** | Deeper dark obsidian glass (`#090b10`) with silver-cyan `#9be7ff` rim highlights and higher density (`0.86`). |
| `amber-hud` | **Amber HUD** | Tactical warm amber glass (`#140e08`) with phosphor `#ffbb66` / `#ff9f43` accents and stronger edge glow (`1.15`). |
| `high-contrast` | **High Contrast** | Accessibility dark preset (`#000000` background, `#ffffff` foreground, `#ffe600` cursor) with `reduced_transparency = true` and `window_opacity = 1.0`. |

---

## Global Config: `~/.config/prism-term/config.toml`

`config.toml` is backward-compatible with `v0.3.x` files, saved atomically (temp write + rename), and clamps out-of-range or `NaN` values to safe bounds:

```toml
active_theme = "omarchy-ice"           # Built-in slug or ~/.config/prism-term/themes/<name>.toml
language = "en"                        # Optional: en, pl, de, es, fr
# font_family = "JetBrains Mono"       # Optional: system monospace fallback when omitted
font_size = 15.0                       # Clamped to 8.0 – 72.0 px
line_height = 1.33                     # Clamped to 1.0 – 2.2
glass_density = 0.78                   # Clamped to 0.45 – 0.98
window_opacity = 0.95                  # Clamped to 0.35 – 1.00 (wgpu surface alpha)
default_view = "Orbit3D"               # Orbit3D, Flip3D, Grid, Focus
startup_panels = 3                     # Clamped to 1 – 16
auto_panel_on_project_change = false   # Spawn a new panel when entering a new Git repo
reduced_motion = false                 # Minimize non-essential carousel/camera motion
reduced_transparency = false           # Favor high-opacity readable surfaces
```

---

## Custom Themes: `~/.config/prism-term/themes/*.toml`

Custom profiles live in `~/.config/prism-term/themes/<name>.toml`. You do **not** need to repeat every color — set `base = "<preset>"` and override only what you want.

### Bundled Sample Themes

The repository ships ready-to-use sample profiles in [`themes/`](https://github.com/jarohull-ai/prism-term/tree/main/themes):

| File | Profile | Vibe |
| :--- | :--- | :--- |
| `themes/dracula.toml` | **Dracula Glass** | Purple-tinted neon on deep charcoal |
| `themes/nord.toml` | **Nord Frost** | Cool arctic blues with a soft glass sheen |
| `themes/catppuccin-mocha.toml` | **Catppuccin Mocha** | Warm pastel mocha with muted accents |

Copy them into your config directory:

```bash
mkdir -p ~/.config/prism-term/themes
cp themes/*.toml ~/.config/prism-term/themes/
```

### Minimal Override Example (`~/.config/prism-term/themes/ice-dense.toml`)

```toml
name = "ice-dense"
display_name = "Ice Dense"
base = "omarchy-ice"
mode = "dark"

[ui]
glass_accent = "#00e5ff"
active_panel_border = "#00e5ff"

[glass]
glass_density = 0.88
window_opacity = 0.96
fresnel_strength = 1.25
glow_intensity = 1.10
```

Launch directly with `prism-term --theme ice-dense` or select it in the Settings Panel (`Ctrl+,`).

### Full Theme Schema Reference

- **Top-level:** `name`, `display_name`, `base` (optional preset slug), `mode` (`"dark"` or `"light"`).
- **`[ui]`** (all `#rrggbb` hex strings): `foreground`, `background`, `cursor`, `selection`, `link`, `active_tab`, `active_panel_border`, `inactive_panel_border`, `glass_accent`.
- **`[ansi]`** (all `#rrggbb` hex strings): `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, `bright_black`, `bright_red`, `bright_green`, `bright_yellow`, `bright_blue`, `bright_magenta`, `bright_cyan`, `bright_white`.
  > **Note:** Customizing the 16-color ANSI palette **never** breaks 24-bit Truecolor (`SGR 38;2;r;g;b` / `48;2;r;g;b`) output in tools like `bat`, `delta`, `lsd`, or `nvim`.
- **`[glass]`** (with automatic clamping):
  - `glass_density`: `0.45` – `0.98`
  - `window_opacity`: `0.35` – `1.00`
  - `fresnel_strength`: `0.0` – `2.0`
  - `glow_intensity`: `0.0` – `2.0`
  - `reflection_strength`: `0.0` – `2.0`
  - `border_brightness`: `0.0` – `2.0`
  - `reduced_motion`: `true` / `false`
  - `reduced_transparency`: `true` / `false`

---

## Using the Glass Settings Panel (`Ctrl+,`)

Press **`Ctrl+,`** (or click the Settings pill in the bottom HUD) to open the live 3D glass Settings Panel, localized in all 5 languages (`en`, `pl`, `de`, `es`, `fr`):

- **Live Sliders & Pickers:** Adjust font family (discovered via `fc-list`), font size, line height, glass density, window opacity, Fresnel strength, glow intensity, reflection strength, border brightness, and accessibility toggles in real time.
- **Preset Cycling (`Ctrl+Shift+P`):** Step through presets without opening the panel.
- **Profile Actions:**
  - **Save Custom:** Saves your current tweaks as a custom profile in `~/.config/prism-term/themes/`.
  - **Export:** Exports the active profile to a shareable TOML file.
  - **Import:** Imports a `.toml` profile into your themes directory.
  - **Reset:** Restores the current preset's default values.
