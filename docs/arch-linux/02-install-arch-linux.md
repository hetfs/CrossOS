---
id: 02-install-arch-linux
title: Installing Arch Linux
description: Beginner-friendly manual Arch Linux install guide with full disk encryption, LVM, and GRUB.
sidebar_position: 2
---

# 🐧 Installing Arch Linux

*Lightweight · Flexible · Cutting-Edge · Customizable · Maximum Control*

Arch Linux is one of the most powerful rolling release distributions, but installing it can be challenging.
You’ll start with a **clean slate** no bloat, no assumptions and build your ideal environment from the ground up.

This guide covers both the **guided installer** and the **manual method** with full disk encryption, LVM, and GRUB.

> *"Simplicity is the ultimate sophistication."*  Arch Philosophy

---

## 🧩 Why Choose Arch?

| Feature | Benefit | Best For |
| --- | --- | --- |
| **Rolling Release** | Always-current software stack | Early adopters |
| **Minimal Base** | Resource-efficient, no clutter | Performance enthusiasts |
| **Pacman + AUR** | 80,000+ packages (official + AUR) | Developers & power users |
| **DIY Approach** | Complete system ownership | Tinkerers & learners |

---

## 🛠️ Installation Pathways

### 🔰 1. Beginner-Friendly (`archinstall`)

```bash
archinstall  # Guided TUI installer
````

* **Features**: Auto-partitioning • Filesystem selection • Preconfigured DEs
* **Perks**: Driver auto-detection • Secure defaults • Post-install scripts

> *Perfect for first-timers or quick deployments.*

---

### 🧰 2. Manual Installation

The manual method offers **maximum control**: encryption, LVM, and a handcrafted bootloader.

```bash
fdisk /dev/nvme0n1  # Direct partition control
```

* **Security**: Full LUKS encryption • Secure Boot ready
* **Storage**: Flexible LVM volumes (ext4/Btrfs)
* **Customization**: Minimal package set • Manual GRUB setup

> *For users who want total ownership of their system.*

---

### 🏗️ Build Targets

* **Secure Foundation**: LUKS-encrypted physical volume
* **Logical Structure**: LVM-managed `/`, `/home`, and swap
* **Boot Integrity**: Hardened GRUB + kernel parameters
* **Minimal Core**: Only essential packages

> 💡 **Pro Tip**: Keep configs versioned with [dotfiles](https://dotfiles.github.io/) for reproducibility.

---

## 🚀 Prerequisites

* ✅ Boot in **UEFI mode**
* ✅ Stable **internet connection**
* ✅ **Full backup** of important data
* ✅ Latest Arch ISO: [Download here](https://archlinux.org/download)
* ✅ Verified ISO signature: [How to verify](https://wiki.archlinux.org/title/Installation_guide#Verify_signature)
* ✅ USB installer via [Ventoy](https://github.com/ventoy/Ventoy) or:

```bash
sudo dd bs=4M if=archlinux.iso of=/dev/sdX status=progress oflag=sync
```

> 💡 Replace `/dev/sdX` with your USB device path.

---

## 1️⃣ Boot Environment Setup

Prepare the live environment after booting from the USB:

```bash
# ✅ Verify UEFI mode
ls /sys/firmware/efi/efivars && echo "UEFI mode detected"

# 🧭 Set keyboard layout (if needed)
localectl list-keymaps
loadkeys us   # Replace `us` with your layout, e.g. `de`, `fr`
setfont ter-123b

# 🕒 Sync system clock
timedatectl set-ntp true

# Check firmware platform size
cat /sys/firmware/efi/fw_platform_size
```

---

## 2️⃣ Network Configuration

* **Ethernet**: Works out of the box
* **Wi-Fi**: Configure with `iwctl`

## 📶 Identify Your Wi-Fi Device

```bash
ip addr show
```

Look for `wlan0`, `wlp2s0`, or similar.

## 📡 Connect with `iwctl`

```bash
# Launch iwctl shell
iwctl
```

```bash
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect "YourNetwork" --passphrase "YourPassphrase"
[iwd]# exit
```

### ⚙️ Notes

* Replace **`wlan0`** with your actual device:

  ```bash
  iwctl device list
  ```
* WPA2/WPA3 handled automatically by `--passphrase`.
* For SSIDs with spaces, wrap in quotes (`"Your Network"`).

### ⚡ One-Liner Connection

```bash
iwctl --passphrase="YourPassphrase" station wlan0 connect "NetworkName"
```

### ✅ Verify Connection

```bash
ip addr show wlan0
ping -c 3 archlinux.org
```

> 💡 **Pro Tip**: In `iwctl`, hit **TAB** after partially typing the SSID to auto-complete.

---

## 3️⃣ Disk Partitioning

### 🧭 Step 1: Identify Your Disk

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

> 💡 Choose the disk with no mounted partitions (e.g., `/dev/nvme0n1`, `/dev/sda`).

### 💽 Step 2: Open `fdisk` to Partition the Disk

We’ll use **`fdisk`**, a command-line tool to create and manage partitions.
Replace `/dev/nvme0n1` with the correct name of your disk (you can confirm it with `lsblk`).

```bash
fdisk /dev/nvme0n1
```

---

### ✏️ Step 3: Create a New Partition Layout

⚠️ **Warning:** This process will **erase everything** on the selected disk. Make sure you’ve backed up your data before proceeding.

---

### 🧼 1. Wipe the Disk and Create a New GPT Table

This resets the partition table to use **GPT** (modern and recommended for UEFI systems).

```bash
Command: g   # [Enter]
```

---

### 📂 2. Create Partition 1 – EFI System (1 GB)

The **EFI partition** is required for UEFI boot. Format will be FAT32.

```bash
Command: n            # [Enter]
Partition number: 1   # [Enter]
First sector:         # [Enter] (accept default)
Last sector: +1G      # [Enter]
```

---

### 🔁 3. Create Partition 2 – Swap (1 GB)

Swap space acts as an overflow for system memory (RAM).

```bash
Command: n            # [Enter]
Partition number: 2   # [Enter]
First sector:         # [Enter] (accept default)
Last sector: +1G      # [Enter]
```

---

### 📦 4. Create Partition 3 – Root (Remaining Space)

The **root partition** (`/`) holds your operating system and files.

```bash
Command: n            # [Enter]
Partition number: 3   # [Enter]
First sector:         # [Enter] (accept default)
Last sector:          # [Enter] (use all remaining space)
```

---

### 🛠️ 5. Set Partition Types

By default, `fdisk` assigns partitions as "Linux filesystem."
We’ll adjust them for proper roles:

```bash
Command: t            # [Enter]
Partition number: 1   # [Enter]
Hex code: 1           # EFI System (EF00)
```

```bash
Command: t            # [Enter]
Partition number: 2   # [Enter]
Hex code: 19          # Linux Swap (8200)
```

```bash
Command: t            # [Enter]
Partition number: 3   # [Enter]
Hex code: 44          # Linux Root (8304)
```

---

### 🔍 6. Review the Partition Table

Always check your work before writing changes.

```bash
Command: p   # [Enter]
```

Look for something like:

| Partition      | Size      | Type       | Purpose           |
| -------------- | --------- | ---------- | ----------------- |
| /dev/nvme0n1p1 | 1 GB      | EFI System | UEFI boot (FAT32) |
| /dev/nvme0n1p2 | 1 GB      | Linux Swap | Swap space        |
| /dev/nvme0n1p3 | Remaining | Linux Root | Root filesystem   |

---

✅ Once everything looks correct, save the changes:

```bash
Command: w   # [Enter]
```

This writes the new partition table to disk.

---

## 4️⃣ Encryption & LVM Setup

```bash
# --- Format EFI & Boot Partitions ---
mkfs.fat -F32 /dev/nvme0n1p1       # Format EFI System Partition (required for UEFI boot)
mkfs.ext4 /dev/nvme0n1p2           # Format /boot partition with ext4

# --- Encrypt the main partition for LVM ---
cryptsetup luksFormat /dev/nvme0n1p3   # Initialize LUKS encryption on partition 3
cryptsetup open /dev/nvme0n1p3 lvm     # Unlock and map it as /dev/mapper/lvm

# --- Set up LVM inside the encrypted container ---
pvcreate /dev/mapper/lvm                # Create a physical volume on the encrypted device
vgcreate volgroup0 /dev/mapper/lvm      # Create a volume group named "volgroup0"

# --- Create logical volumes ---
lvcreate -L 30G volgroup0 -n lv_root    # Root filesystem logical volume (30 GB)
lvcreate -L 250G volgroup0 -n lv_home   # Home directory logical volume (fixed 250 GB)
```

🔑 Notes (Arch way)
* vg0 → short volume group name, easier to type than volgroup0.
* -L → fixed size (e.g. 250G).
* -l 100%FREE → takes all remaining space.
* Keep /boot outside encryption so GRUB can read it.
* -n lv_home → names the logical volume "lv_home".

---

## 5️⃣ Filesystems & Mounting

```bash
# Format volumes
mkfs.ext4 /dev/volgroup0/lv_root
mkfs.ext4 /dev/volgroup0/lv_home

# Mount structure
mount /dev/volgroup0/lv_root /mnt
mkdir /mnt/boot && mount /dev/nvme0n1p2 /mnt/boot
mkdir /mnt/home && mount /dev/volgroup0/lv_home /mnt/home
```

---

## 6️⃣ Base System Installation

```bash
pacstrap /mnt base base-devel linux linux-headers
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

---

## 7️⃣ System Configuration

**Timezone & Locale**

```bash
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
hwclock --systohc
vim /etc/locale.gen   # Uncomment en_US.UTF-8
locale-gen
```

**User Setup**

```bash
passwd                     # Root password
useradd -m -G wheel -s /bin/bash username
passwd username
visudo   # Uncomment: %wheel ALL=(ALL:ALL) ALL
```

---

## 8️⃣ Bootloader & Initramfs

**Initramfs**

```bash
vim /etc/mkinitcpio.conf  # Add encrypt lvm2 to HOOKS
mkinitcpio -P
```

**GRUB**

```bash
mkdir /boot/EFI && mount /dev/nvme0n1p1 /boot/EFI
echo 'GRUB_CMDLINE_LINUX="cryptdevice=/dev/nvme0n1p3:volgroup0"' >> /etc/default/grub
grub-install --target=x86_64-efi --efi-directory=/boot/EFI --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

---

## 9️⃣ Essential Packages

Now that you are inside your new system (`arch-chroot /mnt`), install the core packages required for:

* Bootloader (GRUB + EFI support)
* LVM and encryption support
* Networking & system utilities
* CPU microcode updates
* Desktop Environment (GNOME in this case)
* GPU drivers (optional, depending on hardware)

---

### 📦 1. Base Essentials

```bash
pacman -S grub efibootmgr lvm2 \
           networkmanager sudo vim \
           base-devel git openssh
```

* **grub + efibootmgr** → Bootloader and EFI entry manager
* **lvm2** → Needed for our encrypted LVM setup
* **networkmanager** → For networking (Wi-Fi + Ethernet)
* **sudo** → Allow non-root users to elevate privileges
* **vim** → Text editor (swap for nano if preferred)
* **base-devel** → Required for AUR packages later
* **git** → Version control and needed for dotfiles / AUR helpers
* **openssh** → SSH client/server

---

### 🔧 2. CPU Microcode

**Highly recommended** to install CPU microcode updates before generating initramfs.

```bash
pacman -S intel-ucode   # For Intel CPUs
pacman -S amd-ucode     # For AMD CPUs
```

💡 Only install the one that matches your CPU.

---

### 🎮 3. GPU Drivers

Install drivers depending on your GPU vendor:

* **NVIDIA Proprietary**:

  ```bash
  pacman -S nvidia nvidia-utils
  ```
* **AMD (open source, included in kernel)**:

  ```bash
  pacman -S mesa
  ```
* **Intel integrated graphics**:

  ```bash
  pacman -S mesa
  ```

---

### 🖥️ 4. Desktop Environment (GNOME Example)

```bash
pacman -S gnome gnome-tweaks gnome-shell-extensions
```

* **gnome** → Full GNOME desktop
* **gnome-tweaks** → For theme and UI tweaks
* **gnome-shell-extensions** → Extra customization

---

### 🔊 5. Audio Stack (PipeWire)

Arch defaults to **PipeWire** (modern replacement for PulseAudio).

```bash
pacman -S pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber
```

---

### ⚙️ 6. Enable Core Services

After installing packages, enable essential services:

```bash
systemctl enable NetworkManager
systemctl enable gdm             # GNOME Display Manager
systemctl enable sshd            # Optional: only if you need SSH
```

---

### 🚀 Order of Operations (Summary)

Inside chroot:

```bash
# 1. Essentials
pacman -S grub efibootmgr lvm2 networkmanager sudo vim base-devel git openssh

# 2. CPU Microcode (pick one)
pacman -S intel-ucode   # Intel
pacman -S amd-ucode     # AMD

# 3. GPU Drivers (pick based on hardware)
pacman -S nvidia nvidia-utils    # NVIDIA
pacman -S mesa                   # Intel/AMD

# 4. Desktop (GNOME example)
pacman -S gnome gnome-tweaks gnome-shell-extensions

# 5. Audio
pacman -S pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber

# 6. Enable services
systemctl enable NetworkManager
systemctl enable gdm
systemctl enable sshd   # optional
```

---

## 🔟 Enable Services & Reboot

Once everything is installed and configured, exit the chroot, unmount all partitions, and reboot into your new Arch Linux system:

```bash
exit                       # Leave the chroot environment
umount -R /mnt             # Recursively unmount all mounted partitions
reboot                     # Reboot into the freshly installed system
```

---

## 🎉 Post-Installation

Congratulations you’ve got a working Arch system! 🎊

### ✅ What to Do Next

* **Login to GNOME** via **GDM** and complete your desktop setup.

* **Verify encrypted partitions** are active and mounted:

  ```bash
  lsblk -f
  ```

  This will show your `cryptlvm → vg0-root / vg0-home / vg0-var` mappings.

* **Install additional packages** with `pacman` as needed:

  ```bash
  sudo pacman -S firefox neofetch htop
  ```

### 🔧 Troubleshooting

If your system fails to boot:

1. Boot again from the **Arch ISO USB**.

2. Mount your partitions and `arch-chroot` into the system.

3. Regenerate initramfs and GRUB configuration:

   ```bash
   mkinitcpio -P
   grub-mkconfig -o /boot/grub/grub.cfg
   ```

4. Reboot and try again.
