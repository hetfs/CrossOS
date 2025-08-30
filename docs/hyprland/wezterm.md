# 🚀 WezTerm + Hyprland Developer Workflow Blueprint (Arch Linux)

WezTerm is a modern GPU-accelerated terminal emulator with Lua-based configuration. When paired with **Hyprland** on Arch Linux, it becomes a flexible, tiling-friendly, and automation-ready development environment.

---

## 1️⃣ Installing WezTerm on Arch Linux

```bash
# Install from official repos
sudo pacman -S wezterm

# Or get latest build from AUR (recommended for newest features)
yay -S wezterm-git
```

---

## 2️⃣ Setting WezTerm as the Default Terminal in Hyprland

Edit your **Hyprland config** (`~/.config/hypr/hyprland.conf`):

```ini
# Launch WezTerm with SUPER+RETURN
bind = SUPER, RETURN, exec, wezterm

# Make sure Hyprland knows it's the default terminal
exec-once = wezterm
```

> 💡 You can also set it system-wide:
>
> ```bash
> sudo update-alternatives --install /usr/bin/x-terminal-emulator x-terminal-emulator /usr/bin/wezterm 60
> ```

---

## 3️⃣ WezTerm Configuration for Hyprland

WezTerm uses **`~/.wezterm.lua`** for configuration.

Here’s a Hyprland-optimized setup:

```lua
local wezterm = require 'wezterm'

return {
  -- Appearance
  font = wezterm.font_with_fallback {
    "JetBrainsMono Nerd Font",
    "Symbols Nerd Font"
  },
  font_size = 12.5,
  color_scheme = "Catppuccin Mocha",
  enable_tab_bar = false,
  window_padding = { left = 8, right = 8, top = 6, bottom = 6 },
  window_decorations = "NONE",

  -- Wayland
  enable_wayland = true,

  -- Key bindings
  keys = {
    { key = "v", mods = "CTRL|SHIFT", action = wezterm.action.PasteFrom "Clipboard" },
    { key = "c", mods = "CTRL|SHIFT", action = wezterm.action.CopyTo "Clipboard" },
    { key = "t", mods = "CTRL|SHIFT", action = wezterm.action.SpawnTab "CurrentPaneDomain" },
    { key = "Enter", mods = "SUPER", action = wezterm.action.SpawnCommandInNewTab { args = { "htop" } } },
  },
}
```

---

## 4️⃣ Hyprland Tiling Layouts for WezTerm

Example Hyprland rules to make WezTerm behave ideally for coding:

```ini
# Always float scratchpad terminal
windowrulev2 = float,class:^(wezterm)$,title:^(scratchpad)$

# Default coding layout: split right for editor, bottom for terminal
bind = SUPER, T, exec, hyprctl dispatch exec "wezterm"
bind = SUPER, E, exec, hyprctl dispatch split right && wezterm
bind = SUPER, Y, exec, hyprctl dispatch split bottom && wezterm

# Scratchpad keybind
bind = SUPER, grave, exec, hyprctl dispatch exec "wezterm start --class scratchpad"
```

---

## 5️⃣ Automation Tricks for Developer Workflows

### 🔄 Auto-launch Dev Environment

Add to **`~/.config/hypr/autostart.conf`**:

```bash
wezterm start --cwd ~/projects/myapp -- bash -c "nvim"
```

### 🖥️ Multi-Pane Coding Setup

WezTerm supports split panes:

```lua
-- ~/.wezterm.lua
wezterm.on("gui-startup", function(cmd)
  local tab, pane, window = wezterm.mux.spawn_window{}
  pane:split{ direction="Right", size=0.5 }
  pane:split{ direction="Bottom", size=0.3 }
end)
```

This launches **2 vertical panes + bottom pane** (e.g., editor, REPL, logs).

### ⚡ Quick-Run Scripts from Hyprland

```ini
bind = SUPER, R, exec, wezterm start -- bash -c "npm run dev"
bind = SUPER, G, exec, wezterm start -- bash -c "git status"
```

---

## 6️⃣ Hyprland + WezTerm Workflow Example

**SUPER+RETURN** → Open dev terminal
**SUPER+E** → Split right for editor pane
**SUPER+Y** → Split bottom for logs
**SUPER+grave** → Toggle floating scratchpad terminal
**SUPER+R** → Run dev server instantly

---

✅ This gives you a **fast, GPU-accelerated, tiling-aware terminal** workflow in Hyprland with **WezTerm as the default**.

---

If you want, I can now build you a **fully automated Arch Linux script** that installs Hyprland + WezTerm, sets it as default, and applies these configs so it’s ready in one shot.
That way, your Hyprland session boots directly into this WezTerm workflow.
