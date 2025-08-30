# 🖥️ Ultimate Arch + Hyprland Terminal Workflow Guide

*(Kitty, WezTerm, Alacritty)*

## 📋 Table of Contents

1. [System Prerequisites](#system-prerequisites)
2. [Kitty](#kitty)

   * Install
   * Config
   * Hyprland integration
   * Dev workflow automations
3. [WezTerm](#wezterm)

   * Install
   * Config
   * Hyprland integration
   * Dev workflow automations
4. [Alacritty](#alacritty)

   * Install
   * Config
   * Hyprland integration
   * Dev workflow automations
5. [Hyprland Terminal Layout Blueprints](#hyprland-terminal-layout-blueprints)
6. [Performance Tweaks for Wayland](#performance-tweaks-for-wayland)
7. [Workflow Automation Ideas](#workflow-automation-ideas)
8. [References](#references)

---

## 1️⃣ System Prerequisites

Before we configure any terminal, make sure:

```bash
sudo pacman -Syu --needed base-devel git
sudo pacman -Syu --needed hyprland xdg-desktop-portal-hyprland wl-clipboard
```

You’ll also want **fzf**, **ripgrep**, and **bat** for productivity:

```bash
sudo pacman -S fzf ripgrep bat
```

---

## 2️⃣ Kitty

### Install

```bash
sudo pacman -S kitty
```

### Config (`~/.config/kitty/kitty.conf`)

```conf
font_family      FiraCode Nerd Font
font_size        12.5
background_opacity 0.92
cursor_shape     beam
cursor_blink_interval 0.5
enable_audio_bell no

# Performance
input_delay      0
repaint_delay    8

# Key bindings
map ctrl+shift+enter launch --cwd=current
map ctrl+shift+t     new_tab
map ctrl+shift+w     close_tab
```

### Hyprland Integration

Add to `~/.config/hypr/hyprland.conf`:

```ini
# Always float Kitty scratchpad terminal
windowrulev2 = float,class:^(kitty)$,title:^(scratchpad)$
bind = $mainMod,RETURN,exec,kitty
bind = $mainMod,SHIFT,RETURN,exec,kitty --title scratchpad
```

### Dev Workflow Automations

* **Split Git workflow**:

  ```bash
  kitty --session ~/.config/kitty/git.session
  ```

  `git.session`:

  ```txt
  # tab1
  cd ~/projects/myapp && nvim
  # tab2
  cd ~/projects/myapp && lazygit
  # tab3
  cd ~/projects/myapp && npm run dev
  ```

---

## 3️⃣ WezTerm

### Install

```bash
sudo pacman -S wezterm
```

### Config (`~/.wezterm.lua`)

```lua
local wezterm = require 'wezterm'
return {
  font = wezterm.font("FiraCode Nerd Font"),
  font_size = 12.5,
  enable_wayland = true,
  default_prog = {"/bin/bash", "-l"},
  window_background_opacity = 0.92,
  use_fancy_tab_bar = false,
  hide_tab_bar_if_only_one_tab = true,
}
```

### Hyprland Integration

`hyprland.conf`:

```ini
bind = $mainMod,T,exec,wezterm
windowrulev2 = float,class:^(org.wezfurlong.wezterm)$,title:^(scratchpad)$
```

### Dev Workflow Automations

WezTerm supports **multiplexing** without tmux:

```lua
keys = {
  {key="D", mods="CTRL|SHIFT", action=wezterm.action.SplitHorizontal{domain="CurrentPaneDomain"}},
  {key="d", mods="CTRL|SHIFT", action=wezterm.action.SplitVertical{domain="CurrentPaneDomain"}},
}
```

You can bind **project starter scripts**:

```lua
wezterm.on("start-project", function(window, pane)
  window:perform_action(wezterm.action{SpawnCommand={args={"nvim"}}}, pane)
  window:perform_action(wezterm.action{SpawnCommand={args={"lazygit"}}}, pane)
end)
```

---

## 4️⃣ Alacritty

### Install

```bash
sudo pacman -S alacritty
```

### Config (`~/.config/alacritty/alacritty.yml`)

```yaml
font:
  normal:
    family: FiraCode Nerd Font
    style: Regular
  size: 12.5

window:
  opacity: 0.92

cursor:
  style: Beam
  blink: true
```

### Hyprland Integration

```ini
bind = $mainMod,ENTER,exec,alacritty
windowrulev2 = float,class:^(Alacritty)$,title:^(scratchpad)$
```

### Dev Workflow Automations

Use **Alacritty's command override**:

```bash
alacritty --command nvim ~/projects/myapp
```

Or **session scripts**:

```bash
#!/bin/bash
alacritty --working-directory ~/projects/myapp -e nvim &
alacritty --working-directory ~/projects/myapp -e lazygit &
```

---

## 5️⃣ Hyprland Terminal Layout Blueprints

**Floating Scratchpad Terminal**

```ini
bind = $mainMod,grave,exec,kitty --title scratchpad
windowrulev2 = float,class:^(kitty)$,title:^(scratchpad)$
windowrulev2 = size 1200 800,class:^(kitty)$,title:^(scratchpad)$
```

**Tiling 3-pane Dev Layout**

```ini
# Launch all terminals in specific workspaces
bind = $mainMod,1,exec,kitty --session ~/.config/kitty/dev.session
```

**Auto Move to Workspace**

```ini
windowrulev2 = workspace 3,class:^(kitty)$
```

---

## 6️⃣ Performance Tweaks for Wayland

* Enable **hardware acceleration**:

  ```bash
  export WLR_RENDERER=vulkan
  ```
* Disable client-side shadows in Hyprland for faster rendering:

```ini
decoration:drop_shadow=false
```

* Use **GPU-rendered font rendering** in Kitty and WezTerm.

---

## 7️⃣ Workflow Automation Ideas

* **Project Starter**: a Hyprland binding to open your full dev environment (editor, test runner, docs).
* **Scratchpad Database Console**: bind `mainMod+Shift+D` to a floating terminal running `psql` or `mysql`.
* **Context-Aware Terminal**: scripts that open the terminal in the current file’s directory from your file manager.

---

## 8️⃣ References

* [Kitty Docs](https://sw.kovidgoyal.net/kitty/)
* [WezTerm Docs](https://wezfurlong.org/wezterm/)
* [Alacritty Docs](https://alacritty.org/)
* [Hyprland Wiki](https://wiki.hyprland.org/)

---

If you want, I can **extend this with pre-built Arch + Hyprland “one-command setup” scripts** so you can install all three terminals, set configs, and bind them in Hyprland in one go.
That would make your entire setup reproducible in seconds.

Do you want me to build that script next?
