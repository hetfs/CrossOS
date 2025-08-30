---
id: 01-hyprland-intro
title: Hyprland on Wayland
sidebar_position: 1
description: Overview of Hyprland, Waybar, and CSS theming on Wayland.
---

[Hyprland](https://hypr.land/) is a **dynamic tiling Wayland compositor** built for speed, flexibility, and aesthetics.
Think of it as the Wayland-era successor to **i3** or **bspwm**, with smooth animations, rounded corners, and modern built-in features.

---

## What It Is

* **Compositor** → Handles *both* window management and desktop rendering in Wayland.
* **Dynamic tiler** → Automatically arranges windows without overlap (unless floating).
* **Wayland-native** → Designed from the ground up for Wayland, not ported from X11.

---

## Key Features

* 🖼 **Animations** Smooth window open/close and workspace transitions.
* 🎯 **Flexible tiling layouts** Split, stacked, monocle, tabbed, etc.
* 🖱 **Floating mode** Switch easily when tiling isn’t ideal.
* 🎨 **Deep customization** Transparency, rounded corners, borders, blur, and theming.
* 🖥 **Multi-monitor ready** Per-monitor workspaces, DPI scaling, rotation.
* 🔌 **Active community** Frequent updates and community-driven improvements.

---

## Why People Love It

* **Visual polish** unmatched by most tiling window managers.
* Seamless integration with **Waybar**, your status bar of choice.
* Scales from minimal setups to fully themed, animated desktops.
* Optimized for **keyboard-driven workflows** — everything can be keybound.

---

## Example Workflow

1. Launch Hyprland windows tile automatically.
2. Navigate using `Super + Arrow keys` (or your custom bindings).
3. Switch layouts, move windows between workspaces, or float windows all via hotkeys.
4. **Waybar** displays system info, workspaces, and custom modules styled via CSS.

💡 If you’ve customized Waybar with CSS, Hyprland acts as the *orchestrator*, determining **where panels sit** and **how windows are arranged**.

---

## Hyprland + Waybar + CSS Workflow

[Wayland Architecture](https://wayland.freedesktop.org/architecture.html)

```text
┌───────────────────────────────┐
│       Styled Waybar UI        │  ← Waybar (CSS: transparency, hover effects, rounded corners)
│       + Custom Modules        │
└───────────────┬───────────────┘
│ Runs as a Wayland client
┌───────────────▼───────────────┐
│           Hyprland            │  ← Compositor: layouts, animations, effects
│  (manages windows & input)    │
└───────────────┬───────────────┘
│ Handles I/O
┌───────────────▼───────────────┐
│          Linux Kernel         │  ← Device drivers, input events, GPU handling
└───────────────────────────────┘
````

💡 Think of it like an orchestra:

* **Kernel** = instruments
* **Hyprland** = conductor
* **Waybar + CSS** = soloist adding style and flair

---

## Quick Component Reference

| Component    | Role                                            | Docs / Repo                                                      |
| ------------ | ----------------------------------------------- | ---------------------------------------------------------------- |
| **Kernel**   | Device + I/O handling, graphics APIs            | [kernel.org](https://kernel.org)                                 |
| **Hyprland** | Compositor & WM: layouts, animations, rendering | [Hyprland Wiki](https://wiki.hyprland.org)                       |
| **Waybar**   | Status bar and themed UI elements               | [Waybar GitHub](https://github.com/Alexays/Waybar)               |
| **CSS**      | Styles Waybar (and optionally other GTK apps)   | [MDN CSS Docs](https://developer.mozilla.org/en-US/docs/Web/CSS) |
| **Modules**  | Icons, workspace indicators, system stats       | [Waybar Modules](https://github.com/Alexays/Waybar#modules)      |

---

## Hypr Ecosystem

[Hypr Ecosystem Overview](https://wiki.hypr.land/Hypr-Ecosystem/)

### Apps & Utilities

<details>
<summary>View apps and utilities</summary>

| App / Utility                                                                                         | Description                                                   |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [**hyprpaper**](https://wiki.hypr.land/Hypr-Ecosystem/hyprpaper/)                                     | Wallpaper manager; supports dynamic and static wallpapers.    |
| [**hyprpicker**](https://wiki.hypr.land/Hypr-Ecosystem/hyprpicker/)                                   | Color picker utility.                                         |
| [**hypridle**](https://wiki.hypr.land/Hypr-Ecosystem/hypridle/)                                       | Idle detection and management.                                |
| [**hyprlock**](https://wiki.hypr.land/Hypr-Ecosystem/hyprlock/)                                       | Screen locker with minimal resource usage.                    |
| [**xdg-desktop-portal-hyprland**](https://wiki.hypr.land/Hypr-Ecosystem/xdg-desktop-portal-hyprland/) | Portal support for sandboxed apps (Flatpak/Snap).             |
| [**hyprsysteminfo**](https://wiki.hypr.land/Hypr-Ecosystem/hyprsysteminfo/)                           | Displays system info; integrates with status bars or scripts. |
| [**hyprsunset**](https://wiki.hypr.land/Hypr-Ecosystem/hyprsunset/)                                   | Adjusts wallpaper based on time of day.                       |
| [**hyprpolkitagent**](https://wiki.hypr.land/Hypr-Ecosystem/hyprpolkitagent/)                         | Polkit authentication agent.                                  |
| [**hyprland-qt-support**](https://wiki.hypr.land/Hypr-Ecosystem/hyprland-qt-support/)                 | Qt application integration/support.                           |

</details>

### Libraries & Utilities

<details>
<summary>View libraries and other utilities</summary>

| Library / Utility                                                                     | Description                                                     |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [**hyprcursor**](https://wiki.hypr.land/Hypr-Ecosystem/hyprcursor/)                   | Cursor management library with themes and animations.           |
| [**hyprutils**](https://wiki.hypr.land/Hypr-Ecosystem/hyprutils/)                     | General-purpose utilities for Hyprland scripts and development. |
| [**hyprlang**](https://wiki.hypr.land/Hypr-Ecosystem/hyprlang/)                       | Localization and language support.                              |
| [**hyprwayland-scanner**](https://wiki.hypr.land/Hypr-Ecosystem/hyprwayland-scanner/) | Generates Wayland protocol bindings for clients.                |
| [**aquamarine**](https://wiki.hypr.land/Hypr-Ecosystem/aquamarine/)                   | Graphics/rendering helper library.                              |
| **hyprgraphics**                                                                      | Low-level window, effect, and buffer management.                |
| **hyprland-qtutils**                                                                  | Qt integration utilities for better app support.                |

</details>

---

💻 [Hyprland GitHub](https://github.com/hyprwm/Hyprland)
📖 [Waybar Examples](https://github.com/Alexays/Waybar/wiki/Examples)
