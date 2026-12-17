# hakiOS (iOS 16.5) for Samsung Galaxy A80 (`SM-A805F` / `r1q`)

An experimental port of **hakiOS (iOS 16.5)** for the **Samsung Galaxy A80 (`SM-A805F` / `r1q`)**, powered by the Qualcomm Snapdragon 730G (`SM7150`), using the **mu_silicium** (Project Mu) UEFI bootloader and **XNULOADER v3**.

> **Disclaimer:** This project is strictly **experimental** and **not intended for daily use**. Unlocking the bootloader, flashing unsigned images, and booting experimental kernels carry inherent risks (including bootloops or permanent data loss). Back up all important data before proceeding. **Do this at your own risk.**

## Table of Contents

* [Device Specifications](#device-specifications)

* [Feature Status](#feature-status)

* [Known Issues & Technical Notes](#known-issues--technical-notes)

* [Prerequisites](#prerequisites)

* [Installation & Flashing Guide](#installation--flashing-guide)

* [Booting Guide (`HakiOS Launcher.exe`)](#booting-guide-hakios-launcherexe)

* [Exiting & Returning to Android](#exiting--returning-to-android)

* [Troubleshooting](#troubleshooting)

* [Changelog](#changelog)

* [Acknowledgements](#acknowledgements)

## Device Specifications

| Specification | Detail | 
| ----- | ----- | 
| **Device** | Samsung Galaxy A80 (`SM-A805F` / `r1q`) | 
| **SoC** | Qualcomm Snapdragon 730G (`SM7150`) | 
| **CPU** | Octa-core (booting at max `bootcpu=6 cpus=6` with 2.2 GHz Gold cores) | 
| **GPU** | Adreno 618 (clocked up to 650 MHz via `adreno_speed=6`) | 
| **RAM** | 8 GB (used to host `system.apfs` ramdisk) | 
| **Target OS** | hakiOS (iOS 16.5) | 
| **Boot Stack** | UEFI `mu_silicium` + `XNULOADER v3` | 
| **Launcher** | `HakiOS Launcher.exe` (Windows) | 

## Feature Status

| Category / Component | Status | Notes | 
| ----- | ----- | ----- | 
| **Boot to Home Screen** | ✅ Working | Boots from RAM (`system.apfs`) in \~45–60 seconds | 
| **CPU Multi-Core** | ✅ Working | Max `bootcpu=6 cpus=6` (2.2 GHz Gold cores enabled) | 
| **GPU Acceleration (Adreno 618)** | ✅ Working | `UCHE_GMEM_RANGE` fix enabled, clocked at `adreno_speed=6` (650 MHz) | 
| **Cold-Boot TrustZone (TZ)** | ✅ Fixed | Resolved `SCM_PAS_SHUTDOWN` hang before zap shader load | 
| **Wallpapers & Widgets** | ✅ Working | Fixed by rebuilding `root.apfs` with `GL=1 REST=1` (`chronod` & `posterboardservices`) | 
| **Touchscreen** | ✅ Working | Touch input, scrolling, and swiping functional | 
| **Buttons (Volume / Power)** | ✅ Working | All physical hardware buttons functional | 
| **USB (PC Connection)** | ✅ Working | Functional for `xnuloader` upload; can be disconnected post-boot (24h timeout) | 
| **Display & Framebuffer** | ⚠️ Partial | Renders properly; screen tearing occurs due to single-buffer `MiniIOMobileFramebuffer` | 
| **Hardware TE VSync (`fb_te=1`)** | 🚫 Disabled | TLMM NORTH GPIO 10 (`mdp_vsync`) introduced jitter; currently set to `fb_te=0` | 
| **Battery / Charging Indicator** | ❓ Untested | Not yet verified in hakiOS | 
| **Sensors (Gyro / Accel / Proximity)** | ❓ Untested | Not yet verified in hakiOS | 
| **Vibration / Haptics** | ❓ Untested | Not yet verified in hakiOS | 
| **Cellular (SIM / Calls / Data)** | ⏳ Coming Soon | Pending implementation | 
| **Wi-Fi** | ⏳ Coming Soon | Pending implementation | 
| **Bluetooth** | ⏳ Coming Soon | Pending implementation | 
| **Audio (Speaker / Mic / Earpiece)** | ⏳ Coming Soon | Pending implementation | 
| **Camera (Main / Rotating Mechanism)** | ⏳ Coming Soon | Pending implementation | 
| **GPS / Location** | ⏳ Coming Soon | Pending implementation | 
| **NFC** | ⏳ Coming Soon | Pending implementation | 
| **Biometrics (Under-Display Fingerprint)** | ⏳ Coming Soon | Pending implementation | 

## Known Issues & Technical Notes

1. **Screen Tearing:** Noticeable during fast scrolling or swiping. This is a known limitation of the UEFI single-buffer framebuffer (`MiniIOMobileFramebuffer`) in hakiOS.

2. **UI Stuttering (Resolved):** Earlier builds booted with `bootcpu=5 cpus=5` (Silver 1.8 GHz cores only) and `fb_te=1`, causing jitter. Fixed by switching to `bootcpu=6 cpus=6`, setting `fb_te=0`, and clocking the GPU to `adreno_speed=6` (650 MHz).

3. **Missing Wallpapers & Widgets (Resolved):** Building `root.apfs` with `GL=1` alone omits 382 on-demand iOS daemons (`chronod`, `posterboardservices`, etc.). Rebuilding with `GL=1 REST=1` resolves this.

4. **Hypervisor Reset on MDSS Probe:** Directly probing MDSS `CTL/PP0` registers triggers a hypervisor reset. TE counter reads are only safe via the `INTF1` block (`0xae6c800`) or GPIO `TLMM NORTH 10`.

5. **CPU Core Limit:** Passing `bootcpu=7` triggers a `no-such-core` error on the Galaxy A80. The maximum valid configuration is `bootcpu=6 cpus=6`.

## Prerequisites

Before you start, make sure you have:

* **Samsung Galaxy A80 (`SM-A805F` / `r1q`)** with an **unlocked bootloader**.

* **Windows PC (10/11)** with a reliable USB-C data cable.

* **Samsung USB Drivers** and **Odin** (for flashing the UEFI image to `recovery` or `boot` partition) OR a working custom recovery (e.g., **TWRP**).

* **Releases files** from this repository:

  * `mu_silicium` / `XNULOADER v3` bootable image (`.img` or `.tar` for Odin).

  * `HakiOS Launcher.exe`.

  * Required kernel and ramdisk files (`system.apfs`, `root.apfs`, etc.).

* At least **50% battery** on the device.

> **Important Note:** Unlocking the bootloader on Samsung devices will **wipe all user data** and trip **Knox (0x1)** permanently.

## Installation & Flashing Guide

### Step 1: Unlock the Bootloader (Skip if already unlocked)

1. Go to **Settings → About phone → Software information** and tap **Build number** 7 times to enable Developer Options.

2. Go to **Settings → Developer options** and enable **OEM unlocking**.

3. Power off the device completely.

4. Hold **Volume Up + Volume Down** simultaneously while plugging the USB cable into your PC to enter **Download Mode**.

5. Long-press **Volume Up** to unlock the bootloader and confirm the factory reset.

### Step 2: Flash `mu_silicium` / `XNULOADER v3`

You can flash the UEFI/XNULOADER image via  **Odin**.

1. Boot the device into **Download Mode** (`Volume Up + Volume Down` + plug USB).

2. Open **Odin** on your Windows PC.

3. Click the **AP** button and select the `SiliciumA80.tar` 

4. In the **Options** tab, make sure **Auto Reboot** is **unchecked** (optional, recommended if you want to boot straight into `xnuloader`).

5. Click **Start** and wait for the green **`PASS!`** message.

## Booting Guide (`HakiOS Launcher.exe`)

### Step 1: Enter `xnuloader` Mode

1. Connect the Galaxy A80 to your PC via USB.

2. Power on or restart the device while holding **Volume Up + Power**.

3. Keep holding until the blue **`== XNULOADER v3 ==`** screen appears.

4. Wait approximately **5 seconds** for Windows to detect the device.

### Step 2: Launch hakiOS (iOS 16.5)

1. Run **`HakiOS Launcher.exe`** on your Windows PC.

2. Choose the boot mode:

   * **Cold Start (RAM is empty / first boot after restart):** Select the option to upload `system.apfs`. This takes approximately **1.5–2.5 minutes** and only needs to be done once per reboot cycle.

   * **Warm Start (`system.apfs` is already in RAM):** Skip the upload step for a fast boot (\~**5 seconds**).

3. Wait **45–60 seconds** until the **iOS 16.5 Home Screen** appears.

4. Once inside the Home Screen, you may safely disconnect the USB cable (the session timeout is 24 hours).

## Exiting & Returning to Android

* **Return to `xnuloader` (keeps `system.apfs` in RAM):** Use the stop/return option inside **`HakiOS Launcher.exe`**.

* **Reboot to Android:** Use the reboot option inside **`HakiOS Launcher.exe`**, or hold **Volume Down + Power for 7 seconds** on the device to force a restart back into Android.

## Troubleshooting

| Issue | Possible Cause | Solution | 
| ----- | ----- | ----- | 
| Device not detected by `HakiOS Launcher.exe` | Missing drivers or cable issue | Reinstall Samsung/USB drivers, try a different USB port/cable, and wait \~5 seconds on the blue `== XNULOADER v3 ==` screen. | 
| Hangs or resets during cold boot | Old kernel without TZ fix | Ensure you are using the latest kernel with the SM7150 `SCM_PAS_SHUTDOWN` cold-boot TrustZone fix. | 
| Wallpapers or widgets are missing | `root.apfs` built without `REST=1` | Use the `root.apfs` image built with `GL=1 REST=1` so `chronod` and `posterboardservices` are included. | 
| UI feels choppy or sluggish | Running on fewer cores or `fb_te=1` | Ensure boot args use `bootcpu=6 cpus=6 fb_te=0 adreno_speed=6`. | 
| `no-such-core` error on boot | `bootcpu=7` passed | Change `bootcpu` to `6` (`bootcpu=6 cpus=6`). | 

## Changelog

* **Dedicated Launcher (`HakiOS Launcher.exe`):** Replaced standalone batch scripts with a Windows executable launcher for booting, stopping, and managing the device.

* **Rootfs Rebuild (`GL=1 REST=1`):** Re-included 382 on-demand iOS daemons (`chronod`, `posterboardservices`, etc.) to restore wallpapers and widgets under GPU acceleration.

* **Cold-Boot TrustZone Fix:** Fixed a hang on SM7150 TrustZone caused by calling `SCM_PAS_SHUTDOWN` before the zap shader is loaded.

* **GPU & CPU Tuning:**

  * Enabled `UCHE_GMEM_RANGE` fix for Adreno 618.

  * Increased GPU frequency to 650 MHz (`adreno_speed=6`).

  * Restored CPU configuration to `bootcpu=6 cpus=6`.

* **TE VSync Adjustment:** Disabled `fb_te=1` (`fb_te=0`) to eliminate added UI jitter; TE pulse monitoring tested via TLMM NORTH GPIO 10 (`mdp_vsync`).

## Acknowledgements

* [mu_silicium / Project Mu](https://github.com/Project-Silicium/Mu-Silicium) for Snapdragon ARM64 UEFI support.

* The **hakiOS** project and all contributors.
