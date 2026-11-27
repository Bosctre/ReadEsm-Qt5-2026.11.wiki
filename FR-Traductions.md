# Traductions

ReadEsm-Qt5 est disponible en anglais et en 25 langues : les 24 langues officielles de l'UE plus le catalan et le russe.

| Code | Langue | Origine |
|---|---|---|
| fr, de, es, hu, ca, ru | français, allemand, espagnol, hongrois, catalan, russe | travaux antérieurs |
| bg, cs, da, el, et, fi, ga, hr, it, lt, lv, mt, nl, pl, pt, ro, sk, sl, sv | bulgare, tchèque, danois, grec, estonien, finnois, irlandais, croate, italien, lituanien, letton, maltais, néerlandais, polonais, portugais (Portugal), roumain, slovaque, slovène, suédois | ajoutées en 2026 avec un assistant IA |

**Les 19 langues ajoutées en 2026 n'ont pas été relues par des locuteurs natifs.** L'irlandais et le maltais sont les moins fiables. Les corrections sont les bienvenues.

## Corriger une traduction

1. Faites un fork du dépôt et ouvrez `ressources/translations/readesm_<code>.ts` (par exemple `readesm_it.ts`) dans **Qt Linguist** (`linguist` sous Linux, dans les outils Qt) ou dans un éditeur de texte.
2. Corrigez les textes en conservant les `%1`, `%2`… et les raccourcis clavier `&`.
3. Envoyez une pull request sur GitHub (ou ouvrez un ticket avec le texte corrigé).

La page d'accueil se trouve dans `greeting_<code>.xhtml`, à la racine du dépôt.

## Ajouter une nouvelle langue

1. Copiez `ressources/translations/readesm_fr.ts` vers `readesm_<code>.ts` et réglez `language="xx_XX"` sur la première ligne.
2. Traduisez-le. CMake construit automatiquement le fichier `.qm`.
3. Copiez `greeting_de.xhtml` vers `greeting_<code>.xhtml`, traduisez-le et ajoutez ceci à `readesm.qrc` :

```xml
<qresource lang="xx">
	<file alias="greeting.xhtml">greeting_xx.xhtml</file>
</qresource>
```

Testez avec `readesm -l xx carte.ddd`.

## Que sont les fichiers `.ts` et `.qm` ?
Les fichiers `.ts` sont les sources de traduction modifiables (ils appartiennent à Git). Les fichiers `.qm` sont la version compilée que le programme charge ; ils sont produits à la compilation et ne doivent pas être commités.
