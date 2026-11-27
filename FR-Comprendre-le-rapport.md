# Comprendre le rapport

Le rapport (fenêtre ou export HTML) commence par une table des matières, puis liste les blocs du fichier. Les noms suivent le règlement européen (voir [Réglementation et liens](FR-Reglementation-et-liens)).

## Graphique d'activité quotidien

Chaque jour est dessiné sur une échelle de 0 à 24 h (UTC) :

| Couleur | Signification |
|---|---|
| Vert | Conduite |
| Jaune | Travail |
| Noir | Disponibilité |
| Rouge | Pause / repos |
| Orange | Pause courte |
| Violet | Inconnu |

Sous chaque graphique, la liste des **changements d'activité** donne l'heure, l'activité, la fente (conducteur ou convoyeur), l'état d'insertion de la carte et les données brutes.

## Récapitulatif mensuel

Pour chaque mois, un tableau **Timesheet** donne les temps de conduite, de travail, de repos et de disponibilité, avec une ligne **Summary** à la fin.

## Autres sections d'une carte conducteur

| Section | Contenu |
|---|---|
| Identification de la carte | Numéro de carte, pays et autorité émettrice, validité, titulaire |
| Informations sur le permis de conduire | Numéro et pays de délivrance du permis |
| Données d'activité du conducteur | Les enregistrements quotidiens : date, distance, changements d'activité |
| Véhicules utilisés | Plaques d'immatriculation, valeurs du compteur kilométrique, première et dernière utilisation |
| Lieux | Où les périodes de travail quotidiennes ont commencé et fini |
| Événements et défauts | Événements enregistrés (par exemple excès de vitesse, conflit de cartes) et défauts, avec leur heure et leur véhicule |
| Conditions spécifiques | Traversée en ferry/train, périodes hors champ |
| Données d'activité de contrôle | Dernier contrôle sur route |
| Téléchargement de la carte | Dernier téléchargement de la carte |
| Certificats | Certificats de la carte et de l'autorité de certification |

Les emplacements vides d'événements, de défauts et de conditions spécifiques ne sont pas listés.

## Quelle quantité de données sur la carte ?

Une carte conducteur contient entre 5548 et 13780 octets de données d'activité. Pour la plupart des conducteurs, cela représente environ un an d'enregistrements (une vraie carte lue avec cette version contenait 484 jours), et moins de jours si l'activité change très souvent.

## Limites

- Les signatures des blocs de données **ne sont pas vérifiées** : ReadEsm ne fait que lire et afficher les données.
- Le rapport n'est pas un document officiel et ne remplace ni les impressions légales ni un téléchargement fait par un organisme habilité.
