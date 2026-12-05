# PRISM Terminal Wiki

Welcome to the official documentation for **PRISM Terminal** — a native 3D beveled-glass terminal emulator written in **Rust & Vulkan (`wgpu 0.19`)** for Linux, Wayland, and Hyprland.

> **Current Release:** [`v0.4.0 — Personal Glass Profiles`](https://github.com/jarohull-ai/prism-term/releases/tag/v0.4.0)
> No Electron. No WebView. Just **~17 MB of native Rust** with real 45° beveled glass slabs, Fresnel reflections, and `alacritty_terminal` PTYs.

---

## Why PRISM Terminal?

Most terminals treat transparency as a flat `0.85` alpha rectangle. PRISM Terminal treats your workspace as a physical 3D glass desktop:

- **4 Views on Demand:** Orbit 3D (`F1`), Flip 3D (`F2`), Grid Mode (`F3`), and Focus Mode (`F4` / `Alt+Enter`).
- **2-Pass Vulkan Pipeline:** Idle panels cost **zero** Pass 1 GPU work thanks to PTY generation dirty-caching.
- **Personal Glass Profiles (`v0.4.0`):** 4 built-in presets, custom `~/.config/prism-term/themes/*.toml` inheritance, 16-color ANSI palettes (with full 24-bit Truecolor preserved), live Glass FX sliders (`Ctrl+,`), and accessibility modes (`reduced_motion`, `reduced_transparency`).
- **5-Language UI:** English, Polski, Deutsch, Español, and Français (`Ctrl+Shift+L` or `--lang`).
- **Native Multi-Touch & Mouse:** Inertial 3D swipe, 2-finger pinch Focus ↔ 3D, `Ctrl+Click` URLs, and TUI-safe right-drag rotation.

---

## Wiki Directory

| Page | What You'll Find |
| :--- | :--- |
| [[Installation]] | Prebuilt `v0.4.0` tarball + `SHA256SUMS.txt` check, Arch `PKGBUILD`, `./bin/install` (no `sudo`), runtime deps, and CLI flags |
| [[Hyprland-and-Omarchy]] | Verified rules for Omarchy Lua (`o.window`), Hyprland 0.55+ Lua (`hl.window_rule`), legacy `hyprland.conf`, and how compositor blur interacts with `window_opacity` |
| [[Themes-and-Glass-Profiles]] | Built-in presets (`omarchy-ice`, `obsidian-smoke`, `amber-hud`, `high-contrast`), `config.toml` & `themes/*.toml` schema, inheritance, and the `Ctrl+,` Settings Panel |
| [[Shortcuts-and-Multi-Touch]] | Complete reference for keyboard shortcuts, mouse actions (including TUI safety), and multi-touch gestures |
| [[Architecture]] | Technical deep-dive into the 2-pass `wgpu` Vulkan pipeline, 224-byte `GlassUniforms`, `alacritty_terminal` PTY tracking, `src/` module map, and Mesa Lavapipe CI testing |
| [[Troubleshooting-and-FAQ]] | Fixes for Vulkan drivers (RADV/NVIDIA/Lavapipe), fonts (`fc-list`), `wl-clipboard`, `AltGr` diacritics, bright wallpapers, and bug reporting |

---

## Quick Links

- **[PRISM Terminal `v0.4.0` Release](https://github.com/jarohull-ai/prism-term/releases/tag/v0.4.0)** — prebuilt `linux-x86_64` tarball, checksums, and demo video
- **[Main `README.md`](https://github.com/jarohull-ai/prism-term/blob/main/README.md)** — project overview, screenshots, and quick start
- **[`CHANGELOG.md`](https://github.com/jarohull-ai/prism-term/blob/main/CHANGELOG.md)** — full release history
