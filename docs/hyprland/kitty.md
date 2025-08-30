# 🐱 Arch Linux + Hyprland + Kitty — The Ultimate Developer Terminal Setup

This guide assumes you want **Kitty** as your *default terminal* on **Arch Linux** running **Hyprland**, with seamless integration into your tiling workflow.

---

## 📦 1. Install & Set Up Kitty on Arch Linux

```bash
# Install from official repos
sudo pacman -S kitty

# Optional: enable Nerd Fonts for dev-friendly glyphs
sudo pacman -S ttf-jetbrains-mono-nerd
```

---

## 🖥 2. Make Kitty the Default Terminal in Hyprland

### 2.1 Hyprland config (`~/.config/hypr/hyprland.conf`)

```ini
# Default terminal
bind = $mod, Return, exec, kitty

# Example floating scratchpad terminal
bind = $mod, grave, exec, kitty --class scratchpad
windowrulev2 = float,class:^(scratchpad)$
windowrulev2 = size 1200 700,class:^(scratchpad)$
```

💡 *Tip:* The `--class` flag lets you create multiple Kitty instances with unique styles and rules.

---

## 🎨 3. Kitty Configuration (`~/.config/kitty/kitty.conf`)

### 3.1 Fonts & Rendering

```conf
font_family      JetBrainsMono Nerd Font
bold_font        auto
italic_font      auto
bold_italic_font auto
font_size        12.0
disable_ligatures never
```

### 3.2 Performance

```conf
# GPU acceleration tweaks
enable_audio_bell no
repaint_delay 8
input_delay 0
sync_to_monitor yes
```

### 3.3 Window Behavior

```conf
background_opacity 0.92
confirm_os_window_close 0
remember_window_size no
initial_window_width 120c
initial_window_height 35c
```

### 3.4 Key Bindings

```conf
map ctrl+shift+t new_tab
map ctrl+shift+w close_tab
map ctrl+shift+right next_tab
map ctrl+shift+left previous_tab
map ctrl+shift+enter new_window
map ctrl+shift+n launch --cwd=current
```

---

## 🔄 4. Hyprland + Kitty Workflow Blueprints

### 4.1 Split Dev Environment

```ini
# Open Kitty split on left, code editor on right
bind = $mod, C, exec, hyprctl dispatch exec "kitty" && sleep 0.2 && hyprctl dispatch split
bind = $mod, E, exec, hyprctl dispatch exec "code"
```

---

### 4.2 Scratchpad Terminal

```ini
# Launch scratchpad
bind = $mod, grave, exec, kitty --class scratchpad
# Toggle visibility
bind = $mod SHIFT, grave, exec, hyprctl dispatch togglespecialworkspace scratchpad
```

---

### 4.3 Project Auto-Launch

Create `~/bin/dev-session`:

```bash
#!/usr/bin/env bash
kitty --session ~/.config/kitty/sessions/dev
```

Session file (`~/.config/kitty/sessions/dev`):

```conf
cd ~/projects/main
launch zsh
launch --type=window htop
launch --type=window lazygit
```

Hyprland binding:

```ini
bind = $mod, D, exec, ~/bin/dev-session
```

---

## 🛠 5. Developer Automation Tricks

* **Hot-reload Hyprland config:**

```ini
bind = $mod SHIFT, R, exec, hyprctl reload
```

* **Run build & watch in background Kitty window:**

```bash
kitty --detach npm run dev
```

* **SSH with style:**

```bash
kitty +kitten ssh user@server
```

* **Broadcast mode (send input to multiple terminals):**

```bash
kitty +kitten broadcast
```

---

## ⚡ 6. Arch Linux Optimization for Kitty + Hyprland

```bash
# Enable Wayland clipboard interop
sudo pacman -S wl-clipboard

# Install GPU drivers (example for Intel)
sudo pacman -S mesa vulkan-intel

# Wayland-friendly fonts
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji
```

Hyprland performance:

```ini
# ~/.config/hypr/hyprland.conf
monitor=,preferred,auto,1
animations=0
```

---

## 📋 7. Final Checklist

✅ Kitty installed & default in Hyprland
✅ Nerd Fonts for dev symbols
✅ Scratchpad terminal set up
✅ Kitty session automation for projects
✅ Hyprland bindings tuned for terminal productivity
✅ Wayland clipboard + GPU acceleration enabled

---

If you want, I can now **write you a ready-to-run Arch post-install script** that sets up **Hyprland + Kitty + fonts + dev tools** in one go, so you boot straight into a working dev terminal environment.

Do you want me to make that script next?
