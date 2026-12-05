# Shortcuts & Multi-Touch

PRISM Terminal supports keyboard shortcuts, mouse interactions (with TUI protection), and a full native Wayland multi-touch state machine.

---

## Keyboard Shortcuts

### View Modes

| Keys | Action |
| :--- | :--- |
| `F1` / `Alt+1` | Orbit 3D carousel |
| `F2` / `Alt+2` | Flip 3D depth stack |
| `F3` / `Alt+3` | Grid mode |
| `F4` / `Alt+Enter` | Toggle Focus mode (fullscreen active panel, ~95% viewport with dynamic PTY resize) |

### Panels & Tabs

| Keys | Action |
| :--- | :--- |
| `Alt+←` / `Alt+→` | Switch to previous / next panel |
| `Ctrl+Shift+N` | New panel (inherits active panel's CWD) |
| `Ctrl+Shift+T` | New tab in active panel |
| `Ctrl+Shift+W` | Close active tab (or panel if last tab) |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab in active panel |
| `Ctrl+Shift+A` | Toggle auto-panel on Git repo change |
| `Ctrl+Shift+Q` | Quit cleanly |

### Text, Search & Scrollback

| Keys | Action |
| :--- | :--- |
| `Ctrl+Shift+C` | Copy selection to Wayland clipboard (`wl-copy`) |
| `Ctrl+Shift+V` | Bracketed Paste from Wayland clipboard (`wl-paste`) |
| `Ctrl+Shift+F` | Open scrollback search (`Enter` next, `Shift+Enter` previous, `Esc` close) |
| `Shift+PgUp` / `Shift+PgDn` | Scroll terminal history up / down |
| `Shift+Home` / `Shift+End` | Jump to top / bottom of scrollback |

### Appearance, Themes & Help

| Keys | Action |
| :--- | :--- |
| `Ctrl+,` | Toggle glass Settings Panel |
| `Ctrl+Shift+P` | Cycle glass theme preset (`omarchy-ice` → `obsidian-smoke` → `amber-hud` → `high-contrast`) |
| `Ctrl+Shift+L` | Cycle UI language (`EN → PL → DE → ES → FR`) |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Font zoom in / out / reset (auto-resizes PTY grid) |
| `Ctrl+Shift+[` / `Ctrl+Shift+]` | Glass density down / up |
| `F12` / `Ctrl+Shift+H` | Toggle shortcuts help overlay |

---

## Mouse Interactions

| Input | Action | Notes |
| :--- | :--- | :--- |
| **LMB drag** | Select text in active panel | Uses unified `CellMetrics` UV-to-cell hit-testing |
| **LMB double-click** | Select word / URL *(terminal)* · Toggle Focus *(tab bar)* | — |
| **LMB triple-click** | Select entire line | — |
| **RMB short click** (`< 6 px` movement) | Open glass context menu | Copy, Paste, Search, New Tab/Panel, Focus, Close |
| **RMB drag** (`>= 6 px` movement) | Rotate 3D carousel | **TUI-safe:** when `mouse_tracking` is active (e.g., `vim`, `htop`), mouse events pass through instead of hijacking your TUI |
| **MMB click** | Paste Wayland primary selection | Uses `wl-paste --primary` |
| **Mouse wheel** | Scroll terminal history | — |
| **`Alt` + Mouse wheel** | Cycle panels | — |
| **`Ctrl+Click`** | Open URL under cursor | Launches via `xdg-open` |
| **File Drag & Drop** | Insert shell-quoted file path into active PTY | Safe quoting for spaces and special characters |

---

## Multi-Touch Gestures

PRISM implements a dedicated `WindowEvent::Touch` state machine (`src/touch.rs`) with axis locking (`> 12 px` threshold) and velocity inertia:

| Gesture | Action |
| :--- | :--- |
| **1-finger tap** | Select panel / tab / HUD button / Settings control |
| **1-finger double-tap** (on tab bar) | Toggle Focus mode |
| **1-finger horizontal swipe** | Spin Orbit 3D carousel with smooth release inertia |
| **1-finger vertical swipe** | Scroll terminal history |
| **2-finger pinch out** | Enter Focus mode |
| **2-finger pinch in** | Return from Focus mode to 3D view |
