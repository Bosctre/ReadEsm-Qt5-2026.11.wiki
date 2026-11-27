# Translations

ReadEsm-Qt5 is available in English and in 25 languages: all 24 official EU languages plus Catalan and Russian.

| Code | Language | Origin |
|---|---|---|
| fr, de, es, hu, ca, ru | French, German, Spanish, Hungarian, Catalan, Russian | earlier work |
| bg, cs, da, el, et, fi, ga, hr, it, lt, lv, mt, nl, pl, pt, ro, sk, sl, sv | Bulgarian, Czech, Danish, Greek, Estonian, Finnish, Irish, Croatian, Italian, Lithuanian, Latvian, Maltese, Dutch, Polish, Portuguese (Portugal), Romanian, Slovak, Slovenian, Swedish | added in 2026 with an AI assistant |

**The 19 languages added in 2026 have not been reviewed by native speakers.** Irish and Maltese are the least reliable. Corrections are very welcome.

## Correct a translation

1. Fork the repository and open `ressources/translations/readesm_<code>.ts` (for example `readesm_it.ts`) in **Qt Linguist** (`linguist` on Linux, in the Qt Tools), or in any text editor.
2. Fix the texts, keeping `%1`, `%2`… and the `&` keyboard shortcuts.
3. Send a pull request on GitHub (or open an issue with the corrected text).

The welcome page is in `greeting_<code>.xhtml` at the repository root.

## Add a new language

1. Copy `ressources/translations/readesm_fr.ts` to `readesm_<code>.ts` and set `language="xx_XX"` on the first line.
2. Translate it. CMake builds the `.qm` file automatically.
3. Copy `greeting_de.xhtml` to `greeting_<code>.xhtml`, translate it and add this to `readesm.qrc`:

```xml
<qresource lang="xx">
	<file alias="greeting.xhtml">greeting_xx.xhtml</file>
</qresource>
```

Test with `readesm -l xx card.ddd`.

## What are the `.ts` and `.qm` files?
`.ts` files are the editable translation sources (they belong in Git). `.qm` files are the compiled version that the program loads; they are generated at build time and must not be committed.
