# FAQ

## Où trouver la documentation du format de fichier ?
Dans la législation européenne (JO L 207, 2002, p. 1–252), disponible en plusieurs langues. Des règlements ultérieurs l'ont modifiée, notamment pour les nouveaux tachygraphes « intelligents ». Voir [Réglementation et liens](FR-Reglementation-et-liens).

## Comment obtenir les données d'une carte conducteur ?
Avec un lecteur de cartes à puce et Cardpeek : voir [Lire la carte conducteur](FR-Lire-la-carte).

## Comment obtenir les données d'une unité embarquée ?
Il faut une carte d'entreprise et un appareil de téléchargement. L'auteur d'origine a écrit un petit programme Python pour le téléchargement série (`loadvu.py`), dans le dépôt d'origine de ReadESM ; il n'est pas testé avec les unités embarquées récentes.

## L'icône du programme manque dans le menu GNOME
Installez le paquet (`.deb`) ou compilez avec `-DCMAKE_INSTALL_PREFIX=/usr`. Voir [Installation](FR-Installation).

## Je vois des messages `Gtk-WARNING` dans le terminal à l'ouverture d'un fichier
Ces messages viennent de la boîte de dialogue GTK de votre bureau (niveau système), pas de ReadEsm, et sont sans gravité. Ils apparaissent avec Qt 5 comme avec Qt 6. Si l'un d'eux mentionne un chargeur d'images manquant, ceci peut aider : `sudo apt install librsvg2-common shared-mime-info adwaita-icon-theme`.

## Windows affiche un avertissement quand je lance l'installateur
L'installateur n'est pas signé. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Le programme n'affiche rien / la fenêtre est vide
Vérifiez que le fichier est bien un fichier de chronotachygraphe. Si c'est le cas, ouvrez un ticket (sans joindre le fichier).

## Le visualiseur est lent sur un gros fichier
La version 2026.11 met les graphiques en cache. Si c'est encore lent, exportez en HTML et consultez le rapport dans un navigateur.

## Pourquoi les heures diffèrent de celles que je connais ?
Les graphiques utilisent l'UTC, comme les heures du fichier. Ajoutez 1 heure en hiver ou 2 heures en été pour la France.

## Peut-on se fier à la protection cryptographique ?
Les cartes et les unités embarquées utilisent du RSA 1024 bits avec de nombreuses clés différentes. Les clés secrètes sont stockées dans les cartes et les unités elles-mêmes, donc des attaques par canaux auxiliaires sont possibles. ReadEsm ne vérifie pas les signatures. Conduisez prudemment : respecter la loi est le moyen le plus simple d'éviter les amendes.

## Où signaler un problème ?
Dans le [suivi des problèmes](https://github.com/Bosctre/ReadEsm-Qt5-2026.11/issues). Ne joignez **pas** de vrais fichiers de chronotachygraphe.

## Puis-je modifier le programme ?
Oui, selon la GPL (version 3 ou ultérieure). Le copyright d'origine appartient à Andreas Gölzer : conservez les mentions des fichiers sources et indiquez les modifications que vous faites. Les graphiques sont dessinés dans `fileformat/PictureGenerators`, l'export HTML est dans `fileformat/Reporter`, la fenêtre dans `gui`.
