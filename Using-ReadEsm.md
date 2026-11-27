# Using ReadEsm

## Graphical mode

- Start ReadEsm from the application menu (or type `readesm` in a terminal).
- Choose **File → Open…** and select your `.ddd` file.
- The window shows the report with the daily activity graphs. The **show** and **hide** links open and close the list of records of each day.
- **File → Export as HTML…** saves the report as an HTML file; **Print…** prints it.

You can also start the program with a file name: `readesm card.ddd` opens it directly in the window.

## Command line (no display needed)

```bash
readesm card.ddd                  # open the window
readesm card.ddd report.html      # write an HTML report
readesm -f html card.ddd -        # HTML on standard output
readesm --help                    # list the options
```

If you give two file names, the first is the tachograph file and the second is the target file.

## Language

The interface and the HTML export follow the language of your system. To force another language use `-l`:

```bash
readesm -l fr card.ddd
```

Available codes: `bg, ca, cs, da, de, el, es, et, fi, fr, ga, hr, hu, it, lt, lv, mt, nl, pl, pt, ro, ru, sk, sl, sv`. Any other value gives English. See [Translations](Translations).

## Time zone

The graphs and times are drawn in **UTC**, like the times stored in the file. In summer, local time in France is UTC+2.

## Supported files

Card files `.ddd` (CardPeek format) and standard ESM files `.esm`, `.tgd`, `.add`.
