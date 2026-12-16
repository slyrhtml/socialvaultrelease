![SocialVault. Download, organize, and edit. The desktop Overview shows a sample media library and shortcuts to editing tools.][hero]

<p align="center">
  <a href="https://github.com/slyrhtml/socialvaultrelease/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/slyrhtml/socialvaultrelease/total?style=for-the-badge&amp;logo=github&amp;label=Total%20Downloads"></a>
</p>

<p align="center">
  <a href="#install"><b>Download SocialVault</b></a> &middot;
  <a href="#new-in-12">What's new</a> &middot;
  <a href="#see-it-in-action">See it in action</a> &middot;
  <a href="#support">Support</a> &middot;
  <a href="https://socialvault.org">Website</a>
</p>

Save videos, images, and audio from supported links. Keep them in a searchable desktop library, then edit a clip or upscale a file for export.

## Install

**SocialVault 1.2.0-alpha.1 is a pre-beta test build for Windows and macOS.** Read the [release notes and known issues][alpha] before installing.

| Computer | Pre-beta installer |
| --- | --- |
| Windows 64-bit | [SocialVault-Windows-x64-Setup.exe][win-x64] |
| Windows 32-bit | [SocialVault-Windows-ia32-Setup.exe][win-ia32] |
| Mac with Apple silicon | [SocialVault-macOS-arm64.dmg][mac-arm64] |
| Mac with an Intel processor | [SocialVault-macOS-x64.dmg][mac-x64] |

**Windows.** Run the installer and open SocialVault from the Start menu. Use the 64-bit build for YouTube downloads. A [combined 64-bit and 32-bit installer][win-combined] is also available. The Windows pre-beta installers are unsigned.

**macOS.** Open the DMG and drag SocialVault to **Applications**. In **About This Mac**, an Apple **Chip** identifies Apple silicon and an Intel **Processor** identifies an Intel Mac. The macOS pre-beta installers are unnotarized.

**Earlier releases.** [SocialVault 1.1.8][previous] has Windows and macOS installers. For Linux, use the [64-bit AppImage][linux-appimage] or [Debian / Ubuntu package][linux-deb] from [1.1.7][linux-release]. Make the AppImage executable before opening it, or install the `.deb` with your package manager. [Browse all releases][releases].

## New in 1.2

[![SocialVault 1.2 pre-beta. The redesigned Vault shows sample media in grid view.][banner]][alpha]

- **A dedicated download workspace.** Paste one link or queue a batch, then track active and finished downloads in **Activity & Queue**. Batches keep running as you move between pages.
- **A new download engine.** The bundled Rust engine improves support for Instagram photos and carousels, public Facebook videos, LinkedIn, Twitch clips, and other sources. Failed links show a reason, and files that fail media validation use zero credits.
- **A library you can add to.** Import your own media, find files after moving them, and open their folders from The Vault. The library keeps records for missing files.
- **Editing and exports.** Quick Edit and Upscaler export MP4, MKV, and MOV with H.264 or H.265. The pre-beta adds video noise removal, preserves phone video orientation, and lets you cancel a running upscale.

[Read the full 1.2 pre-beta release notes][alpha].

## See it in action

Select a screenshot for a full-size view. The captures show the 1.2 pre-beta with a sample library and queue.

| Download | The Vault |
| --- | --- |
| [![The Download page with a link input and recent downloads.][download]][download] | [![The Vault showing a grid of six sample files with media and platform filters.][vault]][vault] |
| Paste links and choose available media options. | Search, filter, tag, favorite, and play saved media. |

| Quick Edit | Upscaler |
| --- | --- |
| [![Quick Edit with a video preview, aspect ratios, and adjustment controls.][quick-edit]][quick-edit] | [![Upscaler with original and preview panels and export options.][upscaler]][upscaler] |
| Crop, rotate, or adjust a clip for export. | Compare the original with the preview before processing. |

| Overview | Activity & Queue |
| --- | --- |
| [![Overview with library totals, remaining credits, and tool shortcuts.][overview]][overview] | [![Activity and Queue showing a running download, a waiting item, and finished downloads.][activity]][activity] |
| Check saved media, storage, and credits. | See what's running, waiting, or finished. |

## Using SocialVault

1. Sign in and choose a download folder in **Settings**.
2. Open **Download**, paste a supported link, and choose the format or quality where available. Paste multiple links to queue a batch if your plan includes it.
3. Open **The Vault** to find, play, and organize saved files. Use **Add files** in the 1.2 pre-beta to import files you already have.
4. Use **Quick Edit** to prepare a clip or **Upscaler** to enlarge an image or video.

Downloads and exports are saved on your computer. The Vault stores a reference to each file. If a file moves, use The Vault's file locator in 1.2 to reconnect it.

**Accounts and credits.** Sign-in, online downloads, and account services require an internet connection. Downloads, upscaling, and Quick Edit exports use account credits. Check **Subscription** in the app for your allowance and plan features.

**Source coverage in 1.2.** YouTube, TikTok, Instagram, X / Twitter, Facebook, Pinterest, Snapchat, Twitch clips, SoundCloud, Vimeo, and LinkedIn are supported with limits by media type and source. Dailymotion is best effort. See the [release notes][alpha] for current limitations.

## Updates and troubleshooting

Use the in-app update prompt or select the installer you need from [Releases][releases]. Save your work before restarting.

<details>
<summary>A link fails to download</summary>

Open the link in a browser to confirm it's available. Check your connection, plan, and credits. If a batch fails, try the link on its own. Send support the platform and exact error if it still fails.

</details>

<details>
<summary>A Vault file is missing or an export fails</summary>

Check that the source file is still available and that your output folder has enough space and write access. Try a shorter clip or a smaller output resolution for an export. Real-ESRGAN upscaling requires a separate model download.

</details>

## Support

For a bug report, include your SocialVault version, operating system, the steps to reproduce it, and the exact error. Send security reports privately by email.

[Email support](mailto:support@socialvault.org) &middot; [Join Discord](https://discord.gg/dSunkBPB) &middot; [Contact](https://socialvault.org/contact.html)

SocialVault is proprietary software. [Privacy Policy](https://socialvault.org/privacy.html) &middot; [Terms of Service](https://socialvault.org/terms.html)

[hero]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/socialvault-hero.webp
[banner]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-release-header.webp
[download]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-download.webp
[vault]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-vault.webp
[quick-edit]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-quick-edit.webp
[upscaler]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-upscaler.webp
[overview]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-overview.webp
[activity]: https://raw.githubusercontent.com/slyrhtml/socialvaultrelease/main/media/v1.2.0-alpha.1/socialvault-activity.webp
[releases]: https://github.com/slyrhtml/socialvaultrelease/releases
[alpha]: https://github.com/slyrhtml/socialvaultrelease/releases/tag/v1.2.0-alpha.1
[previous]: https://github.com/slyrhtml/socialvaultrelease/releases/tag/v1.1.8
[linux-release]: https://github.com/slyrhtml/socialvaultrelease/releases/tag/v1.1.7
[win-x64]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.2.0-alpha.1/SocialVault-Windows-x64-Setup.exe
[win-ia32]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.2.0-alpha.1/SocialVault-Windows-ia32-Setup.exe
[win-combined]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.2.0-alpha.1/SocialVault-Windows-Setup.exe
[mac-arm64]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.2.0-alpha.1/SocialVault-macOS-arm64.dmg
[mac-x64]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.2.0-alpha.1/SocialVault-macOS-x64.dmg
[linux-appimage]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.1.7/SocialVault-Linux-x86_64.AppImage
[linux-deb]: https://github.com/slyrhtml/socialvaultrelease/releases/download/v1.1.7/SocialVault-Linux-amd64.deb
