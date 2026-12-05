# Hyprland & Omarchy Integration

PRISM Terminal renders with `decorations = false` and a transparent Wayland `PreMultiplied` alpha surface so its 3D beveled-glass slabs float cleanly over your desktop blur.

---

## Window Rules

Choose the snippet matching your compositor configuration:

### 1. Omarchy (Lua — `~/.config/hypr/hyprland.lua`)

```lua
o.window("^prism-term$", {
  border_size = 0,
  no_shadow = true,
  no_blur = false,
})
```

### 2. Standard Hyprland 0.55+ (Lua — `~/.config/hypr/hyprland.lua`)

```lua
hl.window_rule({
  name = "prism-term-glass",
  match = { class = "^prism-term$" },
  border_size = 0,
  no_shadow = true,
  no_blur = false,
})
```

### 3. Legacy `hyprland.conf` (hyprlang — deprecated since Hyprland 0.55)

```ini
windowrule = match:class ^(prism-term)$, border_size 0, no_shadow on, no_blur off
```

After editing your rules, reload and verify there are no syntax or rule errors:

```bash
hyprctl reload
hyprctl configerrors
```

---

## Compositor Blur vs. PRISM `window_opacity` & `reduced_transparency`

It is important to separate what **Hyprland** controls from what **PRISM** controls:

| Layer | Controlled By | What It Does |
| :--- | :--- | :--- |
| **Desktop Blur** | Hyprland (`no_blur = false`) | Blurs the wallpaper and windows *behind* PRISM's transparent Wayland surface. |
| **`window_opacity`** (`0.35` – `1.00`, default `0.95`) | PRISM (`config.toml` / `[glass]`) | Scales PRISM's own `wgpu` `PreMultiplied` surface alpha output (how opaque the glass slabs themselves are), **not** Hyprland's compositor window opacity rule. |
| **`glass_density`** (`0.45` – `0.98`, default `0.78`) | PRISM (`config.toml` / `[glass]`) | Controls the internal slab material density inside the 3D shader. |
| **`reduced_transparency`** (`bool`) | PRISM (`config.toml` / `[glass]`) | Accessibility toggle that favors high-opacity, crisp surfaces with minimal background bleed-through — ideal over bright or busy wallpapers. |

---

## Live Omarchy Accent Sync

When using the default `omarchy-ice` preset (or any custom theme without overriding those fields), PRISM reads:

```text
~/.local/state/omarchy/current/theme/colors.toml
```

Specifically, it extracts the `accent = "#rrggbb"` value (falling back to `#4fc3ff` when unavailable) and tints:
- Active panel border & Fresnel rim glow
- Active tab indicator
- Cursor & glass accent highlights

Switching your Omarchy theme updates PRISM's accents live — no restart required.
