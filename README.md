<div align="center">

<img src="assets/icon.png" alt="GLanSync" width="120" />

# GLanSync

**Screen &amp; music sync for your Govee lights. Local over your LAN, no cloud.**

[![macOS](https://img.shields.io/badge/macOS%2013%2B-Apple%20Silicon%20·%20Intel-111?logo=apple&logoColor=white)](#download)
[![Windows](https://img.shields.io/badge/Windows%2010%2F11-x64%20·%20ARM64-0078D4?logo=windows&logoColor=white)](#download)
[![Release](https://img.shields.io/github/v/release/mertcanmerkit/glansync-releases?label=version&color=1fb6e8)](https://github.com/mertcanmerkit/glansync-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mertcanmerkit/glansync-releases/total?label=downloads&color=2ea44f)](https://github.com/mertcanmerkit/glansync-releases/releases)
[![Website](https://img.shields.io/badge/glansync.com-visit-555)](https://glansync.com)

**Free during launch** · [Download](#download) · [How to install](https://glansync.com/how-to-install/)

<a href="https://youtu.be/HfMcv0llxAM"><img src="assets/demo-video.jpg" alt="Play the GLanSync demo video on YouTube: Govee lights synced to a Mac, screen sync and music sync" /></a>

<sub><a href="https://youtu.be/HfMcv0llxAM">Watch the 1-minute demo on YouTube</a></sub>

</div>

## Lights in action

<p align="center">
  <img src="assets/lights-in-action.gif" alt="Govee lights around a MacBook change color with the screen, live" />
</p>

## The app

<img src="assets/app-window.png" alt="GLanSync device list: four Govee lights with power, brightness and quick colors" />

<img src="assets/app-features.png" alt="Three GLanSync windows: a screen area for each light, the music spectrum, and a scene flowing across a group" />

## Download

**Mac** · macOS 13+, Apple Silicon or Intel

Easiest: paste this into Terminal and press Return. It picks the right build and installs GLanSync with no warning.

```bash
curl -fsSL https://glansync.com/install.sh | bash
```

Or download the installer: **[Apple Silicon (M1 or newer)](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-arm64-installer.zip)** · **[Intel](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-x64-installer.zip)**

GLanSync is not notarized by Apple yet, so macOS warns the first time you open a downloaded copy. The [picture guide](https://glansync.com/how-to-install/) shows the fix in four steps.

**Windows** · Windows 10/11, runs on ARM PCs too

**[Download GLanSync-Setup-x64.exe](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-Setup-x64.exe)**

If SmartScreen says "Windows protected your PC", click **More info**, then **Run anyway**.

**Then** turn on **LAN Control** for each light in the Govee Home app ([how](https://glansync.com/setup/lan-control/)).

<details>
<summary><b>All files</b></summary>

| Your computer | Download |
| --- | --- |
| Mac with Apple Silicon (M1 or newer) | [Installer .zip](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-arm64-installer.zip) · [.dmg](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-arm64.dmg) · [app .zip](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-arm64.zip) |
| Mac with Intel | [Installer .zip](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-x64-installer.zip) · [.dmg](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-x64.dmg) · [app .zip](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-mac-x64.zip) |
| Windows 10/11 | [GLanSync-Setup-x64.exe](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-Setup-x64.exe) |
| Windows on ARM (Snapdragon) | [GLanSync-Setup-arm64.exe](https://github.com/mertcanmerkit/glansync-releases/releases/latest/download/GLanSync-Setup-arm64.exe) |

Which Mac? Apple menu › About This Mac. "Chip: Apple M1" or newer means Apple Silicon, "Processor: Intel" means Intel. The installer .zip holds the .dmg, an install script and a short README.

SHA-256 checksums and older versions are on the [Releases page](https://github.com/mertcanmerkit/glansync-releases/releases).

</details>

<details>
<summary><b>Install help in text</b></summary>

**Mac**

1. Open the .dmg (it is inside the installer .zip) and drag GLanSync into Applications.
2. Open GLanSync. When macOS says it was not opened, click **Done**.
3. Apple menu › System Settings › Privacy &amp; Security: scroll down and click **Open Anyway**, then **Open Anyway** again.
4. Allow **Local Network** when asked. Screen sync also needs **Screen Recording**. Music sync from a microphone needs **Microphone**.

macOS 13 or 14: right-click GLanSync in Applications, choose **Open**, then **Open**. Still blocked? Run the one command above, or clear the download flag:

```bash
xattr -dr com.apple.quarantine /Applications/GLanSync.app
```

**Windows**

1. Your browser may say the file isn't commonly downloaded. Keep it (in Edge: ··· › Keep › Keep anyway).
2. Run the installer. On "Windows protected your PC", click **More info**, then **Run anyway**.
3. On the first scan, allow GLanSync on **Private networks** in the firewall prompt.

</details>

## What it does

- **Screen sync:** your lights follow the colors on your screen, live.
- **Music sync:** lights react to system audio or your microphone.
- **Scenes:** built-in scenes, mirrored on every light or flowing from light to light.
- **Static color:** one color and brightness for every light.
- **Lights off:** one button turns all your lights off.
- **Multiple lights:** groups, and a part of the screen for each light.
- **Local network only:** no account, no cloud. Anonymous usage counts are the only stats; turn them off in Settings › Privacy.
- **Free during launch.**
- **Unofficial:** an independent app, not affiliated with Govee.

Live sync works on the Gaming Light Strip G1 (H6609) and about 30 more Govee models. Any Govee light with LAN Control gets power, brightness and color. [See the list](https://glansync.com/devices/).

[glansync.com](https://glansync.com) · [Privacy](https://glansync.com/privacy/) · [Support: support@glansync.com](mailto:support@glansync.com)

---

<sub>GLanSync is an unofficial, third-party app for Govee-brand smart lights. It is not affiliated with, endorsed by, or officially connected to Govee or Shenzhen Intellirocks Tech Co., Ltd. Govee® and related product names are trademarks of their respective owners. The official Govee apps are at <a href="https://www.govee.com">govee.com</a>.</sub>
