# Delta Media Player — Flatpak (unofficial)

Unofficial Flatpak build of **Delta Media Player 4.6.14**, repackaged from the vendor's
Debian package so it can run on any distribution that supports Flatpak (Arch, Fedora,
openSUSE, Void, Alpine, etc.).

> This is not an official release from the Delta Media Player developers.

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
curl -fsSL https://github.com/dariobtw/delta-media-player-flatpak/releases/download/v4.6.14/install-delta-media-player-system.sh | sudo bash
```

Launch it with:

```bash
deltamediaplayer
```

### 2. Per-user (no sudo)

Installs only for your user.

```bash
curl -fsSL https://github.com/dariobtw/delta-media-player-flatpak/releases/download/v4.6.14/install-delta-media-player.sh | bash
```

Launch it from your applications menu, or with:

```bash
flatpak run com.deltamediaplayer.DeltaMediaPlayer
```

### 3. Manual

Download `DeltaMediaPlayer-4.6.14-x86_64.flatpak` from the
[Releases page](https://github.com/dariobtw/delta-media-player-flatpak/releases/latest),
then:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user ./DeltaMediaPlayer-4.6.14-x86_64.flatpak
```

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
- Built from `DeltaMediaPlayer-4.6.14-amd64.deb`. No source code or binaries are
  stored in this repository; the bundle is attached to the GitHub release.
