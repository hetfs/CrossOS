# 📋 `wl-clipboard` — Wayland Clipboard Utility

`wl-clipboard` is a lightweight command-line tool for **copying** and **pasting** clipboard contents in **Wayland** sessions.
It’s the Wayland equivalent of `xclip` or `xsel` on X11.

---

## 🔹 Overview

* Provides `wl-copy` (copy) and `wl-paste` (paste) commands for use in terminals and scripts.
* Works with any Wayland compositor implementing the **primary selection** and **clipboard** protocols (Hyprland, Sway, Wayfire, etc.).
* Supports **text**, **images**, and arbitrary **MIME types**.

---

## 🔹 Common Commands

**Copy text to clipboard**

```bash
echo "Hello Wayland" | wl-copy
```

**Paste clipboard contents**

```bash
wl-paste
```

**Copy from a file**

```bash
wl-copy < file.txt
```

**Paste into a file**

```bash
wl-paste > output.txt
```

**Keep clipboard after program exit**

```bash
wl-copy --paste-once < file.txt
```

---

## 🔹 Features

* Supports multiple MIME types (text, images, HTML, etc.)
* Clipboard persistence (optional)
* Works in scripts, automation, and compositor keybindings
* Minimal dependencies and very lightweight

---

## 🔹 Installation

**Arch Linux**

```bash
sudo pacman -S wl-clipboard
```

**Debian/Ubuntu**

```bash
sudo apt install wl-clipboard
```

---

💡 **Why Hyprland users need it:**
On Wayland, many workflows that automate screenshots, text capture, or file sharing rely on a CLI clipboard tool.
In tiling compositors like Hyprland, `wl-clipboard` is the standard way to do this from scripts or keybindings.

---

## 📋 Hyprland + `wl-clipboard` Automation Examples

Once installed, you can integrate `wl-clipboard` into Hyprland keybindings for quick clipboard workflows.

---

### 1️⃣ Copy Current Window Title

```bash
bind = SUPER, T, exec, hyprctl activewindow -j | jq -r '.title' | wl-copy
```

Press `SUPER + T` → copies the active window title.

---

### 2️⃣ Copy Focused Window Screenshot

*(Requires `grim`)*

```bash
bind = SUPER, S, exec, grim -g "$(hyprctl activewindow -j | jq -r '.at | "\(.[0]),\(.[1]) \(.[2])x\(.[3])"')" - | wl-copy
```

Press `SUPER + S` → screenshot the active window and copy to clipboard.

---

### 3️⃣ Copy Selected Area Screenshot

*(Requires `grim` + `slurp`)*

```bash
bind = SUPER, SHIFT, S, exec, grim -g "$(slurp)" - | wl-copy
```

Press `SUPER + SHIFT + S` → select an area, copy it to clipboard.

---

### 4️⃣ Copy File Path from File Manager

```bash
echo -n "$1" | wl-copy
```

Bind as a file manager custom action → instantly copy file path.

---

### 5️⃣ Paste Clipboard into a File

```bash
bind = SUPER, P, exec, wl-paste > ~/clipboard_paste.txt
```

Press `SUPER + P` → save clipboard content to a file.

---

💡 **Tip:**
Some examples use `jq` for JSON parsing — install it with:

```bash
sudo pacman -S jq
```

---

If you want, I can now prepare a **single `clip` shell toolkit** so you can run commands like `clip title`, `clip shot`, or `clip paste` without needing multiple Hyprland binds.

---

Alright — here’s your **Hyprland Clipboard Toolkit** in one neat shell script.
You’ll get a single `clip` command with subcommands like `clip title`, `clip shot`, `clip area`, and `clip paste`.

---

## 📦 Install the Clipboard Toolkit

**Save this as**: `~/scripts/clip`

```bash
#!/usr/bin/env bash
# Hyprland Clipboard Toolkit
# Requires: wl-clipboard, jq, grim, slurp (optional for screenshots)

set -e

case "$1" in
    title)
        # Copy current window title
        hyprctl activewindow -j | jq -r '.title' | wl-copy
        echo "✅ Window title copied."
        ;;
    
    shot)
        # Copy focused window screenshot
        grim -g "$(hyprctl activewindow -j | jq -r '.at | "\(.[0]),\(.[1]) \(.[2])x\(.[3])"')" - | wl-copy
        echo "📸 Screenshot copied (focused window)."
        ;;
    
    area)
        # Copy screenshot of a selected area
        grim -g "$(slurp)" - | wl-copy
        echo "📐 Area screenshot copied."
        ;;
    
    path)
        # Copy provided file path
        if [ -z "$2" ]; then
            echo "❌ No file path provided."
            exit 1
        fi
        echo -n "$2" | wl-copy
        echo "📂 File path copied."
        ;;
    
    paste)
        # Paste clipboard into a file
        output="${2:-clipboard_paste.txt}"
        wl-paste > "$output"
        echo "📋 Clipboard saved to $output"
        ;;
    
    *)
        echo "Hyprland Clipboard Toolkit"
        echo "Usage:"
        echo "  clip title          - Copy current window title"
        echo "  clip shot           - Screenshot focused window to clipboard"
        echo "  clip area           - Screenshot selected area to clipboard"
        echo "  clip path <file>    - Copy file path"
        echo "  clip paste [file]   - Save clipboard to file"
        exit 1
        ;;
esac
```

---

## ⚙️ Setup

```bash
chmod +x ~/scripts/clip
```

Add it to your PATH so you can run it from anywhere:

```bash
echo 'export PATH="$HOME/scripts:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## ⌨️ Hyprland Keybinding Integration

Edit `~/.config/hypr/hyprland.conf`:

```ini
bind = SUPER, T, exec, clip title
bind = SUPER, S, exec, clip shot
bind = SUPER, SHIFT, S, exec, clip area
bind = SUPER, P, exec, clip paste ~/clipboard.txt
```

---

✅ **Now you have one command for all clipboard tasks** — no need to remember multiple long `hyprctl` or `grim` commands.

---
