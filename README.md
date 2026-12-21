<a id="readme-top"></a>

<div align="center">

<img src="theme/jambu.png?v=2" alt="Jambu Logo" width="180" />

# Jambu Dual Boot

### *Universal, Safe, Sumi-e Ink-Themed UEFI Boot Selector for Linux & Windows*

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/LANG-ENGLISH-0969DA?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English" /></a>
  &nbsp;
  <a href="README.pt-BR.md"><img src="https://img.shields.io/badge/LANG-PORTUGU%C3%8AS%20(BR)-24292F?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Português (BR)" /></a>
</p>

[![CI](https://github.com/luci-jr/jambu-dual-boot/actions/workflows/ci.yml/badge.svg)](https://github.com/luci-jr/jambu-dual-boot/actions/workflows/ci.yml)
[![Linux Multi-Distro](https://img.shields.io/badge/OS-Linux%20Multi--Distro-E95420?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/luci-jr)
[![Windows 10/11](https://img.shields.io/badge/OS-Windows%2010%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://microsoft.com)
[![Resolution](https://img.shields.io/badge/Resolution-Full%20HD%20%7C%20Ultrawide-8A2BE2?style=for-the-badge&logo=target&logoColor=white)](#)
[![Boot Guard](https://img.shields.io/badge/Boot--Guard-Protected-success?style=for-the-badge&logo=shield&logoColor=white)](#)
[![Engine](https://img.shields.io/badge/Engine-rEFInd%200.14.2-orange?style=for-the-badge)](https://www.rodsbooks.com/refind/)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

</div>

---

> **Universal Compatibility:** Works natively with **Windows 10/11** and modern Linux distributions (**Ubuntu**, **Fedora**, **CachyOS**, **Arch Linux**, **Linux Mint**, **Pop!_OS**, **Debian**).

---

## Quick Navigation

| Section | Focus |
| :--- | :--- |
| [Why Jambu Dual Boot?](#why) | Replacing dated GRUB screens with calm Sumi-e design |
| [Engineering Pillars](#pillars) | Safe UEFI handoff, Boot Guard, `timeout 0`, ESP isolation |
| [Project Structure](#structure) | Scripts, configs, and Sumi-e visual assets |
| [Usage](#usage) | Safe preview (QEMU VM / Web / Live USB), install, and uninstall |
| [Author](#author) | Profile and links |

---

<a id="why"></a>
## Why Jambu Dual Boot?

If you dual-boot Linux and Windows every day, you know the pain of stock GRUB:

- **Outdated Visuals & Stretched Resolution:** Low-res 800x600/1024x768 text stretched across modern Full HD or Ultrawide displays.
- **Rushed Auto-Boot:** Leaving for coffee only to return to the wrong OS because a 5-second countdown expired.
- **Fear of Updates Breaking Boot:** Kernel upgrades or Windows cumulative updates overwriting NVRAM boot order.

| Stock GRUB | Jambu Dual Boot (Sumi-e) |
| :--- | :--- |
| Stretched low-resolution text (800x600) | Native **1080p Full HD & Ultrawide 2560x1080** rendering |
| Rushed countdown booting the wrong OS | **`timeout 0`**: waits indefinitely for your selection |
| Cluttered rescue/memtest entries | Only your OS icons and essential power actions |
| Raw terminal look | Custom Japanese ink (**Sumi-e**) artwork and icons |
| Fragile during kernel / Windows updates | Clean UEFI handoff + **Boot Guard** systemd protection |

<p align="right"><a href="#readme-top">▲ Back to top</a></p>

---

<a id="pillars"></a>
## Engineering Pillars

1. **Resilient to Kernel Upgrades (Safe UEFI Handoff):** Jambu Dual Boot does **not** load kernels directly. It delegates cleanly to each OS's official signed loader (`shimx64.efi`, `grubx64.efi`, `systemd-bootx64.efi`, or `bootmgfw.efi`), so `apt upgrade`, `dnf update`, and `pacman -Syu` continue to work without breaking the boot menu.
2. **Protected Against Windows Update (Jambu Boot Guard):** A lightweight systemd service (`jambu-boot-guard.service`) verifies NVRAM boot order on every boot and restores Jambu if Windows Update promotes itself. A fallback copy is also placed at `/EFI/BOOT/BOOTX64.EFI`.
3. **Zero Rushed Boots (`timeout 0`):** Waits patiently for you to press `Enter`.
4. **Multi-Distro Auto-Discovery:** `auto-setup.sh` scans your EFI partition and generates `refind.conf` tailored to your installed operating systems and native resolution.
5. **Strict ESP Isolation:** Installed inside `/boot/efi/EFI/jambu-dual-boot/`. Never overwrites Windows or distro bootloader files.

<p align="right"><a href="#readme-top">▲ Back to top</a></p>

---

<a id="structure"></a>
## Project Structure

```text
jambu-dual-boot/
├── auto-setup.sh        # OS auto-discovery & config generator
├── install.sh           # Safe universal installer (multi-distro Linux)
├── install-windows.bat  # Windows 10/11 installer (Run as Administrator)
├── uninstall.sh         # Safe Linux uninstaller with NVRAM cleanup
├── uninstall-windows.bat# Safe Windows uninstaller
├── test-vm.sh / .bat    # Isolated QEMU visual simulator
├── create-live-usb.sh / .bat # Real-hardware Live USB tester
├── preview-theme.html   # Instant browser theme preview (keyboard navigation)
├── refind.conf          # rEFInd configuration and theme rules
├── refind_x64.efi       # Official x86_64 rEFInd binary
├── .github/workflows/ci.yml # Automated CI checks
├── docs/assets/         # Branding & documentation assets
└── theme/nanquim/       # Sumi-e background, selection UI, utility & OS icons
```

<p align="right"><a href="#readme-top">▲ Back to top</a></p>

---

<a id="usage"></a>
## Usage

### 1. Preview Safely (No Disk Changes)

- **Windows:**
  - Double-click `test-vm.bat` for an isolated QEMU VM (offers one-click install via `winget` if missing).
  - Double-click `preview-theme.html` for instant browser preview with keyboard navigation (`← / → / ↑ / ↓`).
  - Run `create-live-usb.bat` with a FAT32 USB drive to test on real hardware via `F12`.
- **Linux:**
  - `bash test-vm.sh` — isolated QEMU VM preview.
  - Open `preview-theme.html` in any browser.
  - `bash create-live-usb.sh` — create a Live USB tester.

### 2. Install

- **Windows 10/11:** Right-click `install-windows.bat` → **Run as Administrator**.
- **Linux:**
  ```bash
  bash auto-setup.sh
  sudo bash install.sh
  ```

### 3. Uninstall

- **Windows 10/11:** Right-click `uninstall-windows.bat` → **Run as Administrator**.
- **Linux:** `sudo bash uninstall.sh`

<p align="right"><a href="#readme-top">▲ Back to top</a></p>

---

<a id="author"></a>
## Author

<div align="center">

<a href="https://github.com/luci-jr">
  <img src="docs/assets/profile-card.png" width="850" alt="Lucivaldo Junior - Terminal Profile Card" />
</a>

### Lucivaldo Junior

**Backend & Cloud Software Engineer (Go | Java | AWS)**  
*Belém, Pará — Amazonia, Brazil*

> *“From 15+ years of operational discipline in professional kitchens to software engineering: calm under pressure, technical rigor, and relentless focus on shipping clean, lightweight, and reliable systems.”*

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/lucivaldojr)
&nbsp;&nbsp;
[![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/luci-jr)
&nbsp;&nbsp;
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-D97706?style=for-the-badge&logo=safari&logoColor=white)](https://portifolio.lucivaldo.cloud)

</div>
