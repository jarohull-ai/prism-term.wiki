# Troubleshooting & FAQ

### 1. PRISM fails to start or cannot find a Vulkan adapter
- **Check your Vulkan ICD:** Run `vulkaninfo --summary` (from `vulkan-tools`).
  - **AMD:** Ensure `vulkan-radeon` (Mesa RADV) is installed.
  - **Intel:** Ensure `vulkan-intel` (ANV) is installed.
  - **NVIDIA:** Ensure the proprietary `nvidia-utils` Vulkan ICD is installed and active.
  - **Headless / VM / Software fallback:** Install `mesa-vulkan-drivers` / `vulkan-mesa-layers` (Lavapipe).
- Verify `vulkan-icd-loader` is present.

---

### 2. Missing or unexpected monospace font in the Settings Panel (`Ctrl+,`)
- PRISM discovers monospace fonts by running:
  ```bash
  fc-list :spacing=100 family
  ```
- If your preferred font doesn't appear, check that `fontconfig` sees it (`fc-list :spacing=100 family | grep -i <font>`).
- If you use a custom Fontconfig setup, ensure `FONTCONFIG_FILE` is exported in your session environment, or set `font_family = "Your Font Name"` directly in `~/.config/prism-term/config.toml` (when omitted, PRISM falls back to the system monospace font).

---

### 3. Copy/paste (`Ctrl+Shift+C/V` or Middle-Click) does nothing
- Install **`wl-clipboard`** so `wl-copy` and `wl-paste` are available on your `$PATH`.
- Quick check:
  ```bash
  which wl-copy wl-paste
  ```
- Note: PRISM uses Bracketed Paste for `Ctrl+Shift+V` and Wayland primary selection for Middle-Click (`MMB`).

---

### 4. `AltGr` diacritics (`ą ć ę ł ń ó ś ź ż`, `ä ö ü ß`, `é è ç ñ`)
- PRISM `v0.3.0+` forwards `AltGr` UTF-8 text directly to the PTY without injecting spurious `ESC` prefixes.
- If a key combination isn't producing the expected character, check your Wayland/Hyprland `kb_layout` and `kb_options` (e.g., `lv3:ralt_switch`) in your Hyprland input config.

---

### 5. Text is hard to read over a bright or busy wallpaper
You have three instant ways to boost contrast without changing your wallpaper:
1. **Switch to High Contrast (`Ctrl+Shift+P`):** Cycles to `high-contrast` (`#000000` background, `#ffffff` foreground, `window_opacity = 1.0`, `reduced_transparency = true`).
2. **Enable `reduced_transparency`:** Toggle it in the Settings Panel (`Ctrl+,`) or set `reduced_transparency = true` in `~/.config/prism-term/config.toml`.
3. **Increase Glass Density / Opacity:** Use `Ctrl+Shift+]` to raise `glass_density` (up to `0.98`) or raise `window_opacity` (up to `1.00`) in `Ctrl+,`.

---

### 6. Hyprland shows a border, shadow, or no blur around PRISM
- Make sure your window rule uses **current** Hyprland syntax (see [[Hyprland-and-Omarchy]]) — legacy v2 rules are unsupported in Hyprland 0.55+.
- Run `hyprctl reload && hyprctl configerrors` to confirm Hyprland accepted the rule without errors.

---

### 7. How do I report a bug?
Please open an issue at **[jarohull-ai/prism-term/issues](https://github.com/jarohull-ai/prism-term/issues)** and include:
- `prism-term` version / commit (`v0.4.0` or `git rev-parse --short HEAD`)
- Compositor & distro (e.g., Hyprland 0.55 on Arch / Omarchy)
- GPU & Vulkan driver (`vulkaninfo --summary | head -n 20`)
- Steps to reproduce and any stderr output
