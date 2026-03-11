# TWRP Recovery for Motorola Edge 50 5G (tank)

This guide walks you through installing TWRP recovery on the **Motorola Edge 50 5G** (codenamed **tank**, model **XT2407-2**) using fastboot. If you’ve never flashed a custom recovery before, don’t worry — we’ll go step by step.

---

## Download

The TWRP image is too large for GitHub, so it’s hosted on Google Drive:

- **[Download twrp-xt2407.img](https://drive.google.com/file/d/1Oc7fwsvbiLOTXBcuLF5RO0ykv5ctac_Z/view?usp=sharing)** (Google Drive)

Download the file, then continue with the steps below.

---

## What you need

- **Motorola Edge 50 5G** (XT2407-2 / tank)
- **USB cable** that supports data (not charge-only)
- **Computer** with Windows, Linux, or macOS
- **TWRP image** — [download from the link above](#download) (`twrp-xt2407.img`)
- **ADB and Fastboot** installed on your computer (part of [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools))

---

## Before you start

1. **Unlock the bootloader**  
   Your device must have an unlocked bootloader. If it’s still locked, use Motorola’s official unlock process first. Flashing recovery on a locked bootloader will fail or can brick the device.

2. **Back up your data**  
   Unlocking and flashing can wipe data. Back up anything important before continuing.

3. **Charge the phone**  
   Make sure the battery is at least 50–60% so it doesn’t die during flashing.

4. **Enable USB debugging** (optional but useful)  
   In **Settings → About phone**, tap **Build number** 7 times to enable Developer options. Then go to **Settings → Developer options** and turn on **USB debugging**.

---

## Install Android Platform Tools (ADB / Fastboot)

### Windows

- Download [Platform Tools for Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip), extract the zip, and open a Command Prompt or PowerShell in that folder.  
- Or add the folder to your PATH so you can run `adb` and `fastboot` from anywhere.

### Linux

```bash
# Debian/Ubuntu and derivatives
sudo apt update
sudo apt install android-tools-adb android-tools-fastboot
```

On other distros, use your package manager or download the platform-tools zip from the link above and run `adb`/`fastboot` from the extracted folder.

### macOS

```bash
brew install android-platform-tools
```

Or download the platform-tools zip for macOS from the same link and use the binaries from the extracted folder.

---

## Flash TWRP via Fastboot

### Step 1: Put the image where you can find it

- [Download](https://drive.google.com/file/d/1Oc7fwsvbiLOTXBcuLF5RO0ykv5ctac_Z/view?usp=sharing) `twrp-xt2407.img` if you haven’t already, then move or copy it to a folder you’ll use in the terminal (e.g. `Downloads` or a dedicated folder).  
- Remember the full path to that folder — you’ll `cd` there in the next step.

### Step 2: Boot into Fastboot mode

1. Power off the phone completely.
2. Hold **Volume Down** and press **Power** until the Fastboot screen appears (usually says “Fastboot” or shows a robot with an open panel).

You can also get there from Android:

- With USB debugging on:  
  `adb reboot bootloader`

### Step 3: Connect the phone and check the connection

1. Connect the phone to the computer with the USB cable.
2. In a terminal/command prompt, run:

```bash
fastboot devices
```

You should see your device’s ID. If nothing appears, try another USB port or cable, reinstall/update drivers (Windows), or check that USB debugging is allowed on the phone.

### Step 4: Flash the recovery image

In the terminal, go to the folder where `twrp-xt2407.img` is, then run:

```bash
fastboot flash recovery twrp-xt2407.img
```

Wait until you see something like “Finished” or “OKAY”. Do not unplug or power off during this.

### Step 5: (Recommended) Boot once into TWRP without overwriting it

On many Motorola devices, the stock ROM can overwrite recovery on the next normal boot. To avoid that and enter TWRP right after flashing:

```bash
fastboot boot twrp-xt2407.img
```

This boots once from the image without writing it again. You can then use TWRP to flash a root solution (e.g. Magisk) that helps preserve TWRP on future reboots, if you want to keep custom recovery permanently.

Alternatively, you can reboot with:

```bash
fastboot reboot
```

Then immediately hold **Volume Up** (or the key combo your device uses) when the Motorola logo appears to boot into recovery. Combo can vary; check device-specific guides if needed.

---

## Leaving Fastboot

- To reboot the phone from fastboot:  
  `fastboot reboot`  
- To reboot into recovery:  
  `fastboot reboot recovery`

---

## If something goes wrong

- **“fastboot: command not found”**  
  Install Android Platform Tools and make sure `fastboot` is in your PATH, or run it from the folder where you extracted the tools.

- **No device in `fastboot devices`**  
  Try another cable/port, install/update USB drivers (Windows), and on the phone accept the “Allow USB debugging?” prompt if it appears.

- **“FAILED (remote: not allowed)” or similar**  
  The bootloader is likely still locked. Unlock it via Motorola’s official method before flashing.

- **Bootloop or black screen**  
  Don’t panic. Boot back into fastboot (Volume Down + Power), then reflash the recovery or flash the stock boot/recovery from an official firmware package for your exact model (XT2407-2).

---

## File

| File               | Description                    |
|--------------------|--------------------------------|
| `twrp-xt2407.img`  | TWRP recovery image for tank (XT2407-2). [Download from Google Drive](https://drive.google.com/file/d/1Oc7fwsvbiLOTXBcuLF5RO0ykv5ctac_Z/view?usp=sharing) (not hosted on GitHub due to file size). |

---

*This recovery is built for the Motorola Edge 50 5G (tank, XT2407-2). Flashing custom software has risks; you’re responsible for your device and data. When in doubt, double-check your model and follow official or trusted sources for your region.*
