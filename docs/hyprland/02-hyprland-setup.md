---
id: 02-hyprland-setup
title: Setting Up Hyprland
sidebar_position: 2
description: Installation and initial configuration of Hyprland, Waybar, and theming workflows.
---

## Prerequisites

Before installing Hyprland, ensure you have:

- A **Wayland-compatible Linux distribution** (Arch, Fedora, Ubuntu with PPA, etc.)
- **GPU drivers** installed and functional (NVIDIA, AMD, or Intel)
- A **Wayland-compatible terminal emulator** (e.g., `foot`, `alacritty`, `kitty`)
- **Sudo privileges** for package installation

💡 **Arch Linux users:** Use [Hyprland AUR packages](https://aur.archlinux.org/packages/?O=0&K=hyprland)
🔗 **NVIDIA-specific notes:** See [Hyprland’s NVIDIA guide](https://wiki.hypr.land/Nvidia/)

---

## Installation Methods

There are three primary installation options on Arch Linux:

<details>
<summary>Click to expand the three primary installation options</summary>

### 1. Official Pacman Package

```bash
sudo pacman -S hyprland
````

Installs the **stable release** from the official Arch repositories.

**Pros:**

* Officially supported and stable
* Automatic dependency handling via `pacman`
* Minimal maintenance required

**Cons:**

* May lag behind in features and fixes
* No build customization

💡 **Recommended for:** Users wanting a reliable, low-maintenance desktop.

---

### 2. Hyprland Git Build

```bash
yay -S hyprland-git
```

Installs the **latest development version** from the Git repository.

**Pros:**

* Access to the newest features and fixes
* Ideal for testing or contributing

**Cons:**

* Less stable; may contain regressions
* Requires an AUR helper like `yay`

💡 **Recommended for:** Enthusiasts and developers seeking cutting-edge updates.

---

### 3. Hyprland Meta Git Build

```bash
yay -S hyprland-meta-git
```

Installs **Hyprland plus its full ecosystem** in one command.

**Included packages:**
`hyprutils-git`, `hyprcursor-git`, `hyprgraphics-git`, `hyprwayland-scanner-git`,
`hyprlang-git`, `hyprland-qtutils`, `tomlplusplus`, `glaze`, `re2`

**Pros:**

* Complete setup with all utilities and dependencies
* Saves time for new installations

**Cons:**

* Larger install size
* May include unused tools for minimal setups

💡 **Recommended for:** Users wanting a ready-to-use Hyprland environment.

---

### Installation Summary Table

| Package             | Source        | Type                 | Best For                        |
| ------------------- | ------------- | -------------------- | ------------------------------- |
| `hyprland`          | Official repo | Stable               | Stable production setups        |
| `hyprland-git`      | AUR           | Development          | Testing and early features      |
| `hyprland-meta-git` | AUR           | Dev + full ecosystem | All-in-one Hyprland environment |

</details>

---

## 1️⃣ 🖥️ Install Essentials

Make sure you have Hyprland, a terminal, a launcher, and compositor-related utilities installed. On Arch Linux:

```bash
yay -S hyprland-git kitty gdm \
  waybar wofi hyprshot swaync hyprlock \
  hypridle \
  xdg-desktop-portal-hyprland \
  polkit-kde-agent \
  wl-clipboard grim slurp
```

> This installs a functional Wayland setup with a bar, launcher, clipboard tools, screenshot utilities, idle/screen lock management, and notification support.

---

## Key Components

<details>
<summary>Click to expand key components</summary>

### `hyprland`

* **Type:** Wayland compositor
* **Purpose:** Manages windows, workspaces, and input devices — the **core desktop environment**.
* **Key Features:** Tiling layouts, pseudotiling, animations, high configurability.

### `xdg-desktop-portal-hyprland`

* **Type:** Wayland portal backend
* **Purpose:** Allows sandboxed apps (Flatpak, Snap) to securely access files, notifications, and screenshots.

### `waybar`

* **Type:** Status bar
* **Purpose:** Displays workspaces, battery, network, date/time, and system stats.
* **Key Features:** Fully customizable with JSON/CSS modules.

### `wofi`

* **Type:** Wayland-native launcher
* **Purpose:** Quickly launch apps or scripts with fuzzy search.

### `kitty`

* **Type:** GPU-accelerated terminal emulator
* **Purpose:** Launch shell sessions and run commands or TUI apps.
* **Key Features:** Fast, ligature support, inline images, IPC control.

### `polkit-kde-agent`

* **Type:** PolicyKit authentication agent
* **Purpose:** Provides GUI prompts for applications needing elevated privileges.

### `wl-clipboard`

* **Type:** Clipboard utilities (`wl-copy` & `wl-paste`)
* **Purpose:** Handles copying/pasting between Wayland apps and terminals.

### `grim`

* **Type:** Screenshot tool
* **Purpose:** Captures outputs, windows, or regions.

### `slurp`

* **Type:** Screen selection tool
* **Purpose:** Selects rectangular screen regions, often used with `grim`.

### `hyprshot`

* **Type:** Screenshot wrapper
* **Purpose:** Simplifies full-screen, window, or region captures using `grim` + `slurp`.

### `swaync`

* **Type:** Notification daemon
* **Purpose:** Displays system notifications.

### `hyprlock`

* **Purpose:** Locks the screen manually or on demand.
* **Key Features:** Native Wayland locker, password-protected, bindable to keys or scripts.

### `hypridle`

* **Purpose:** Manages idle events.
* **Key Features:** Detects inactivity, can auto-lock via `hyprlock`, suspend, or dim the screen.

---

### ✅ Summary of Components

* **Hyprland** → Wayland compositor (windows & workspace manager)
* **Waybar + Wofi** → UI elements (status bar + launcher)
* **Kitty** → Terminal emulator
* **Polkit agent** → GUI privilege prompts
* **wl-clipboard + grim + slurp + hyprshot** → Clipboard & screenshot utilities
* **xdg-desktop-portal-hyprland** → Sandbox app integration
* **swaync** → Notification daemon
* **hyprlock / hypridle** → Screen locking and idle management

</details>

---

## Ecosystem Packages

Install additional **Wayland core libraries** and the **Hyprland ecosystem**:

```bash
yay -S \
wayland-protocols \
libinput \
libliftoff \
libdisplay-info \
tomlplusplus \
hyprlang-git \
hyprcursor-git \
hyprwayland-scanner-git \
hyprutils-git \
hyprgraphics-git \
hyprland-qtutils \
glaze \
re2 \
hyprland-git
```

<details>
<summary>Included Components</summary>

**Wayland Core**

* `wayland-protocols` → Standard protocol definitions
* `libinput` → Input device handling
* `libliftoff` → Hardware-accelerated layer composition
* `libdisplay-info` → Display info queries

**Hyprland Ecosystem**

* `hyprlang-git` → Language/localization library
* `hyprcursor-git` → Cursor themes and animations
* `hyprwayland-scanner-git` → Wayland protocol binding generator
* `hyprutils-git` → Utility library for scripts and development
* `hyprgraphics-git` → Rendering and window management library
* `hyprland-qtutils` → Qt integration for Hyprland
* `hyprland-git` → Main Hyprland compositor
* Supporting libs: `glaze`, `re2`, `tomlplusplus`

</details>

💡 **Note:** Official packages may lag behind the AUR.
📖 See the [Hyprland installation guide](https://wiki.hypr.land/Getting-Started/Installation/) for source builds.

---
## 2️⃣ Logging In and Starting Hyprland

After installing the essentials, you can start Hyprland via a **display manager** or directly from a **TTY**.

### Using a Display Manager (GDM, SDDM, LightDM)

1. Log out of your current session.
2. On the login screen, click **Session** or the **Gear Icon**.
3. Select **Hyprland** from the session list.
4. Log in — the Hyprland compositor will start along with your installed essentials:
   - **Waybar** (status bar)
   - **Wofi** (application launcher)
   - **Swaync** (notification daemon)
   - Clipboard & screenshot utilities (`wl-clipboard`, `grim`, `slurp`, `hyprshot`)  
   - **Screen lock & idle management** (`hyprlock` + `hypridle`)

### Without a Display Manager (TTY Launch)

1. Press `Ctrl+Alt+F2` (or any F2–F6) to open a TTY.
2. Log in with your username and password.
3. Start Hyprland manually:

```bash
Hyprland
````

> The compositor will start and automatically initialize the essentials installed above.

---

## 3️⃣ First Launch Behavior

On first start, Hyprland generates a configuration folder:

```
~/.config/hypr/
└── hyprland.conf
```

If it doesn’t exist, copy the default configuration:

```bash
mkdir -p ~/.config/hypr
cp /usr/share/hyprland/hyprland.conf ~/.config/hypr/
```

This ensures default keybindings and basic setups for the installed tools.

---

## 4️⃣ Configuring Terminal and Launcher

Edit `~/.config/hypr/hyprland.conf` to define your preferred terminal, file manager, and launcher. For example, using the installed essentials:

```ini
$terminal = kitty
$fileManager = nautilus
$menu = wofi --show drun
```

Or, if you prefer WezTerm:

```ini
$terminal = wezterm start
$fileManager = nautilus
$menu = wofi --show drun
```

> This ensures `$terminal` keybindings open Kitty (or WezTerm), and `$menu` launches Wofi.

---

## 5️⃣ Launching Programs in Hyprland

Default keybindings for common actions:

* **Open Terminal:** `SUPER + RETURN`
* **Open Launcher (Wofi):** `SUPER + D`
* **Close Window:** `SUPER + Q`
* **Move Window:** `SUPER + Left-click + drag`

The installed essentials integrate automatically with these keybindings (Waybar, notifications, clipboard tools, etc.).

---

## 6️⃣ Troubleshooting First Launch

* **Hyprland exits immediately:** Check the logs:

```bash
cat ~/.local/share/hyprland/hyprland.log
```

* **Applications appear blurry or small:** Adjust monitor scaling in `hyprland.conf`:

```ini
monitor=,preferred,auto,1
```

* **Terminal issues:** If Kitty or WezTerm do not start from `$terminal`, run them directly from TTY to confirm proper installation.

* **Launcher or bar missing:** Verify `waybar` and `wofi` are installed and listed in `hyprland.conf`.

> After configuring these essentials, Hyprland provides a fully functional Wayland desktop environment with terminal, launcher, status bar, notifications, clipboard, screenshot tools, and automatic idle management.

---

## 7️⃣ Autostart Essentials in Hyprland

To ensure your installed essentials start automatically when you log in, add them to Hyprland's autostart configuration.

1. Open or create `~/.config/hypr/hyprland.conf`.
2. Add the following lines at the end:

```ini
# Autostart essentials
exec = waybar
exec = swaync
exec = hypridle
````

> * `waybar` → starts the status bar
> * `swaync` → starts the notification daemon
> * `hypridle` → monitors idle time and can auto-lock the screen via `hyprlock`

3. Optional: Bind `hyprlock` to a key combination for manual locking:

```ini
bind = SUPER+L, exec, hyprlock
```

> This allows you to lock the screen instantly with `SUPER + L`.

---

## 8️⃣ Verifying Autostart

1. Log out and log back in (via display manager or TTY).
2. Confirm the following are running:

```bash
pgrep -a waybar
pgrep -a swaync
pgrep -a hypridle
```

3. Test your idle management:

* Wait for the idle timeout (configured in `hypridle`) and verify the screen locks automatically.
* Use `SUPER + L` to manually trigger `hyprlock`.

---

💡 **Tip:** You can combine additional scripts or utilities in the autostart section, such as clipboard monitors, background apps, or screen dimming scripts, to create a fully functional Wayland session.
