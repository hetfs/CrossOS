---
id: 03-arch-package-manager
title: Arch Package Manager
sidebar_position: 3
description: Learn how to manage software in Arch Linux using Pacman and the AUR.
---

# 📦 Arch Linux Package Management

Arch Linux uses **Pacman**, a lightweight yet powerful package manager.  
It is the central tool for installing, updating, removing, and managing software on Arch and Arch-based distributions (Manjaro, EndeavourOS, etc.).

---

## 🛠️ Pacman at a Glance

* **Binary packages** → Installs prebuilt software directly from official repositories.  
* **Rolling release** → Continuous updates, no version jumps.  
* **Unified tool** → One command (`pacman`) handles installs, upgrades, and removals.  

---

## 📜 General Command Format

```bash
pacman <operation> [options] <package(s)>
````

* **`<operation>`** → The action to perform (`-S`, `-R`, `-Q`, etc.)
* **`[options]`** → Flags that modify behavior (`--needed`, `--noconfirm`, etc.)
* **`<package(s)>`** → One or more package names (`vim`, `firefox`, etc.)

---

## 📦 Common Pacman Operations

### Install a package

```bash
pacman -S vim
```

👉 Installs **vim**. If already installed, prompts to reinstall or skip.

Multiple packages:

```bash
pacman -S vim git curl
```

---

### Remove a package

```bash
pacman -R vim
```

👉 Removes **vim**, but leaves dependencies.

Remove configs and unused dependencies:

```bash
pacman -Rns vim
```

---

### Update the system

```bash
pacman -Syu
```

👉 Syncs repos and upgrades all installed packages.
(Arch equivalent of `apt update && apt upgrade`.)

---

### Search for a package

```bash
pacman -Ss firefox
```

👉 Finds packages related to **firefox**.

---

### Show package info

```bash
pacman -Si vim
```

👉 Displays version, dependencies, repo, and more.

---

### Query installed packages

```bash
pacman -Q vim    # Check if vim is installed
pacman -Q        # List all installed packages
```

---

## 🔎 Example Workflow

Suppose you want to install, verify, and then remove **htop**:

```bash
pacman -S htop       # Install
pacman -Q htop       # Verify installation
pacman -Rns htop     # Remove completely
```

---

## 📦 Pacman Command Cheat Sheet

### Everyday Commands

| Command                        | Description                                            | Example                       |
| ------------------------------ | ------------------------------------------------------ | ----------------------------- |
| `pacman -S <pkg>`              | Install a package                                      | `pacman -S neovim`            |
| `pacman -R <pkg>`              | Remove a package (dependencies remain if still needed) | `pacman -R firefox`           |
| `pacman -Rs <pkg>`             | Remove package + unused dependencies                   | `pacman -Rs gimp`             |
| `pacman -Rns <pkg>`            | Remove package + configs + deps                        | `pacman -Rns mysql`           |
| `pacman -Ss <keyword>`         | Search repositories                                    | `pacman -Ss docker`           |
| `pacman -Qs <keyword>`         | Search installed packages                              | `pacman -Qs python`           |
| `pacman -Qi <pkg>`             | Info about installed package                           | `pacman -Qi neovim`           |
| `pacman -Si <pkg>`             | Info about repo package (not installed)                | `pacman -Si nodejs`           |
| `pacman -U <file.pkg.tar.zst>` | Install local package                                  | `pacman -U ./pkg.pkg.tar.zst` |
| `pacman -Qe`                   | List explicitly installed packages                     | `pacman -Qe`                  |
| `pacman -Qdt`                  | List orphaned (unused) packages                        | `pacman -Qdt`                 |

---

### Troubleshooting & System Maintenance

| Command                        | Description                                                  | Example                         |
| ------------------------------ | ------------------------------------------------------------ | ------------------------------- |
| `pacman -Syu`                  | Update system (sync + refresh + upgrade)                     | `pacman -Syu`                   |
| `pacman -Syy`                  | Force refresh package databases                              | `pacman -Syy`                   |
| `pacman -D --asdeps <pkg>`     | Mark as dependency                                           | `pacman -D --asdeps python-pip` |
| `pacman -D --asexplicit <pkg>` | Mark as explicitly installed                                 | `pacman -D --asexplicit git`    |
| `pacman -Qk <pkg>`             | Verify package files (check for missing/corrupt files)       | `pacman -Qk glibc`              |
| `pacman -Sc`                   | Clean old cached packages (keep current/previous)            | `pacman -Sc`                    |
| `pacman -Scc`                  | Deep clean cache (⚠️ removes all cached files)               | `pacman -Scc`                   |
| `pacman -F <file>`             | Find which package owns a file (requires `pacman -Fy` first) | `pacman -F /usr/bin/vim`        |

---

## ⚙️ Pacman Configuration

File: **`/etc/pacman.conf`**

* `Color` → Enable color output
* `ParallelDownloads=5` → Speed up installs
* `SigLevel` → Package signature verification
* Repositories: `[core]`, `[extra]`, `[community]`, `[multilib]`

---

## 🌐 Arch User Repository (AUR)

The **AUR** is a community-driven repo containing PKGBUILDs (build scripts).
It provides access to software not in official repos.

### Manual Installation Workflow

```bash
git clone https://aur.archlinux.org/package_name.git
cd package_name
makepkg -si
```

---

## 🌟 AUR Helpers: yay & paru

Pacman manages official repos only. AUR helpers combine **Pacman + AUR** into one workflow.

| Helper     | Highlights                                      |
| ---------- | ----------------------------------------------- |
| **yay**    | Most popular, seamless Pacman + AUR integration |
| **paru**   | Rust-based, fast, more modern                   |
| **trizen** | Perl-based, lightweight                         |
| **pamac**  | GUI + CLI, often used in Manjaro                |

### Common yay/paru Commands

| Action             | yay Example         | paru Example         |
| ------------------ | ------------------- | -------------------- |
| Install package    | `yay -S <pkg>`      | `paru -S <pkg>`      |
| Update system      | `yay -Syu`          | `paru -Syu`          |
| Update AUR only    | `yay -Sua`          | `paru -Sua`          |
| Search packages    | `yay -Ss <keyword>` | `paru -Ss <keyword>` |
| Remove package     | `yay -R <pkg>`      | `paru -R <pkg>`      |
| Clean cache        | `yay -Sc`           | `paru -Sc`           |
| Selective upgrades | `yay -Y`            | `paru -Y`            |

Example:

```bash
yay -S neovim-nightly
paru -S neovim-nightly
```

---

## 🚨 Common Errors & Fixes

| Error                             | Cause                      | Fix                                                                            |
| --------------------------------- | -------------------------- | ------------------------------------------------------------------------------ |
| **Database is locked**            | Interrupted pacman process | `sudo rm /var/lib/pacman/db.lck`                                               |
| **Signature verification failed** | Outdated keyring           | `sudo pacman -Sy archlinux-keyring`                                            |
| **Partial upgrade**               | Updating single packages   | Always run `sudo pacman -Syu`                                                  |
| **Mirror out of sync**            | Bad or slow mirrors        | Use [Reflector](https://wiki.archlinux.org/title/Reflector) to refresh mirrors |

---

## 📚 Further Reading

* [Arch Wiki – Pacman](https://wiki.archlinux.org/title/Pacman)
* [Arch Wiki – AUR](https://wiki.archlinux.org/title/Arch_User_Repository)
* [Pacman Tips & Tricks](https://wiki.archlinux.org/title/Pacman/Tips_and_tricks)
