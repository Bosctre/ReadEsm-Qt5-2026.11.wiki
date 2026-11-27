# FAQ

## Where is the documentation of the file format?
In the European legislation (OJ L 207, 2002, p. 1–252), available in several languages. Later regulations amended it, in particular for the newer "smart" tachographs. See [Regulations and links](Regulations-and-links).

## How can I get the data from a driver card?
With a smart card reader and Cardpeek: see [Reading a driver card](Reading-a-driver-card).

## How can I get the data from a vehicle unit?
It needs a company card and a download device. The original author wrote a small Python program for serial download (`loadvu.py`) in the original ReadESM repository; it is untested with recent vehicle units.

## The program icon is missing in the GNOME menu
Install the package (`.deb`) or build with `-DCMAKE_INSTALL_PREFIX=/usr`. See [Installation](Installation).

## I see `Gtk-WARNING` messages in the terminal when opening a file
These messages come from the GTK file dialog of your desktop (system level), not from ReadEsm, and are harmless. They appear with Qt 5 and Qt 6 alike. If one of them mentions a missing image loader, this may help: `sudo apt install librsvg2-common shared-mime-info adwaita-icon-theme`.

## Windows shows a warning when I run the installer
The installer is not signed. Click **More info**, then **Run anyway**.

## The program says nothing / the window is empty
Check that the file is a real tachograph file. If it is, open an issue (without attaching the file).

## The viewer is slow on a large file
Version 2026.11 caches the graphs. If it is still slow, export to HTML and view the report in a browser.

## Why are the times different from the ones I know?
The graphs use UTC, like the times in the file. Add 1 hour in winter or 2 hours in summer for France.

## Can I trust the cryptographic protection?
Cards and vehicle units use 1024-bit RSA with many different keys. The secret keys are stored in the cards and units themselves, so side-channel attacks are possible. ReadEsm does not verify signatures. Please drive carefully: sticking to the law is the simplest way to avoid fines.

## Where can I report a bug?
In the [issue tracker](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/issues). Do **not** attach real tachograph files.

## Can I modify the program?
Yes, under the GPL (version 3 or later). The original copyright belongs to Andreas Gölzer: keep the notices of the source files and say which changes you made. The graphs are drawn in `fileformat/PictureGenerators`, the HTML export is in `fileformat/Reporter`, the window in `gui`.
