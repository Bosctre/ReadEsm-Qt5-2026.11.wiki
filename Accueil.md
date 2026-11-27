# Aide de ReadEsm-Qt5

**ReadEsm-Qt5** lit les fichiers de données des chronotachygraphes numériques (`.ddd`, `.esm`, `.tgd`) issus des cartes conducteur et des unités embarquées, et en fait un rapport lisible : un graphique d'activité de 0 à 24 h pour chaque jour, un récapitulatif mensuel, les événements, les défauts, les véhicules utilisés et les lieux.

C'est un portage de ReadESM d'Andreas Gölzer vers Qt 6 (Qt 5.15 toujours pris en charge), pour Debian 13, Ubuntu et Windows. Logiciel libre, GPL v3 ou ultérieure.

🇬🇧 [English version](Home)

## Par où commencer

| Je veux… | Page |
|---|---|
| Installer le programme | [Installation](FR-Installation) |
| Lire ma carte conducteur et obtenir un fichier `.ddd` | [Lire la carte conducteur](FR-Lire-la-carte) |
| Ouvrir un fichier et utiliser le programme | [Utilisation](FR-Utilisation) |
| Comprendre ce que montre le rapport | [Comprendre le rapport](FR-Comprendre-le-rapport) |
| Trouver la réponse à un problème courant | [FAQ](FR-FAQ) |
| Corriger ou ajouter une traduction | [Traductions](FR-Traductions) |
| Savoir ce que je peux faire des fichiers `.ddd` | [Données personnelles](FR-Donnees-personnelles) |
| Trouver les textes réglementaires et d'autres ressources | [Réglementation et liens](FR-Reglementation-et-liens) |

## Démarrage rapide

1. Téléchargez l'installateur de votre système sur les [Releases GitHub](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/releases) ou sur [SourceForge](https://sourceforge.net/projects/readesm-qt5-2026-11/files/).
2. Lisez votre carte conducteur avec un lecteur PC/SC et [Cardpeek](https://github.com/pannzh/cardpeek) pour obtenir un fichier `.ddd`.
3. Lancez ReadEsm et choisissez **Fichier → Ouvrir**, ou tapez `readesm carte.ddd rapport.html`.

> ⚠️ Un fichier `.ddd` contient des données personnelles. Ne publiez jamais de vrais fichiers ni de rapports : voir [Données personnelles](FR-Donnees-personnelles).

## Liens

- Code source et suivi des problèmes : <https://github.com/Bosctre/ReadEsm-Qt5-2026.11>
- Téléchargements : <https://sourceforge.net/projects/readesm-qt5-2026-11/>
- Projet d'origine : <https://sourceforge.net/projects/readesm/>
