# Installation

Downloads are on [GitHub Releases](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/releases) and on [SourceForge](https://sourceforge.net/projects/readesm-qt5-2026-11/files/).

## Debian 13 / Ubuntu (.deb package)

```bash
sudo apt install ./readesm-qt5_2026.11_amd64.deb
```

The program is installed in `/usr/bin/readesm` and appears in the application menu. It was tested on Debian 13.

Uninstall: `sudo apt remove readesm-qt5`

> If the menu icon is missing after installation, log out and in again, or run `sudo gtk-update-icon-cache /usr/share/icons/hicolor` as root.

## Windows 10 / 11 (64-bit)

1. Download `readesm-qt5_<version>_windows-x64-setup.exe`.
2. Double-click it. The installer is **not signed**, so Windows SmartScreen shows a warning: click **More info**, then **Run anyway**.
3. Start **ReadEsm** from the Start menu.

The installer is built automatically by GitHub Actions (MSYS2, Qt 5). Windows 11 is expected to work like Windows 10, which is the version it was tested on.

## macOS (from source, untested)

There is no ready-made package and the program has not been tried on a Mac. It should build with Homebrew:

```bash
brew install cmake qt
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
cmake --build build
cd build && ./readesm card.ddd      # run from this folder so that the translations (*.qm) are found
```

GCrypt and GMP are not needed on macOS. Reports from Mac users are welcome in the [issue tracker](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/issues) (never attach real `.ddd` files).

## Build from source (Debian 13 and other Linux systems)

With Qt 6:

```bash
sudo apt install build-essential cmake git qt6-base-dev qt6-svg-dev qt6-tools-dev qt6-tools-dev-tools libgl-dev libgcrypt20-dev libgmp-dev
git clone https://github.com/Bosctre/ReadEsm-Qt5-2026.11.git
cd ReadEsm-Qt5-2026.11
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
make -j$(nproc)
sudo make install
```

With Qt 5.15 instead: install `qtbase5-dev libqt5svg5-dev qttools5-dev qttools5-dev-tools` and add `-DWITH_QT5=ON` to the `cmake` command.

The translations (`.qm` files) are built automatically from the `.ts` files.

**Why `/usr`?** The menu entry (`readesm.desktop`) refers to the icon by an absolute path under `/usr`. If you install under another prefix such as `/usr/local`, the icon in the menu will be missing and the program must be started from the terminal. Use the same prefix when running `cmake`.

To build a Debian package instead of installing: run `cpack -G DEB` in the `build` directory.

Uninstall: `sudo xargs rm -v < build/install_manifest.txt`
