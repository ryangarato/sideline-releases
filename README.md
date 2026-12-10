<p align="center">
  <img src="docs/assets/banner.png" alt="Sideline: keep the apps on your Android TV, Google TV and Fire TV up to date, right from your Mac" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ryangarato/sideline-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ryangarato/sideline-releases?label=Download&style=for-the-badge&logo=apple&logoColor=white&color=2563eb" alt="Download the latest release"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-12%2B-111827?style=flat-square&logo=apple&logoColor=white" alt="macOS 12 or later">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-111827?style=flat-square" alt="Universal app">
  <img src="https://img.shields.io/badge/Notarized%20by%20Apple-✓-16a34a?style=flat-square" alt="Notarized by Apple">
  <img src="https://img.shields.io/github/downloads/ryangarato/sideline-releases/total?style=flat-square&color=111827&label=downloads" alt="Downloads">
</p>

<p align="center">
  <a href="https://ryan.stream/sideline-releases/"><strong>Website</strong></a> ·
  <a href="https://github.com/ryangarato/sideline-releases/releases/latest"><strong>Download</strong></a> ·
  <a href="#getting-started"><strong>Getting started</strong></a> ·
  <a href="#faq"><strong>FAQ</strong></a>
</p>

---

**Sideline** is a Mac app for everyone with an Android-powered TV. It finds your TVs on the network, shows every app on them with its real name and icon, checks your favourite sources for newer versions, and installs updates and new apps over ADB, with no cables and no command line.

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📺 Finds your TVs</h3>
      Scans your network for TVs with ADB or Wireless debugging turned on, pairs with a code, and remembers them, even when Wireless debugging picks a new port after a restart.
    </td>
    <td width="50%" valign="top">
      <h3>⬆️ One-click updates</h3>
      Compares every app on your TV with your sources and offers the newest version that actually runs on it (CPU and Android version). Update one app or all of them, with live progress.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🧭 Discover new apps</h3>
      Browse thousands of apps from F-Droid, IzzyOnDroid and GitHub. TV apps come first, and popular projects like SmartTube, Jellyfin and Moonlight are one click away.
    </td>
    <td valign="top">
      <h3>🔔 Works in the background</h3>
      Checks your TVs on a schedule from the menu bar, sends a Mac notification when updates arrive, and can install them for you automatically: only on TVs you saved, a few at a time, and never from a different developer or a new source.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🗂 Manage installed apps</h3>
      Real names and icons read straight from each app, with how much room each one takes (sort by size to find the biggest). Open, force stop, clear data or uninstall, and see where every app came from.
    </td>
    <td valign="top">
      <h3>🛠 Handy device tools</h3>
      A remote control you can drive with your keyboard, screenshots, file transfer in both directions, restart, and an advanced shell when you need it.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🔐 Safe by design</h3>
      F-Droid repositories are checked against their signing keys, downloads use secure (https) connections only, every F-Droid download is checked against its published checksum, and the developer of an update is checked before it installs over an app. Sideline itself is signed and notarized by Apple.
    </td>
    <td valign="top">
      <h3>📦 Drag and drop APKs</h3>
      Drop an APK on the window to install it, or point Sideline at a folder of APKs and it treats them as another update source.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🎛 Menu-bar remote</h3>
      Click the menu-bar icon or press <kbd>⌥</kbd><kbd>⌘</kbd><kbd>R</kbd> for a panel with what's playing (play, pause, skip), a remote with volume and power, your pinned apps and Update all, without opening the window.
    </td>
    <td valign="top">
      <h3>📝 What's new, and you decide</h3>
      Read the release notes before you update, from F-Droid or the developer's GitHub release. Skip a version, ignore an app, choose which source it updates from, set auto-update per app, and see what was installed when.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🗄 Back up and restore</h3>
      Copy any app on your TV to your Mac and restore it later, onto the same TV or another one, even if it has disappeared from its source. Split apps are handled, and backed-up apps appear in Discover and Updates as their own source. (App data such as sign-ins isn't included: Android needs root for that.)
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>📋 Set up a new TV</h3>
      Copy a TV's apps and settings into a setup, then apply it to another TV: review the plan, then watch each step. Apps come from your backups first, then your sources; store-only apps open on the TV for a one-click install. Export setups to share them.
    </td>
    <td valign="top">
      <h3>✨ Clean up</h3>
      See every app by size and clear all caches in one click. Turn off preinstalled apps you don't use from a list tagged Safe, Optional and Expert. They're turned off, never uninstalled, and the TV's essentials are never offered.
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🔁 Installs you can trust <sup>New</sup></h3>
      Try a failed install again in one click. Phone-only apps that won't appear on the TV home screen are marked "Not on home screen". New sources show up in Discover and Updates straight away, each with its own status, and removing one can be undone.
    </td>
  </tr>
</table>

## Screenshots

<p align="center">
  <img src="docs/assets/menubar.png" alt="The menu-bar panel: now playing, a remote, pinned apps and Update all" width="98%">
</p>
<p align="center">
  <img src="docs/assets/updates.png" alt="Updates: TV apps ready to update, with the release notes of one opened and a log of recent installs" width="49%">
  <img src="docs/assets/discover.png" alt="Discover: TV apps from F-Droid and popular GitHub projects" width="49%">
</p>
<p align="center">
  <img src="docs/assets/devices.png" alt="Devices: a Fire TV Stick and a Google TV, with model, system and storage" width="49%">
  <img src="docs/assets/tools.png" alt="Tools: remote control, screenshots, files and power" width="49%">
</p>
<p align="center">
  <img src="docs/assets/settings.png" alt="Settings: background checks, safe automatic updates and a verified F-Droid repository" width="49%">
  <img src="docs/assets/installed.png" alt="Installed: every app on the TV with its real icon and size" width="49%">
</p>
<p align="center">
  <img src="docs/assets/backups.png" alt="Backups: TV apps backed up to the Mac, ready to restore" width="49%">
  <img src="docs/assets/backup-dialog.png" alt="Choosing which apps to back up from a TV" width="49%">
</p>
<p align="center">
  <img src="docs/assets/setup-done.png" alt="Setups: a TV set up in one go, two apps installed and three already there" width="49%">
  <img src="docs/assets/cleanup-storage.png" alt="Clean up: free space and apps by size" width="49%">
</p>

## Getting started

1. **Download** the latest `Sideline_*.dmg` from [Releases](https://github.com/ryangarato/sideline-releases/releases/latest), open it and drag **Sideline** to Applications.
2. **Turn on ADB on your TV:**

   | TV | Steps |
   |---|---|
   | **Fire TV** | Settings → My Fire TV → About → select the device name 7 times. Then Settings → My Fire TV → Developer options → turn on **ADB debugging**. |
   | **Google TV / Android TV** | Settings → System → About → select **Android TV OS build** 7 times. Then Settings → System → Developer options → turn on **USB debugging** and **Wireless debugging**. |

3. **Connect:** open Sideline, click **Scan** (or **Add device**), and choose **Allow** when your TV asks.
4. **Update:** open **Updates** and click **Update all**. That's it.

## Where apps come from

| Source | What it's for |
|---|---|
| **F-Droid** | The open-source app catalog, checked against its signing key and checksummed. On by default. |
| **IzzyOnDroid** | A large F-Droid-style catalog that often carries developers' own builds. One switch in Settings. |
| **GitHub Releases** | Follow any project that publishes APKs, such as SmartTube, TizenTube or Jellyfin. Sideline reads just the bits it needs, so checks take about a second. |
| **Local folder** | A folder of APKs on your Mac, or drag one onto the window. |

## FAQ

**Sideline can't find my TV.** Make sure the TV and your Mac are on the same network and ADB or Wireless debugging is on. On macOS 15 and later, check System Settings → Privacy & Security → Local Network and allow Sideline. If the Android SDK or Android Studio started adb first, Sideline offers to restart it so it can use the network itself. If the TV asks whether to allow this Mac, choose Allow and tick "Always allow".

<details>
<summary><strong>Does it need root, or a USB cable?</strong></summary>
<br>
No. Sideline uses Android's built-in ADB over your Wi-Fi network. Nothing on your TV is modified beyond installing the apps you choose.
</details>

<details>
<summary><strong>Why can't some Play Store apps be updated from F-Droid?</strong></summary>
<br>
Android only installs an update if it's signed by the same developer as the installed app. F-Droid builds many apps itself, so its versions are signed differently. Sideline explains this, remembers it, and prefers sources where the developer signs their own builds.
</details>

<details>
<summary><strong>Is it safe?</strong></summary>
<br>
Sideline is signed with a Developer ID and notarized by Apple. F-Droid repositories are checked against their signing keys, downloads use secure connections only and are verified against the checksums their source publishes, updates are checked to come from the same developer before they install, and Sideline's own updates are signed and checked before they're installed. Everything runs locally on your Mac: there are no accounts and no telemetry.
</details>

<details>
<summary><strong>How does Sideline update itself?</strong></summary>
<br>
It checks this repository once a day (or when you choose <em>About → Check for updates</em>), downloads the new version, verifies its signature and restarts.
</details>

<details>
<summary><strong>I installed an app but can't find it on my TV.</strong></summary>
<br>
Some apps are made for phones and have no TV launcher icon, so the TV home screen doesn't show them even though they're installed. Sideline marks these "Not on home screen". You can still open them from Sideline's Installed page or from the TV's Settings → Apps.
</details>

<details>
<summary><strong>Which TVs work?</strong></summary>
<br>
Anything running Android TV, Google TV or Fire OS with developer options: Sony, TCL, Hisense, Philips, Chromecast with Google TV, Nvidia Shield, every Fire TV Stick and Cube, and most Android TV boxes.
</details>

## System requirements

- macOS 12 Monterey or later, on Apple Silicon or Intel
- A TV or box running Android TV, Google TV or Fire OS, on the same network as your Mac

---

<p align="center">
  <img src="docs/assets/icon.png" alt="" width="64"><br>
  <sub>This repository hosts Sideline's downloads and its update feed (<code>latest.json</code>). The app's source code is private.</sub>
</p>
