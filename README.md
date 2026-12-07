# Delta Media Player — Flatpak (unofficial)

Unofficial Flatpak build of **Delta Media Player 4.6.14**, repackaged from the vendor's
Debian package so it can run on any distribution that supports Flatpak (Arch, Fedora,
openSUSE, Void, Alpine, etc.).

> This is not an official release from the Delta Media Player developers.

## What's new in v4.6.14-r2

- Replaced the vendor's **Electron 15 (Chromium 94, 2021)** with **Electron 31 (Chromium 126)**.
- Fixes the launch/crash problems on **Wayland compositors such as Hyprland**; X11 still works.
- Enables hardware video decoding through **VA-API** on Intel and AMD GPUs
  (H.264/VP9, and HEVC where the GPU and driver support it).
- The application itself is still the vendor's 4.6.14 release.

The bundle is larger than before (~77 MB) because the newer Electron runtime is bigger.
The previous `v4.6.14` bundle is still available as a fallback:
<https://github.com/dariobtw/delta-media-player-flatpak/releases/tag/v4.6.14>

## Requirements

- A Linux desktop (X11 or Wayland) on **x86_64**
- [Flatpak](https://flatpak.org/setup/) installed
- An internet connection (the runtimes are downloaded from Flathub)

The installers below automatically add the Flathub remote, so you don't need to do it
by hand.

## Install

There are two ways to install, plus a manual option.

### 1. System-wide (recommended)

Installs for all users and adds a `deltamediaplayer` command you can run from anywhere.
Requires `sudo`.

```bash
curl -fsSL https://github.com/dariobtw/delta-media-player-flatpak/releases/download/v4.6.14-r2/install-delta-media-player-system.sh | sudo bash
```

Launch it with:

```bash
deltamediaplayer
```

### 2. Per-user (no sudo)

Installs only for your user.

```bash
curl -fsSL https://github.com/dariobtw/delta-media-player-flatpak/releases/download/v4.6.14-r2/install-delta-media-player.sh | bash
```

Launch it from your applications menu, or with:

```bash
flatpak run com.deltamediaplayer.DeltaMediaPlayer
```

### 3. Manual

Download `DeltaMediaPlayer-4.6.14-r2-x86_64.flatpak` from the
[Releases page](https://github.com/dariobtw/delta-media-player-flatpak/releases/latest),
then:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user ./DeltaMediaPlayer-4.6.14-r2-x86_64.flatpak
```

SHA256 of the bundle:

```text
ef989c76f50d5829ae68148292dbb4562824ec0fa6dd1a1ce8abf5949860773b
```

## Hardware video decode

The launcher enables VA-API automatically, and Ozone picks Wayland or X11 on its own.
On Intel and AMD GPUs this accelerates H.264 and VP9 playback. HEVC hardware decode also
requires a GPU/driver that supports it (most Intel Gen9+ and AMD VCN GPUs do); without
hardware support HEVC will not play, because the bundled FFmpeg has no HEVC software
decoder.

If HEVC still falls back to software or fails, try the alternative Vulkan/ANGLE path:

```bash
DMP_HEVC_VULKAN=1 flatpak run com.deltamediaplayer.DeltaMediaPlayer
```

or, with the system-wide command:

```bash
DMP_HEVC_VULKAN=1 deltamediaplayer
```

That path is experimental and can be less stable on some GPUs.

Note: the bundled FFmpeg includes H.264, AAC, MP3, FLAC and VP8 decoders. AC-3/E-AC-3 and
MPEG-2 are not included, and the app does not do Dolby passthrough.

## Uninstall

Per-user install:

```bash
flatpak uninstall --user com.deltamediaplayer.DeltaMediaPlayer
```

System-wide install (also removes the command):

```bash
sudo flatpak uninstall com.deltamediaplayer.DeltaMediaPlayer
sudo rm -f /usr/local/bin/deltamediaplayer
```

## Notes

- The bundle is x86_64 only and will not run on ARM/aarch64.
- Flatpak needs unprivileged user namespaces (enabled by default on most current distros).
- The installers verify the download against a pinned SHA256 before installing.
- A harmless `Cannot read properties of undefined (reading 'user')` warning from
  `systeminformation` may appear in the terminal; it does not affect playback.
- Built from `DeltaMediaPlayer-4.6.14-amd64.deb`. The only code change is
  `sandbox: false` in the app's `webPreferences`, required for its preload script on
  Electron 20+. No source code or binaries are stored in this repository; the bundle is
  attached to the GitHub release.
