# Delta Media Player — Flatpak (unofficial)

Unofficial Flatpak build of **Delta Media Player 4.6.14**, repackaged from the vendor's
Debian package so it can run on any distribution that supports Flatpak.

## Install (current user)

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user ./DeltaMediaPlayer-4.6.14-x86_64.flatpak
flatpak run com.deltamediaplayer.DeltaMediaPlayer
```

Download `DeltaMediaPlayer-4.6.14-x86_64.flatpak` from the **Releases** page.

## Notes

- x86_64 only.
- Requires a working Flatpak setup with unprivileged user namespaces enabled.
- This is not an official release from the Delta Media Player developers.
