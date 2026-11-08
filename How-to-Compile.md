## Installing a release

Download a build for your system from [Releases](https://github.com/ligneo/akyuu/releases).
Use the downloaded filename in the command below. No AUR or distribution account is needed.

| System | Download | Install |
| --- | --- | --- |
| Arch Linux | `.pkg.tar.zst` | `sudo pacman -U ./package.pkg.tar.zst` |
| Debian 13 / Ubuntu 24.04 | `.deb` | `sudo apt install ./package.deb` |
| Fedora 44 | `.rpm` | `sudo dnf install ./package.rpm` |
| openSUSE Leap 16.0 | `.rpm` | `sudo zypper install ./package.rpm` |
| Nix / NixOS x86_64 | [Git flake](#nix) | See below |
| Other Linux distributions | `.AppImage` | Make it executable and open it |
| Windows 10/11 x64 | `-setup.exe` | Open the installer |

AppImage, DEB and RPM builds bundle Qt and the compiler runtime; they need glibc 2.38 or newer,
system graphics drivers and font files. The Arch package uses distribution libraries.
If AppImage FUSE mounting is unavailable, run it with `--appimage-extract-and-run`.
DEB and RPM packages use `/opt/akyuu`; the Arch package uses `/usr`. Removal preserves your user data.
Windows setup includes Qt and the Microsoft runtime, stores user data in AppData, and is unsigned.
The bundled [Qt 6.11](https://doc.qt.io/qt-6.11/windows.html) supports Windows 10 (1809 or newer) and Windows 11.
macOS is deferred.

The full-source `.tar.xz` asset is available for building yourself. GitHub's automatic source
archives do not include the submodules. Corresponding third-party sources and licenses also
accompany the release. Package tests cover runtime loading and installation; real graphics,
audio and player integrations still need desktop testing.

## Distribution repositories

Fedora, openSUSE Tumbleweed, Ubuntu 26.04 and Debian testing can install Akyuu from a package
repository built on the [Open Build Service](https://build.opensuse.org/package/show/home:cenky/akyuu).
These packages use the distribution's own Qt, and updates arrive with system updates.

Fedora 43 and 44:

```sh
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:/cenky/Fedora_$(rpm -E %fedora)/home:cenky.repo
sudo dnf install akyuu
```

openSUSE Tumbleweed:

```sh
sudo zypper addrepo https://download.opensuse.org/repositories/home:/cenky/openSUSE_Tumbleweed/home:cenky.repo
sudo zypper install akyuu
```

Ubuntu 26.04 (for Debian testing, replace `xUbuntu_26.04` with `Debian_Testing`):

```sh
curl -fsSL https://download.opensuse.org/repositories/home:/cenky/xUbuntu_26.04/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/home-cenky.gpg
echo "deb [signed-by=/etc/apt/keyrings/home-cenky.gpg] https://download.opensuse.org/repositories/home:/cenky/xUbuntu_26.04/ /" | sudo tee /etc/apt/sources.list.d/home-cenky.list
sudo apt update
sudo apt install akyuu
```

Older releases such as Debian 13 and Ubuntu 24.04 ship a Qt older than 6.10; use the release
downloads above instead.

On Arch Linux, the [AUR package](https://aur.archlinux.org/packages/akyuu) builds the latest
release with `makepkg` or an AUR helper. Both it and the Arch package in the releases depend on
`systemd-libs`, which Artix and other distributions without systemd do not have; there, use the
AppImage or build from source below.

## Nix

Use Nix 2.27 or newer. The flake currently supports x86_64 Linux and builds from source
with pinned dependencies and submodules. No additional account is needed; this is our
Git flake, rather than a Nixpkgs entry.

Akyuu uses the `nix-command` and `flakes` features, which are off by default, including
on a fresh NixOS. Without them, Nix stops with
`experimental Nix feature 'nix-command' is disabled`. The commands below turn them on
for that one command, so they work without any configuration:

```sh
# Try it without installing
nix --extra-experimental-features 'nix-command flakes' run 'git+https://github.com/ligneo/akyuu?ref=development#akyuu'
# Add it to your profile (on Nix 2.27–2.29, use "profile install" instead of "profile add")
nix --extra-experimental-features 'nix-command flakes' profile add 'git+https://github.com/ligneo/akyuu?ref=development#akyuu'
```

To turn them on permanently, add this to `/etc/nixos/configuration.nix` on NixOS and run
`sudo nixos-rebuild switch`:

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
```

On other distributions, add `experimental-features = nix-command flakes` to
`~/.config/nix/nix.conf` instead. After that, the flag can be left out.

For a NixOS flake, add the input and include the package in your configuration
(with `inputs` passed to the module):

```nix
inputs.akyuu.url = "git+https://github.com/ligneo/akyuu?ref=development";
# In the NixOS module:
environment.systemPackages = [ inputs.akyuu.packages.${pkgs.stdenv.hostPlatform.system}.akyuu ];
```

Upgrade a profile installation with `nix profile upgrade akyuu` (add the same
`--extra-experimental-features` flag if the features are not on permanently). For a declarative
installation, update the `akyuu` input in your configuration's lock file and rebuild.
“Check for Updates” points Nix installations to this guide. Quit and reopen Akyuu after
upgrading. Automatic startup requires Akyuu to be installed in your desktop's PATH;
a one-off `nix run` does not provide a persistent launcher.

## Requirements

- CMake 3.21 or newer, and Ninja (or another generator)
- A C++23 compiler and library: GCC 15 or newer, or MSVC 2022 (GCC 14 lacks `append_range`)
- Qt 6.10 or newer with the Concurrent, DBus, Gui, LinguistTools, Network, Sql, Svg and Widgets modules
- Qt Multimedia (optional)
- sd-bus on Linux, from libsystemd, libelogind or basu (the first one found is used; pin one with
  `-DANISTHESIA_SD_BUS_PROVIDER=libelogind`, or omit MPRIS with `-DANISTHESIA_MPRIS=OFF`)

On Arch Linux:

```sh
sudo pacman -S --needed base-devel cmake ninja git qt6-base qt6-svg qt6-tools systemd-libs
sudo pacman -S --needed qt6-multimedia   # optional
```

On Artix and other distributions without systemd, replace `systemd-libs` with `libelogind`
(already pulled in by `dbus`) or `basu`.

The other libraries (our forks of [Anisthesia](https://github.com/ligneo/anisthesia) and
[Anitomy](https://github.com/ligneo/anitomy), utf8proc and a few small ones) are pinned Git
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

`~/.local/bin` must be in your `PATH` for the `akyuu` command and the application menu entry
to work. Arch, Artix and some other distributions do not add it by default. If `akyuu` is not
found, or the menu entry does not start, use one of these:

- **Add it to your `PATH`:** add `export PATH="$HOME/.local/bin:$PATH"` to your shell's login
  profile, then log out and back in. For bash this is `~/.bash_profile` when it exists, since
  bash then does not read `~/.profile`.
- **Install system-wide instead:** `/usr/local` is already in the default `PATH`, so nothing else
  needs changing. The first command removes the `~/.local` installation:

  ```sh
  xargs -d '\n' rm < build/install_manifest.txt
  cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr/local
  cmake --build build
  sudo cmake --install build
  ```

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

Use `sudo cmake --install build` if you installed system-wide. A build directory keeps its
options: if you configured it with `-DANISTHESIA_MPRIS=OFF` earlier, run
`cmake -S . -B build -DANISTHESIA_MPRIS=ON` before building to turn browser detection back on.

“Check for Updates” offers a download for the system, processor and installed package format.
The download is saved after size and SHA-256 verification. Install native Linux updates with
the package manager (packages from the distribution repositories are updated by it
automatically and do not offer downloads); for AppImages, use the new file, and on Windows open the downloaded
installer. Your user data stays in the normal data directory.

Quit Akyuu before installing, so that the next start runs the new version.

## Release tools

Package production and source verification use the C++23/Qt Core tool in
`tools/release`. It can be built separately from the application:

```sh
cmake -S tools/release -B build/release-tools -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/release-tools
ctest --test-dir build/release-tools --output-on-failure
./build/release-tools/bin/akyuu-release --help
```

Qt 6.4 or newer is required for this tool. The optional `nu tools/release.nu COMMAND`
entry builds and runs it; Nu only coordinates commands. The package workflow runs
on version tags or manual dispatch, and creates a checked release draft.
