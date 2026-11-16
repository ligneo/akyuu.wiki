## 0.4.0

- Settings > Application > Content decides what Seasons and Search show (#13): adult titles can
  be shown, blurred until clicked, or hidden, and each genre can be required or excluded
- The Genres button and the View menu change these until Akyuu is closed
- Switching between the list and the cards no longer crashes Akyuu

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.4.0/CHANGELOG.md).
Installation is in [How to compile](How-to-Compile).

## 0.3.0

- Seasons hides adult titles again, with a switch under View to show them (#12)
- The availability bar shows which episodes are missing (#11)
- Media control on Linux no longer needs libsystemd, and Qt Multimedia is no longer needed

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.3.0/CHANGELOG.md).
Installation is in [How to compile](How-to-Compile).

## 0.2.1

- Builds on systems without systemd, such as Artix, with sd-bus from elogind or basu (#9)
- Detects media played from USB sticks and other removable drives on Linux
- Detection on Linux takes about a third less time

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.2.1/CHANGELOG.md).
Installation is in [How to compile](How-to-Compile).

## 0.2.0

- The Now Playing panel hides a few seconds after the media is closed (#6)
- The search page searches the service as you type, and the sidebar can be dragged wider
- AniList rate limits are waited out instead of failing, and failed posters are tried again
- An episode left paused in the player is no longer counted as watched

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.2.0/CHANGELOG.md).

## 0.1.1

- Builds with GCC 15 and Qt 6.10, so Fedora, openSUSE, Ubuntu and Debian can build Akyuu
  from source
- Packages from a distribution's repository leave updates to its package manager

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.1.1/CHANGELOG.md).
Installation is in [How to compile](How-to-Compile).

## 0.1.0

The first stable release, with the same changes as 0.1.0-beta.6. Beta users get it as an
update, and stable users are not offered betas.

## 0.1.0-beta.6

- The statistics page fits short windows, and every page zooms with Ctrl+Shift and +, - or 0
- A light variant of the Akyuu style
- Searching the service from Now Playing, History and Statistics
- Separate media sessions of the same player, and parallel player queries
- An x86_64 Linux Nix flake with locked dependencies, profile and NixOS installation

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.1.0-beta.6/CHANGELOG.md)
for details.

## 0.1.0-beta.5

- Debian/Ubuntu and Fedora/openSUSE packages alongside AppImage and Arch builds
- A Windows x64 installer with Qt and the Microsoft runtime; user data survives removal
- Automated package builds, installation checks and verified release downloads

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.1.0-beta.5/CHANGELOG.md)
for supported systems and testing limits. Installation is in [How to compile](How-to-Compile).
macOS remains deferred.

## 0.1.0-beta.3

- Firefox, Chromium and Zen title recognition; unnumbered ordinary videos are ignored
- Shared update selection and verified package downloads
- An x86_64 AppImage for other Linux distributions, checked in Ubuntu 24.04 and Fedora 44

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.1.0-beta.3/CHANGELOG.md)
for details and limits. Installation is in [How to compile](How-to-Compile).

## 0.1.0-beta.2

First public Akyuu beta for Linux, based on Taiga's Qt rewrite.

- Native Linux media detection through MPRIS and the focused window
- Anime lists and progress synchronization with AniList, Kitsu and MyAnimeList
- Torrent feeds and filters, Discord, IRC and HTTP sharing
- The layout of Taiga v1, with list shortcuts and tray operation
- Torrent notifications follow the filtered selection
- A privacy notice before MyAnimeList authorization and owner-only account files

See the [release notes](https://github.com/ligneo/akyuu/blob/v0.1.0-beta.2/CHANGELOG.md)
for fixes and known limitations. Installation is in [How to compile](How-to-Compile).

Versions before Akyuu belong to [Taiga](https://github.com/erengy/taiga/wiki/Changelog).
