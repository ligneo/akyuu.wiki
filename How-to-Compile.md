## Installing a release

Download a published Linux build from [Releases](https://github.com/ligneo/akyuu/releases).
On Arch Linux, run `sudo pacman -U ./package.pkg.tar.zst`, using the downloaded filename.
This does not require AUR.
On other Linux distributions, download the x86_64 `.AppImage`, make it executable, and open it.
It includes Qt and requires glibc 2.38 or newer; beta.3 was checked in Ubuntu 24.04 and Fedora 44.
If FUSE mounting is unavailable, run it with `--appimage-extract-and-run`.
The full-source `.tar.xz` asset is also available for building yourself.
GitHub's automatic source archives do not include the submodules.

Windows builds have not been tested. macOS is not supported yet.

## Requirements

- CMake 3.21 or newer, and Ninja (or another generator)
- A C++23 compiler with `std::ranges::starts_with` (tested with GCC 16; GCC 14 and 15 lack it)
- Qt 6 with the Concurrent, DBus, Gui, LinguistTools, Network, Sql, Svg and Widgets modules
- Qt Multimedia (optional)
- libsystemd on Linux (omit MPRIS with `-DANISTHESIA_MPRIS=OFF`)

On Arch Linux:

```sh
sudo pacman -S --needed base-devel cmake ninja git qt6-base qt6-svg qt6-tools systemd-libs
sudo pacman -S --needed qt6-multimedia   # optional
```

The other libraries (our [Anisthesia fork](https://github.com/ligneo/anisthesia), upstream
[Anitomy](https://github.com/erengy/anitomy), utf8proc and a few small ones) are pinned Git
submodules and are built together with Akyuu.

## Building

```sh
git clone --recurse-submodules https://github.com/ligneo/akyuu.git
cd akyuu
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$HOME/.local"
cmake --build build
cmake --install build
```

This installs:

- `~/.local/bin/akyuu`
- `~/.local/share/applications/io.github.ligneo.Akyuu.desktop`
- `~/.local/share/icons/hicolor/256x256/apps/io.github.ligneo.Akyuu.png`

If you cloned without `--recurse-submodules`, run `git submodule update --init --recursive` first.

## Portable mode

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DAKYUU_PORTABLE=ON
cmake --build build
./bin/akyuu
```

In portable mode, all data is kept in `bin/data` next to the executable. This is handy for trying
a build without touching your real list.

## Updating

```sh
git pull
git submodule update --init --recursive
cmake --build build
cmake --install build
```

“Check for Updates” offers a download for the system, processor and installed package format.
The download is saved after size and SHA-256 verification. Install Arch updates with pacman;
for AppImages, quit Akyuu and use the new file. Your user data stays in the normal data directory.

Quit Akyuu before installing, so that the next start runs the new version.
