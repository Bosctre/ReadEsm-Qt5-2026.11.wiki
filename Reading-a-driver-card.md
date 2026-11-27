# Reading a driver card

ReadEsm does not read the card itself. You first need a `.ddd` file, produced by a card-reading program such as **Cardpeek**. This page shows the steps on Linux.

## What you need

- A USB smart card reader that complies with **PC/SC** and **CCID** (and USB 2.0, FCC). The author uses an Ingenico Liteo reader (around €15), which is enough.
- The free software [Cardpeek](https://github.com/pannzh/cardpeek) (also available for Windows and macOS).

## Install the tools (Debian / Ubuntu)

```bash
sudo apt install pcscd libccid cardpeek cardpeek-data
```

Plug in the reader and run `lsusb`: it should show a line like

```
Bus 00x Device 00x: ID 04e6:5810 SCM Microsystems, Inc.
```

"ID" is the manufacturer number, followed after the colon by the device number. If the reader is not shown, restart the daemon (`sudo systemctl restart pcscd`) or reboot.

## Read the card

1. Insert the driver card in the reader and start **Cardpeek**. Click OK to select the reader.
2. In the **Analyzer** menu choose **Tachograph** (*Driver Tachograph Cards*).
3. When asked, click **Export signed data file**.
4. Wait until processing is finished: a `.ddd` file is created, named like `Surname_Firstnames_date.ddd`.
5. Save it in a folder of your choice (for example `Driver`).

Then open it with ReadEsm: see [Using ReadEsm](Using-ReadEsm).

## Known problem with cardpeek 0.8.4

The script `tachograph.lua` may stop with `attempt to index a nil value (local 'conversion')` in the function `Tacho_TEXT_8859`: the call to `iconv.open` fails.

Workaround: copy the script to `~/.cardpeek/scripts/` and, in that copy, protect the call with `pcall`, using the plain text if the conversion fails.

## Other ways to get a file

- **Fahrlinux** also reads driver cards on Linux.
- **Vehicle unit data** needs a company card and a download device; ReadEsm only reads the resulting file.

> ⚠️ The file contains your name, card number, vehicle plates and trips. See [Privacy](Privacy).
