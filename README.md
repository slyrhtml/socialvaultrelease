<p align="center">
  <img src="https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/socialvault.png" alt="SocialVault" width="96" height="96">
</p>

<h1 align="center">SocialVault</h1>

<p align="center">Download videos and audio. Organize your library. Edit and upscale on your desktop.</p>

<div align="center">

[![Latest Release](https://img.shields.io/github/v/release/slyrhtml/socialvaultrelease?style=for-the-badge&logo=github&label=Latest%20Version)](https://github.com/slyrhtml/socialvaultrelease/releases/latest)
  [![Downloads](https://img.shields.io/github/downloads/slyrhtml/socialvaultrelease/total?style=for-the-badge&logo=github&label=Total%20Downloads)](https://github.com/slyrhtml/socialvaultrelease/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue?style=for-the-badge&logo=electron)](#installation)

[Website](https://socialvault.org) · [Screens](#screens) · [Features](#features) · [Installation](#installation) · [Releases](https://github.com/slyrhtml/socialvaultrelease/releases) · [Support](#support)

</div>

> [!WARNING]
> **Desktop downloads are paused for maintenance.** Existing installs keep working. Check [socialvault.org](https://socialvault.org) for updates. The installation guide below applies when downloads resume.

SocialVault is a desktop app for saving videos and audio, managing downloaded media, and preparing files for editing. This repository contains the official installers and release notes.

<p align="center">
<a href="media/download.webp"><img src="https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/download.webp" alt="SocialVault Download screen with its URL input, supported sources, and recent files in The Vault." width="100%"></a>
</p>

The desktop interface, shown with sample media. Select any screenshot to view it at full size.

## Latest release

[**v1.1.8 — The Brand & Vault Experience Update**](https://github.com/slyrhtml/socialvaultrelease/releases/tag/v1.1.8) updates the app's branding and improves Vault filtering, tag selection, and thumbnails.

Recent releases also added sequential batch downloads, audio support, and fixes for download history and media previews. See the [release history](https://github.com/slyrhtml/socialvaultrelease/releases) for the changes in each version.

## Screens

### The Vault

Search saved files by title, creator, or tag. Switch between grid and list views, filter by source or media type, and mark favorites. The list view shows file details and tags alongside thumbnails.

<p align="center">
<a href="media/vault.webp"><img src="https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/vault.webp" alt="The Vault in list view with six sample files, platform filters, favorites, tags, and a search field." width="100%"></a>
</p>

### Quick Edit

Import a clip or open one from The Vault. Choose an aspect ratio, adjust crop position, rotation, and color, then set the export format and quality. Presets cover TikTok, Shorts, and Reels. Some app versions label this section **Agent**.

<p align="center">
<a href="media/quick-edit.webp"><img src="https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/quick-edit.webp" alt="Quick Edit with a sample flower video loaded, playback controls, aspect ratios, and adjustment sliders." width="100%"></a>
</p>

### Upscaler

Load an image or video, compare the original with the preview, and choose a scale and output settings. Video processing offers FFmpeg scaling and optional Real-ESRGAN models. The screenshot shows the preview before export.

<p align="center">
<a href="media/upscaler.webp"><img src="https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/upscaler.webp" alt="Upscaler showing a gecko photograph in the original and preview panels, with scale and export settings alongside it." width="100%"></a>
</p>

Screenshots are captured from the app renderer with an example account and sample files. [Capture notes and media credits](media/README.md).

## Features

| Tool | What it does |
| --- | --- |
| **Download** | Paste a supported URL, preview the media, choose an available quality, and save it to your computer. |
| **Batch downloads** | Queue multiple links, download them sequentially with progress for each item, and save each batch in its own folder. |
| **The Vault** | Browse downloads with thumbnails and built-in playback. Search, filter by platform or media type, and organize files with tags. |
| **Quick Edit** | Adjust aspect ratio, crop position, rotation, flips, and color. Use TikTok, Shorts, or Reels presets, then choose an export format and quality. |
| **Upscaler** | Enhance images and video with preview controls. Video processing offers FFmpeg scaling and optional Real-ESRGAN models. |

You can also choose a light or dark theme, set a download folder, and monitor downloads through the system tray and desktop notifications.

### Supported sources

YouTube, TikTok, Instagram, X / Twitter, Facebook, Reddit, Pinterest, Snapchat, Twitch, SoundCloud, Vimeo, Dailymotion, LinkedIn, and Tumblr.

Available media types and quality vary by source. Platform changes or restrictions can affect individual links.

## Using SocialVault

1. Sign in or create an account.
2. Open **Settings** and choose a download folder.
3. Open **Download**, paste a URL, review the preview, and select the quality.
4. Find the completed download in **The Vault**. Play it, tag it, or open it in **Quick Edit**.
5. Open **Upscaler** to process an image or video at a larger resolution.

Downloaded files and local exports are saved on your computer. Vault entries use those file paths, so moving or deleting a file can prevent an entry from opening.

### Plans and credits

Downloads, upscaling, and exports use account credits. Batch access, quality options, and limits depend on your plan. Current allowances are shown under **Subscription** in the app and on [socialvault.org](https://socialvault.org).

## Installation

When downloads resume, choose an installer from the release's **Assets** list.

| System | File |
| --- | --- |
| Windows, 64-bit | `SocialVault-Windows-x64-Setup.exe` |
| Windows, 32-bit | `SocialVault-Windows-ia32-Setup.exe` |
| macOS, Apple silicon (M1 and later) | `SocialVault-macOS-arm64.dmg` |
| macOS, Intel | `SocialVault-macOS-x64.dmg` |
| Linux, 64-bit AppImage | `SocialVault-Linux-x86_64.AppImage` |
| Debian / Ubuntu, 64-bit | `SocialVault-Linux-amd64.deb` |

**v1.1.8 has Windows and macOS installers. Linux builds are available in earlier releases.** Check the assets attached to the version you select; older file names may include a version number.

### Windows

Run the `.exe`, follow the installer, and launch SocialVault from the Start menu or desktop shortcut. Most Windows computers use the `x64` installer; `ia32` is the 32-bit build.

### macOS

Open the `.dmg` and drag SocialVault into **Applications**. Launch it from there.

Check **Apple menu → About This Mac** if you are unsure which build to choose: **Chip** identifies Apple silicon; **Processor: Intel** identifies an Intel Mac. Signing and notarization details depend on the release.

### Linux

For the AppImage:

```sh
chmod +x SocialVault-Linux-x86_64.AppImage
./SocialVault-Linux-x86_64.AppImage
```

On Debian or Ubuntu:

```sh
sudo apt install ./SocialVault-Linux-amd64.deb
```

Run these commands from the folder containing the downloaded file. If your filename includes a version number, use that name instead.

<details>
<summary>Other files in the release</summary>

`latest.yml`, `latest-mac.yml`, `latest-linux.yml`, `.blockmap` files, and macOS update ZIPs are used by the updater. Use the installer listed for your system when installing manually.

</details>

## Updates

The app checks for new releases and lets you choose when to download and install an offered update. Save your work before restarting. If an update is unavailable for your system, check the [release notes and assets](https://github.com/slyrhtml/socialvaultrelease/releases).

## Processing requirements

Sign-in, online downloads, account services, and updates require an internet connection. Optional AI processing tools may need an initial download.

Allow disk space for downloaded files, exported copies, and temporary processing data. Longer videos and larger output sizes use more memory and storage. For video upscaling, FFmpeg scaling is faster; Real-ESRGAN processing depends on compatible hardware and model setup.

## Troubleshooting

<details>
<summary>A media download fails</summary>

Check that the URL still opens in your browser, then check your connection, plan access, and credits. Try a single link before retrying a batch. If it still fails, send support the source platform, app version, and exact error message.

</details>

<details>
<summary>A file in The Vault will not open</summary>

Check whether the file was moved, renamed, or deleted. The Vault keeps a reference to its saved location on disk.

</details>

<details>
<summary>Upscaling or exporting fails</summary>

Check free disk space and write access to your output folder. Try a shorter clip or lower output resolution. For video, try FFmpeg scaling first; Real-ESRGAN requires the model setup offered in the app.

</details>

## Support

Email [support@socialvault.org](mailto:support@socialvault.org), use the [contact page](https://socialvault.org/contact.html), or join the [Discord community](https://discord.gg/dSunkBPB).

For a bug report, include your app version, operating system, steps to reproduce, and exact error. Report security issues privately by email.

## Privacy and license

SocialVault uses online account and subscription services alongside local media processing. See the [Privacy Policy](https://socialvault.org/privacy.html) for details.

SocialVault is proprietary software. All rights reserved. See the [Terms of Service](https://socialvault.org/terms.html) for usage terms.
