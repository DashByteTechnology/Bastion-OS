# Bastion OS

![Status](https://img.shields.io/badge/status-coming%20soon-orange)
![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D6)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

An open-source builder that turns an official Windows 11 ISO into a clean, debloated installer.

![Bastion OS](files/brand/banner.jpg)

**Website:** [dashbyte.dev](https://dashbyte.dev/)

> [!IMPORTANT]
> **Bastion OS is not out yet.** A release is expected in the coming months. Follow [dashbyte.dev](https://dashbyte.dev/) or this repository for updates.

> [!WARNING]
> Bastion OS is in beta and may contain serious bugs, including ones that cause data loss. Back up your files and test in a virtual machine first.

## Features

- Removes Edge and installs Chrome as the default browser (WebView2 is kept)
- Removes around 50 bundled apps, plus OneDrive, Copilot and widgets
- Disables telemetry, ads and non-essential services
- Preinstalls your choice of apps
- Keeps Windows Update, Defender and activation
- Optional: Guard lock screen, Liquid Glass transparency, startup sound, [MacLook](https://github.com/KingCreeper531/MacLook)

## Quick start

**Requirements**

- Windows 10 or 11, run as administrator
- About 25 GB of free disk space
- An official Windows 11 ISO, build 26200 or newer
- `oscdimg.exe` from the Windows ADK Deployment Tools, or placed in `tools/`
- An internet connection

**Build**

1. Download and extract this repository.
2. Run `Build-Bastion.exe`.
3. Select your ISO, choose features and apps, then click **Build Bastion ISO**.

The finished image is written to `out/BastionOS.iso`. Builds typically take 20 to 60 minutes.

**Command line** (elevated PowerShell)

```powershell
powershell -ExecutionPolicy Bypass -File .\Build-Bastion.ps1 -IsoPath "C:\path\to\Win11.iso"
```

## Configuration

Build options are set in [`config.json`](config.json).

## Project structure

```text
.
├── Build-Bastion.ps1    # Main build script
├── Launch.ps1           # Build options window
├── config.json          # Build configuration
├── apps/                # Bastion apps (C#)
├── modules/             # Build-time steps
├── files/
│   ├── brand/           # Logo and artwork
│   ├── drivers/         # Extra drivers
│   └── firstboot.d/     # First-boot steps
└── tools/               # oscdimg.exe (not committed)
```

## Guard

Guard is an optional lock screen with multiple passwords. One signs you in; others can lock the PC, delete selected files, uninstall selected apps or wipe the machine. It is **disabled by default**.

> [!CAUTION]
> A wipe is permanent and affects **every attached disk**. It is not a secure erase. Never use it to destroy evidence or data under legal hold, which may be a crime.

## Privacy

Bastion OS has no accounts, ads or analytics, and sends no information about you to the developer. Third-party downloads, such as Chrome and your selected apps, are covered by their providers' privacy policies.

## Contributing

Bug reports and ideas are welcome in [Issues](../../issues). Include your Windows build and whether you used a VM or real hardware.

## License

[MIT](LICENSE) © 2026 [Taylor Peebles](https://github.com/DashByteTechnology). Covers this repository only, not Windows or third-party software.

Official releases are published only on [dashbyte.dev](https://dashbyte.dev/) and this GitHub account. Bastion OS is not affiliated with Microsoft.
