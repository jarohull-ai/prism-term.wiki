# Installation & CLI

PRISM Terminal targets **Linux on Wayland** with a Vulkan-capable GPU. Choose whichever installation path fits your setup.

---

## Runtime Requirements

- **Display Server:** Wayland compositor (tested primarily on Hyprland / Omarchy)
- **GPU / Vulkan:** Vulkan-capable driver (`mesa` RADV for AMD, `vulkan-intel` ANV for Intel, proprietary NVIDIA Vulkan driver, or Mesa Lavapipe software fallback) + `vulkan-icd-loader`
- **Clipboard (`wl-clipboard`):** `wl-copy` and `wl-paste` for Wayland clipboard & primary selection (`MMB` / `Ctrl+Shift+C/V`)
- **URL Opener (`xdg-utils`):** `xdg-open` for `Ctrl+Click` links
- **Build-only:** Rust `stable` toolchain (`cargo`) if compiling from source

---

## 1. Prebuilt Linux `x86_64` Tarball (Fastest)

Download `prism-term-v0.4.0-linux-x86_64.tar.gz` and `SHA256SUMS.txt` from the [v0.4.0 Release](https://github.com/jarohull-ai/prism-term/releases/tag/v0.4.0), verify the checksum, and run:

```bash
sha256sum -c SHA256SUMS.txt
tar xzf prism-term-v0.4.0-linux-x86_64.tar.gz
cd prism-term-v0.4.0-linux-x86_64
./prism-term
```

> You can move `./prism-term` anywhere on your `$PATH` (e.g., `~/.local/bin/prism-term`).

---

## 2. Arch Linux (`packaging/PKGBUILD`)

The repository ships a `PKGBUILD` pinned to the tagged `v0.4.0` source tarball. It installs `/usr/bin/prism-term`, the desktop entry, SVG icon, and MIT license system-wide:

```bash
git clone https://github.com/jarohull-ai/prism-term.git
cd prism-term/packaging
makepkg -si
```

---

## 3. Build from Source (`./bin/install`)

No `sudo` required. `./bin/install` builds a fresh `--release` binary and installs it to `~/.local/bin` along with the desktop launcher and icon:

```bash
git clone https://github.com/jarohull-ai/prism-term.git
cd prism-term

# Builds target/release/prism-term and installs to ~/.local/bin (no sudo)
./bin/install
```

`./bin/install` always runs `cargo build --release` first so a `git pull` never leaves a stale binary on your `$PATH`. Pass `--no-build` only if you intentionally want to install an existing `target/release/prism-term`.

To build and run directly without installing:

```bash
cargo build --release
./bin/run
```

---

## CLI Flags

| Flag | Example | Description |
| :--- | :--- | :--- |
| `--single` | `prism-term --single` | Start with `1` panel instead of `startup_panels` (default `3`) |
| `--cwd <path>` | `prism-term --cwd ~/Work` | Start initial panels in the specified directory (supports `--cwd=<path>`) |
| `--lang <code>` | `prism-term --lang pl` | Override UI language (`en`, `pl`, `de`, `es`, `fr`; supports `--lang=<code>`) |
| `--theme <name>` | `prism-term --theme obsidian-smoke` | Launch with a built-in preset or custom theme stem (supports `--theme=<name>`) |

Next: [[Hyprland-and-Omarchy]] to enable native desktop blur behind the glass.
