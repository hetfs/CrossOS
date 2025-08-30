---
id: 02-install-win
title: Install Windows 11
sidebar_position: 2
---

## **Prerequisites**

Before you begin, make sure you have the following:

1. **Windows 11 USB Installation Media**
   A bootable USB drive with the Windows 11 installation files. You can create one using Microsoft’s [Media Creation Tool](https://www.microsoft.com/software-download/windows11) on another Windows PC.

2. **A Valid Windows 11 Product Key**
   If your device previously had a valid license, Windows will usually reactivate automatically. Still, it’s best to keep your key available.

3. **Backup Your Data (Critical)**
   Installing a new OS will erase all data on the selected drive. Back up important files to an external hard drive or a cloud service before proceeding.

---

## **Creating the Bootable USB Drive with Ventoy**

Ventoy offers a versatile approach compared to traditional media creation tools. Instead of flashing a single ISO, it makes the USB drive itself bootable and lets you copy multiple ISO files to it like normal files. At boot, you can choose which one to install.

1. **Download Ventoy:** From the official site: [https://www.ventoy.net/en/download.html](https://www.ventoy.net/en/download.html). Download the Windows package (e.g., `ventoy-1.0.XX-windows.zip`).
2. **Insert your USB drive** into the computer.
3. **Extract the Ventoy ZIP file** into a folder.
4. **Run `Ventoy2Disk.exe`** from the extracted folder.
5. Under **Device**, select your USB drive. ⚠️ **Double-check—you will erase all data on it.**
6. Leave the defaults:
   * **Partition Style:** GPT (recommended for modern UEFI systems).
   * No need to adjust other options for a Windows 11 installer.
7. Click **Install**.
8. Confirm the warnings that all data will be erased.
9. Wait for completion. You should see **"Ventoy installation completed successfully"**.
10. **Copy your Windows 11 ISO** to the new `Ventoy` partition on your USB drive (appears in File Explorer).

✅ Done! Your USB drive can now boot Windows 11. You can also add other ISO files later without reformatting.

---

## **Step-by-Step Installation Guide**

### **Step 1: Boot from the USB Drive**

1. Plug in your Windows 11 USB drive.
2. Restart the computer.
3. Access the **Boot Menu** or **BIOS/UEFI Setup** by pressing the right key at startup. Common keys:
   * **F12** – Dell, Lenovo, HP
   * **F10** – HP
   * **F11** – MSI, Asus
   * **F8** – Some Asus boards
   * **ESC** – Many laptops (then F9 for Boot Menu)
   * **F2** or **DEL** – BIOS/UEFI Setup
4. From the Boot Menu, select your USB drive (often shown as **UEFI: USB Flash Drive**) and press **Enter**.
   *If you entered BIOS/UEFI, set the USB drive as the first boot device, save changes (**F10**), and exit.*

---

### **Step 2: Begin Windows Setup**

5. The system will boot into the Windows installer.
6. Select your **Language**, **Time & currency format**, and **Keyboard method** → **Next**.
7. Click **Install now**.

---

### **Step 3: Enter Product Key & Accept License**

8. Enter your **product key** or click **I don’t have a product key** (if your device had a prior license, Windows will likely auto-activate).
9. Accept the **license terms** → **Next**.

---

### **Step 4: Choose Installation Type**

10. Select:
   * **Upgrade: Keep files, settings, and apps** *(disabled when booting from USB)*
   * **Custom: Install Windows only (advanced)** → **Choose this option**

---

### **Step 5: Partition & Format the Drive**

11. Choose where to install Windows:
   * **Fresh install (wipe everything):** Select each partition on your target drive and click **Delete** until only **Unallocated Space** remains. Select it → **Next**. Windows will create required partitions.  
   * **Keep a data partition:** Format only the primary partition (usually the largest). This erases it but keeps others intact. ⚠️ Make sure you pick the correct one.

12. After selecting your target partition, click **Next**.

---

### **Step 6: Installation Process**

13. Windows will copy files, install features, and apply updates. This takes several minutes and includes multiple restarts.
   ⚠️ **Do not remove the USB drive until setup finishes.**

---

### **Step 7: Out-of-Box Experience (OOBE)**

14. After the final reboot, configure: **Region**, **Keyboard layout**, and **Wi-Fi**.
15. If you prefer a local account instead of a Microsoft account, bypass the requirement:
   * At the “Let’s connect you to a network” screen, press **Shift + F10**.
   * In the command prompt, type:
     ```
     OOBE\BYPASSNRO
     ```
   * Press **Enter** → PC reboots.
   * Repeat setup until the network screen shows **I don’t have internet** → select it.
   * Click **Continue with limited setup** → create a local username & password.

16. Finish setup: user name, password, security questions, privacy settings.

---

### **Step 8: Final Setup**

17. Windows completes configuration and loads the desktop.
18. Post-installation tasks:
   * **Install drivers:** Windows Update covers most, but check your PC/motherboard manufacturer’s site for GPU, chipset, or special drivers.
   * **Run Windows Update:** Go to **Settings > Windows Update** → install all updates.
   * **Install your apps:** Browser, utilities, games, etc.

🎉 Your Windows 11 installation is complete! You may now safely remove the USB drive.
````

