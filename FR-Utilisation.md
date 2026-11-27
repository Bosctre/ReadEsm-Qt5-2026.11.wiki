# Utilisation de ReadEsm

## Mode graphique

- Lancez ReadEsm depuis le menu des applications (ou tapez `readesm` dans un terminal).
- Choisissez **Fichier → Ouvrir…** et sélectionnez votre fichier `.ddd`.
- La fenêtre affiche le rapport avec les graphiques d'activité de chaque jour. Les liens **show** et **hide** ouvrent et referment la liste des enregistrements de chaque jour.
- **Fichier → Exporter en HTML…** enregistre le rapport au format HTML ; **Imprimer…** l'imprime.

On peut aussi lancer le programme avec un nom de fichier : `readesm carte.ddd` l'ouvre directement dans la fenêtre.

## Ligne de commande (sans écran)

```bash
readesm carte.ddd                  # ouvre la fenêtre
readesm carte.ddd rapport.html     # écrit un rapport HTML
readesm -f html carte.ddd -        # HTML sur la sortie standard
readesm --help                     # liste des options
```

Avec deux noms de fichier, le premier est le fichier du chronotachygraphe et le second le fichier de destination.

## Langue

L'interface et l'export HTML suivent la langue du système. Pour en forcer une autre, utilisez `-l` :

```bash
readesm -l fr carte.ddd
```

Codes disponibles : `bg, ca, cs, da, de, el, es, et, fi, fr, ga, hr, hu, it, lt, lv, mt, nl, pl, pt, ro, ru, sk, sl, sv`. Toute autre valeur donne l'anglais. Voir [Traductions](FR-Traductions).

## Fuseau horaire

Les graphiques et les heures sont en **UTC**, comme les heures enregistrées dans le fichier. En France, l'heure locale est UTC+1 en hiver et UTC+2 en été.

## Fichiers pris en charge

Fichiers de carte `.ddd` (format CardPeek) et fichiers ESM standard `.esm`, `.tgd`, `.add`.
