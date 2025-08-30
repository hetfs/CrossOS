---
id: 04-arch-post-install
title: Arch Post-Install
sidebar_position: 4
description: Arch Linux installation into a daily driver with fonts, tools, apps, and security.
---

# ⚡ Arch Linux Post-Install Setup

After installing the base system, you’ll want to polish your Arch setup into a **daily driver** with better fonts, developer tools, apps, and security.
Here’s a structured setup guide:

---

## 🎨 1. Fonts & UI Polish

Arch ships with basic fonts, but adding developer-friendly fonts improves readability and UI polish.

### Install Coding & System Fonts

```bash
sudo pacman -S ttf-jetbrains-mono ttf-dejavu ttf-liberation
````

* **JetBrains Mono** → clean coding font
* **DejaVu & Liberation** → reliable system fallback fonts

### Install Nerd Fonts (extra symbols for terminals & dev tools)

From AUR:

```bash
yay -S nerd-fonts-jetbrains-mono nerd-fonts-fira-code
```

These add **icons & glyphs** for tools like `exa`, `starship`, and powerline prompts.

---

## 🖥️ 2. Shell & Terminal

Level up your terminal workflow:

```bash
sudo pacman -S zsh alacritty tmux fzf bat exa
```

* **zsh** → modern shell (make default: `chsh -s /bin/zsh`)
* **alacritty** → fast GPU-accelerated terminal
* **tmux** → split windows & persistent sessions
* **fzf** → fuzzy finder (search files, history, git commits)
* **bat** → `cat` replacement with syntax highlighting
* **exa** → modern `ls` with icons & git info

👉 **Pro tip:** Use **Oh My Zsh** or **Starship prompt** for a beautiful and functional shell.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

or

```bash
curl -sS https://starship.rs/install.sh | sh
```

---

## 🛠️ 3. Developer Tools

Set up your dev stack depending on your needs:

```bash
sudo pacman -S neovim vscode docker docker-compose \
             podman kubectl python go rust nodejs npm
```

* **neovim** → lightweight editor
* **VS Code** → full-featured IDE
* **docker / podman** → container tools
* **kubectl** → Kubernetes CLI
* **python, go, rust, nodejs** → modern dev runtimes

👉 Enable Docker if you use it:

```bash
sudo systemctl enable --now docker
```

Test with:

```bash
docker run hello-world
```

---

## 📦 4. Flatpak for Apps

Flatpak expands your app ecosystem via [Flathub](https://flathub.org).

```bash
sudo pacman -S flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

### Install Apps

```bash
flatpak install flathub com.spotify.Client com.visualstudio.code
```

* Spotify → `com.spotify.Client`
* VS Code (Flathub version) → `com.visualstudio.code`

---

## 🔊 5. Media & Utilities

Get essential apps for daily use:

```bash
sudo pacman -S vlc mpv gimp inkscape libreoffice
```

* **VLC & MPV** → video players
* **GIMP** → Photoshop alternative
* **Inkscape** → vector graphics (Illustrator alternative)
* **LibreOffice** → full office suite

---

## 🔒 6. Security & Hardening

Keep your system secure:

### Firewall

```bash
sudo pacman -S ufw
sudo ufw enable
```

Check status:

```bash
sudo ufw status
```

### SSH Protection

```bash
sudo pacman -S fail2ban
sudo systemctl enable --now fail2ban
```

### Keep System Updated

```bash
sudo pacman -Syu
```

---

## 🗂️ 7. Dotfiles & Config Sync

If you manage configs via Git or [chezmoi](https://www.chezmoi.io/):

```bash
git clone https://github.com/<your-dotfiles>.git ~/dotfiles
cd ~/dotfiles
./install.sh   # or chezmoi init
```

👉 Keeps your terminal, editor, and app configs portable.

---

## 🚀 8. Daily Driver Extras

### Browsers

```bash
sudo pacman -S firefox chromium
yay -S brave-bin
```

### Chat & Productivity

```bash
flatpak install flathub com.slack.Slack com.discordapp.Discord us.zoom.Zoom
```

### Theming

```bash
sudo pacman -S gnome-shell-extensions arc-gtk-theme papirus-icon-theme
```

Enable extensions with **GNOME Tweaks**.

### System Monitors

```bash
sudo pacman -S htop btop
```

---

## 📌 Checklist Recap

✅ Fonts (Nerd Fonts, coding fonts)
✅ Terminal (zsh, tmux, starship, fzf)
✅ Dev stack (docker, kubectl, runtimes)
✅ Flatpak apps (Spotify, VS Code, etc.)
✅ Media & Office (VLC, GIMP, LibreOffice)
✅ Security (ufw, fail2ban)
✅ Dotfiles sync
✅ Daily driver apps

---

✨ By the end of this setup, you’ll have a **fully functional Arch workstation**: polished fonts, a slick terminal, a complete dev stack, and all the apps you need for daily use.
