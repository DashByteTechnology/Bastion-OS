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

### A cleaner Windows

- Removes Edge and blocks the mechanism that reinstalls it, with Chrome as the default browser (WebView2 is kept)
- Removes around 50 preinstalled apps, including Xbox apps, Teams, Copilot and Bing components
- Turns off telemetry, ads, Start menu suggestions and subscription pop-ups
- Preinstalls Chrome, 7-Zip, VLC and more while Windows installs

### Still real Windows

- Same kernel and drivers, so games and programs run as normal
- Windows Update, Defender and activation keep working
- Normal setup: pick your edition and region, and use a local account with no Microsoft account required

### Install Bastion OS

The setup app opens at your first sign-in:

- Choose apps one by one or by profile, such as Essentials, Developer or Gaming
- Apps install quietly in the background
- Set up Guard, appearance and speed tweaks
- Adds Bastion OS Security and Bastion OS Settings to the desktop

### Appearance and tweaks

Each is a switch you can change later in Bastion OS Settings.

- **Liquid Glass:** see-through windows with a tray slider
- **Dark mode**
- **Bastion branding:** name, wallpaper, lock screen and account picture
- **Speed tweaks:** faster startup and menus
- **EEA mode**
- **[MacLook](https://github.com/KingCreeper531/MacLook):** an optional macOS-style look

## Screenshots

**Choose your features**

![Feature options in the Bastion OS builder](files/screenshots/features.png)

**Select your ISO**

![ISO selection in the Bastion OS builder](files/screenshots/iso.png)

**Follow the build**

![Build progress window](files/screenshots/progress.png)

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

Guard is an optional lock screen with multiple passwords. Your real password signs you in. The others act quietly while appearing to be a wrong password:

| Action | What it does |
| --- | --- |
| `wipe-system` | Reboots and wipes every drive |
| `wipe-all` | Shreds chosen folders, clears other drives, then shuts down |
| `delete-files` | Deletes chosen folders |
| `uninstall-app` | Uninstalls chosen apps |

Passwords are stored as salted PBKDF2 hashes and managed in Bastion OS Security, which has a test mode that only logs what would happen. Guard is **disabled by default**.

> [!CAUTION]
> A wipe is permanent and affects **every attached disk**. It is not a secure erase. Never use it to destroy evidence or data under legal hold, which may be a crime.

## Privacy

Bastion OS has no accounts, ads or analytics, and sends no information about you to the developer. Third-party downloads, such as Chrome and your selected apps, are covered by their providers' privacy policies.

## Contributing

Bug reports and ideas are welcome in [Issues](../../issues). Include your Windows build and whether you used a VM or real hardware.

## License

[MIT](LICENSE) © 2026 [Taylor Peebles](https://github.com/DashByteTechnology). Covers this repository only, not Windows or third-party software.

Official releases are published only on [dashbyte.dev](https://dashbyte.dev/) and this GitHub account. Bastion OS is not affiliated with Microsoft.
