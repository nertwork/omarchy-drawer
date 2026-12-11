# Bar Drawer for Omarchy

> [!WARNING]
> **Archived / Deprecated:** `omarchy-drawer` is archived and no longer maintained. Omarchy's native tray slide-out (`bar.layout.tray` / `omarchy.tray` / `jfarr.tray`) already handles hosting bar widgets cleanly alongside system tray icons, making a separate custom drawer unnecessary.

[![CodeRabbit Pull Request Reviews](https://img.shields.io/coderabbit/prs/github/nertwork/omarchy-drawer?utm_source=oss&utm_medium=github&utm_campaign=nertwork%2Fomarchy-drawer&labelColor=171717&color=FF570A&link=https%3A%2F%2Fcoderabbit.ai&label=CodeRabbit+Reviews)](https://coderabbit.ai)

A polished, native Omarchy status bar container widget that neatly folds secondary or infrequently used status widgets into a compact, animated drawer.

<p align="center">
  <b>Foldable Widget Drawer</b> • <b>Smooth Animated Reveal</b> • <b>Quickshell IPC Controls</b> • <b>Orientation Native</b>
</p>

<p align="center">
  <img src="preview.png" alt="Bar Drawer Preview" width="600">
</p>

---

## Features

- **Foldable Status Widget Container**:
  - Encapsulates any number of status bar widgets (network, bluetooth, tailscale, agents, microphones, custom plugins) into an expandable drawer.
  - Keeps your status bar clean and minimalist during deep work while keeping essential status monitors one click away.
- **Smooth Animated Reveal**:
  - High-performance, hardware-accelerated clipping and sliding reveal with configurable animation duration and easing (`Easing.OutCubic`).
  - Fluid width/height transition that smoothly repositions adjacent status bar items without jitter.
- **Intelligent Popout Coordination**:
  - Automatically expands the drawer when a nested child widget's popout is opened.
  - Cleanly dismisses open child popouts when the drawer collapses.
- **Quickshell IPC Controls**:
  - Full external script and hotkey control via Quickshell IPC (`toggle`, `expand`, `collapse`, `status`).
  - Supports binding drawer toggling to Hyprland hotkeys or automated shell scripts.
- **Universal Bar Orientation**:
  - Supports both horizontal top/bottom bars and vertical left/right bars with automatic rotation and alignment.
- **Native Theme & Style Integration**:
  - Inherits Omarchy system palettes, colors, icon slot sizing, spacing, and hover states with zero custom styling hacks.

---

## Installation and Removal

### Using Omarchy Plugin Manager

Install directly via the Omarchy plugin CLI:

```bash
omarchy plugin add https://github.com/nertwork/omarchy-drawer.git --enable
```

### Updating

```bash
omarchy plugin update nertwork.drawer
```

### Removal

```bash
omarchy plugin remove nertwork.drawer
```

---

## Dependencies

- **Omarchy Desktop / Omarchy Shell (`>=4.0.0`)**: Required Quickshell plugin host runtime. Pure QML implementation with zero external scripts or third-party dependencies.

---

## Configuration Reference

Add `nertwork.drawer` to `bar.layout.right`, `bar.layout.left`, or `bar.layout.center` in `~/.config/omarchy/shell.json`:

```json
{
  "id": "nertwork.drawer",
  "defaultExpanded": false,
  "chevronPosition": "left",
  "animationDuration": 350,
  "items": [
    "omarchy.tailscale",
    "nertwork.agents",
    "omarchy.bluetooth",
    "omarchy.network",
    "omarchy.microphone"
  ]
}
```

### Configuration Options

| Option | Type | Default | Description |
|---|---|---|---|
| `items` | `Array<string \| object>` | `["omarchy.tailscale", "nertwork.agents", "omarchy.bluetooth", "omarchy.network", "omarchy.microphone"]` | List of widget IDs or widget definition objects to nest inside the drawer. |
| `defaultExpanded` | `boolean` | `false` | Whether the drawer starts in the expanded state when Omarchy Shell loads. |
| `chevronPosition` | `string` | `"left"` | Position of the expansion chevron relative to the contained widgets: `"left"` or `"right"`. |
| `animationDuration` | `number` | `350` | Duration of the expand/collapse reveal animation in milliseconds (50ms – 2000ms). |

---

## IPC Interface Reference

Bar Drawer exposes a full Quickshell IPC interface under the target `nertwork.drawer`. You can invoke actions from terminal scripts, shell hooks, or window manager shortcuts.

### Quickshell IPC Commands

```bash
# Toggle drawer expansion state
quickshell ipc -p /usr/share/omarchy/shell call nertwork.drawer toggle

# Expand drawer
quickshell ipc -p /usr/share/omarchy/shell call nertwork.drawer expand

# Collapse drawer
quickshell ipc -p /usr/share/omarchy/shell call nertwork.drawer collapse

# Query detailed JSON status (dimensions, loaded widgets, visibility)
quickshell ipc -p /usr/share/omarchy/shell call nertwork.drawer status
```

### Hyprland Keybinding Example

Add a shortcut to `~/.config/hypr/hyprland.conf` to toggle the drawer with your keyboard:

```ini
bind = $mainMod, D, exec, quickshell ipc -p /usr/share/omarchy/shell call nertwork.drawer toggle
```

---

## Controls

| Input | Action |
|---|---|
| **Left-Click (Chevron)** | Toggle drawer expand / collapse locally on the clicked monitor |
| **Right-Click (Chevron)** | Broadcast toggle across all connected displays |

---

---

## Related Omarchy Apps & Plugins by [`@nertwork`](https://github.com/nertwork)

| Project | Package / Plugin ID | Description |
| :--- | :--- | :--- |
| **[`nertwork/bluepill`](https://github.com/nertwork/bluepill)** | [`aur/bluepill`](https://aur.archlinux.org/packages/bluepill) (AUR package) | **Native C++20 & Qt6/QML iMessage, SMS & RCS Desktop & CLI Client** for Omarchy & Hyprland — live `~/.config/omarchy/current/theme/colors.toml` theme sync, Omarchy Do Not Disturb integration, Socket.IO v4 push, HEIC/AVIF decoding, tapback reactions, and 2-tier split-window responsive UI. |
| **[`nertwork/omarchy-ai-agents`](https://github.com/nertwork/omarchy-ai-agents)** | `nertwork.agents` | Real-time status, rate-limit, and token usage bar panel for AI coding assistants (Claude Code, OpenAI Codex, GitHub Copilot, Grok, Antigravity). |
| **[`nertwork/omarchy-network-info`](https://github.com/nertwork/omarchy-network-info)** | `nertwork.network-info` | Unified network intelligence, public/LAN IP telemetry, Wi-Fi RSSI, and live interface bandwidth monitor for `omarchy-shell`. |
| **[`nertwork/omarchy-battery-health`](https://github.com/nertwork/omarchy-battery-health)** | `nertwork.power` | Battery health diagnostics, 80% charge threshold limiting, and real-time power draw analytics for Omarchy laptops. |
| **[`nertwork/omarchy-drawer`](https://github.com/nertwork/omarchy-drawer)** *(Archived)* | `nertwork.drawer` | Foldable status bar drawer container for Omarchy widgets with smooth expand/collapse animations (superseded by Omarchy's native `bar.layout.tray` slide-out). |

---

## License

MIT License. See [LICENSE](LICENSE) for details.
