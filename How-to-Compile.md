## Installing a release

Download a published Linux build from [Releases](https://github.com/ligneo/akyuu/releases).
On Arch Linux, run `sudo pacman -U ./package.pkg.tar.zst`, using the downloaded filename.
This does not require AUR.
For other distributions, extract the full-source `.tar.xz` asset and follow the build steps below.
GitHub's automatic source archives do not include the submodules.

Windows builds have not been tested. macOS is not supported yet.

## Requirements

- CMake 3.21 or newer, and Ninja (or another generator)
- A C++23 compiler (developed with GCC 16)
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

Quit Akyuu before installing, so that the next start runs the new version.
