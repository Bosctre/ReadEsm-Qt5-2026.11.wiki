# Lire la carte conducteur

ReadEsm ne lit pas la carte lui-même. Il faut d'abord un fichier `.ddd`, produit par un programme de lecture de cartes comme **Cardpeek**. Cette page décrit les étapes sous Linux.

## Matériel nécessaire

- Un lecteur de cartes à puce USB conforme aux normes **PC/SC** et **CCID** (et USB 2.0, FCC). L'auteur utilise un lecteur Ingenico Liteo (autour de 15 €), qui suffit.
- Le logiciel libre [Cardpeek](https://github.com/pannzh/cardpeek) (existe aussi pour Windows et macOS).

## Installer les outils (Debian / Ubuntu)

```bash
sudo apt install pcscd libccid cardpeek cardpeek-data
```

Branchez le lecteur et lancez `lsusb` : il doit afficher une ligne de ce genre :

```
Bus 00x Device 00x: ID 04e6:5810 SCM Microsystems, Inc.
```

« ID » donne le numéro du fabricant, suivi après les deux points du numéro du matériel. Si le lecteur n'apparaît pas, relancez le démon (`sudo systemctl restart pcscd`) ou redémarrez.

## Lire la carte

1. Insérez la carte conducteur dans le lecteur et lancez **Cardpeek**. Cliquez sur OK pour sélectionner le lecteur.
2. Dans le menu **Analyzer**, choisissez **Tachograph** (*Driver Tachograph Cards*).
3. À la question, cliquez sur **Export signed data file**.
4. Attendez la fin du traitement : un fichier `.ddd` est créé, de la forme `Nom_Prénoms_date.ddd`.
5. Enregistrez-le dans le dossier de votre choix (par exemple `Conducteur`).

Ouvrez-le ensuite avec ReadEsm : voir [Utilisation](FR-Utilisation).

## Problème connu avec cardpeek 0.8.4

Le script `tachograph.lua` peut s'arrêter avec `attempt to index a nil value (local 'conversion')` dans la fonction `Tacho_TEXT_8859` : l'appel à `iconv.open` échoue.

Contournement : copiez le script dans `~/.cardpeek/scripts/` et, dans cette copie, protégez l'appel avec `pcall` en utilisant le texte brut si la conversion échoue.

## Autres moyens d'obtenir un fichier

- **Fahrlinux** lit aussi les cartes conducteur sous Linux.
- **Données de l'unité embarquée** : il faut une carte d'entreprise et un appareil de téléchargement ; ReadEsm ne lit que le fichier obtenu.

> ⚠️ Le fichier contient votre nom, votre numéro de carte, les plaques des véhicules et vos trajets. Voir [Données personnelles](FR-Donnees-personnelles).
