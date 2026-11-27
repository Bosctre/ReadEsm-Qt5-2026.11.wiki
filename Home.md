# ReadEsm-Qt5 help

**ReadEsm-Qt5** reads the data files of digital tachographs (`.ddd`, `.esm`, `.tgd`) from driver cards and vehicle units and turns them into a readable report: a 0–24 h activity graph for every day, a monthly timesheet, events, faults, vehicles used and places.

It is a port of ReadESM by Andreas Gölzer to Qt 6 (Qt 5.15 still supported), for Debian 13, Ubuntu and Windows. Free software, GPL v3 or later.

🇫🇷 [Version française](Accueil)

## Where to start

| I want to… | Page |
|---|---|
| Install the program | [Installation](Installation) |
| Read my driver card and get a `.ddd` file | [Reading a driver card](Reading-a-driver-card) |
| Open a file and use the program | [Using ReadEsm](Using-ReadEsm) |
| Understand what the report shows | [Understanding the report](Understanding-the-report) |
| Find an answer to a common problem | [FAQ](FAQ) |
| Fix or add a translation | [Translations](Translations) |
| Know what I may do with `.ddd` files | [Privacy](Privacy) |
| Find the regulations and other resources | [Regulations and links](Regulations-and-links) |

## Quick start

1. Download the installer for your system from [GitHub Releases](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/releases) or [SourceForge](https://sourceforge.net/projects/readesm-qt5-2026-11/files/).
2. Read your driver card with a PC/SC reader and [Cardpeek](https://github.com/pannzh/cardpeek) to obtain a `.ddd` file.
3. Start ReadEsm and choose **File → Open**, or run `readesm card.ddd report.html`.

> ⚠️ A `.ddd` file contains personal data. Never publish real files or reports: see [Privacy](Privacy).

## Links

- Source code and issues: <https://github.com/Bosctre/ReadEsm-Qt5-2026.11>
- Downloads: <https://sourceforge.net/projects/readesm-qt5-2026-11/>
- Original project: <https://sourceforge.net/projects/readesm/>
