# Installation

Les téléchargements sont sur les [Releases GitHub](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/releases) et sur [SourceForge](https://sourceforge.net/projects/readesm-qt5-2026-11/files/).

## Debian 13 / Ubuntu (paquet .deb)

```bash
sudo apt install ./readesm-qt5_2026.11_amd64.deb
```

Le programme s'installe dans `/usr/bin/readesm` et apparaît dans le menu des applications. Il a été essayé sur Debian 13.

Désinstallation : `sudo apt remove readesm-qt5`

> Si l'icône du menu manque après l'installation, fermez et rouvrez la session, ou lancez en root `gtk-update-icon-cache /usr/share/icons/hicolor`.

## Windows 10 / 11 (64 bits)

1. Téléchargez `readesm-qt5_<version>_windows-x64-setup.exe`.
2. Double-cliquez dessus. L'installateur n'est **pas signé** : Windows SmartScreen affiche un avertissement. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Lancez **ReadEsm** depuis le menu Démarrer.

L'installateur est construit automatiquement par GitHub Actions (MSYS2, Qt 5). Il a été essayé sous Windows 10 ; Windows 11 devrait fonctionner de la même façon.

## macOS (depuis les sources, non essayé)

Il n'y a pas de paquet prêt à l'emploi et le programme n'a pas été essayé sur un Mac. La compilation devrait fonctionner avec Homebrew :

```bash
brew install cmake qt
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
cmake --build build
cd build && ./readesm carte.ddd      # à lancer depuis ce dossier pour que les traductions (*.qm) soient trouvées
```

GCrypt et GMP ne sont pas nécessaires sous macOS. Les retours d'utilisateurs Mac sont bienvenus dans le [suivi des problèmes](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/issues) (sans jamais joindre de vrais fichiers `.ddd`).

## Compiler depuis les sources (Debian 13 et autres Linux)

Avec Qt 6 :

```bash
sudo apt install build-essential cmake git qt6-base-dev qt6-svg-dev qt6-tools-dev qt6-tools-dev-tools libgl-dev libgcrypt20-dev libgmp-dev
git clone https://github.com/Bosctre/ReadEsm-Qt5-2026.11.git
cd ReadEsm-Qt5-2026.11
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
make -j$(nproc)
sudo make install
```

Avec Qt 5.15 : installez `qtbase5-dev libqt5svg5-dev qttools5-dev qttools5-dev-tools` et ajoutez `-DWITH_QT5=ON` à la commande `cmake`.

Les traductions (fichiers `.qm`) sont construites automatiquement à partir des fichiers `.ts`.

**Pourquoi `/usr` ?** Le lanceur du menu (`readesm.desktop`) désigne l'icône par un chemin absolu sous `/usr`. Avec un autre préfixe comme `/usr/local`, l'icône du menu manque et le programme doit être lancé depuis le terminal. Utilisez le même préfixe en lançant `cmake`.

Pour construire un paquet Debian au lieu d'installer : `cpack -G DEB` dans le dossier `build`.

Désinstallation : `sudo xargs rm -v < build/install_manifest.txt`
