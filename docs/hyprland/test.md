## Hyprland Installation Methods

There are three main ways to install Hyprland on Arch Linux, depending on whether you want a **stable release**, the **latest development build**, or a **meta-package with all ecosystem components**.

---

### 1. Official Pacman Package

```bash
sudo pacman -S hyprland
````

* Installs the **stable Hyprland release** from the official Arch repositories.

**Pros:**

* Officially supported, stable, and maintained.
* Automatic dependency resolution with `pacman`.
* Minimal risk of breaking your system.

**Cons:**

* May lag behind the latest features and bug fixes.
* Limited customization of the build.

💡 Recommended for users who want **a stable desktop environment** with minimal maintenance.

---

### 2. Hyprland Git Build

```bash
yay -S hyprland-git
```

* Installs the **latest development version** of Hyprland directly from the Git repository.

**Pros:**

* Access to the newest features, layouts, and bug fixes.
* Useful for testing upcoming functionality or contributing to development.

**Cons:**

* Less stable; occasional regressions or breakage possible.
* Requires `yay` or another AUR helper for building from source.

💡 Ideal for **enthusiasts and developers** who want cutting-edge features.

---

### 3. Hyprland Meta Git Build

```bash
yay -S hyprland-meta-git
```

* Installs **Hyprland plus all official ecosystem packages** in one go.

**Included packages:**

* `hyprutils-git`, `hyprcursor-git`, `hyprgraphics-git`, `hyprwayland-scanner-git`, `hyprlang-git`, `hyprland-qtutils`
* Supporting libraries: `tomlplusplus`, `glaze`, `re2`

**Pros:**

* Convenient “all-in-one” installation for a fully-featured Hyprland setup.
* Saves time by pulling ecosystem utilities, development tools, and runtime dependencies.

**Cons:**

* Slightly larger install footprint.
* May include packages you don’t need if you just want a minimal setup.

💡 Recommended for **users who want a ready-to-use Hyprland desktop** with all tools and utilities pre-installed.

---

### ✅ Summary Table

| Package             | Source        | Type                    | Ideal For                               |
| ------------------- | ------------- | ----------------------- | --------------------------------------- |
| `hyprland`          | Official repo | Stable                  | Production/stable desktop               |
| `hyprland-git`      | AUR           | Development             | Cutting-edge features / testing         |
| `hyprland-meta-git` | AUR           | Development + ecosystem | Full-featured setup, all tools included |

---

## Wayland & Hyprland Ecosystem Packages

If you want to install **only Wayland-related packages** and the **Hyprland ecosystem**, use:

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
re2\
wl-clipboard\
hyprland-git
```

### ✅ What this includes

**Wayland Core:**

* `wayland-protocols` → Standard Wayland protocol definitions
* `libinput` → Input device handling for Wayland
* `libliftoff` → Hardware-accelerated layer composition (Wayland)
* `libdisplay-info` → Query display info in Wayland sessions

**Hyprland Ecosystem:**

* `hyprlang-git` → Localization/language support
* `hyprcursor-git` → Cursor themes and animations
* `hyprwayland-scanner-git` → Generates Wayland protocol bindings
* `hyprutils-git` → Utilities for Hyprland scripts/dev
* `hyprgraphics-git` → Rendering/window management library
* `hyprland-qtutils` → Qt integration for Hyprland apps
* `hyprland-git` → Main Hyprland compositor
* `glaze`, `re2`, `tomlplusplus` → Supporting libraries used by Hyprland ecosystem


pacman -S hyprpaper
wl-clipboard

~/.config/hypr/hypridle.conf
To run hypridle at startup, edit hyprland.conf and add: exec-once = hypridle

~/.config/hypr/hyprlock.conf
