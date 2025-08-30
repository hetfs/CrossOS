## Installing Waybar

Waybar is the most popular status bar for Hyprland setups.

```bash
# Arch Linux
sudo pacman -S waybar

# Ubuntu
sudo apt install waybar
```

💡 You can also compile Waybar from source to enable optional modules (e.g., network, battery, custom scripts).

---

## Basic Configuration

Hyprland stores its configuration under:

```
~/.config/hypr/
```

### Key files:

* `hyprland.conf` → Main Hyprland configuration (keybindings, layouts, floating rules).
* `waybar/` → Directory containing Waybar config and style files (CSS, modules).
* `autostart/` → Scripts to run on session start (e.g., wallpaper manager, notification daemon).

### Example minimal `hyprland.conf`

```ini
# Set modifier key (Super)
mod=SUPER

# Workspace configuration
workspace 1,2,3,4,5

# Floating rules
float [class=".*Gimp.*"]
float [title="Calculator"]

# Terminal
bind=SUPER+RETURN,exec,foot
```

💡 Hyprland supports **dynamic reload** of configs using `SUPER+SHIFT+R`.

---

## Waybar Setup

Place your Waybar configuration in:

```
~/.config/waybar/
```

**Files:**

* `config` → JSON-style configuration of modules and layout
* `style.css` → Custom CSS for colors, transparency, rounded corners

Example modules:

```json
"modules-left": ["workspaces", "window_title"],
"modules-center": ["clock"],
"modules-right": ["pulseaudio", "battery", "network"]
```

💡 Combine CSS with Hyprland rules to achieve a visually consistent desktop.

---

## Autostart Applications

Hyprland can launch utilities on startup. Example:

```
~/.config/hypr/autostart.sh
```

```bash
#!/usr/bin/env bash
# Wallpaper
hyprpaper &

# Notification daemon
dunst &

# Cursor theme
hyprcursor default &
```

Make sure the script is executable:

```bash
chmod +x ~/.config/hypr/autostart.sh
```

---

## Testing Your Setup

1. Log out of your current session.
2. Select **Hyprland** from your display manager (e.g., GDM, SDDM).
3. Log in and verify:

* Windows tile dynamically.
* Waybar loads with your theme.
* Autostart apps launch correctly.

💡 Use `SUPER + SHIFT + R` to reload Hyprland after tweaking configs without logging out.

---

## Next Steps

Once Hyprland is installed:

* Explore **keybindings** and customize them in `hyprland.conf`.
* Build your **Waybar theme** with CSS.
* Add **Hyprland utilities** like `hyprpaper`, `hyprlock`, or `hyprsysteminfo` for a polished setup.

📖 For more, check the [Hyprland Wiki](https://wiki.hyprland.org) and [Waybar documentation](https://github.com/Alexays/Waybar/wiki/Examples).
