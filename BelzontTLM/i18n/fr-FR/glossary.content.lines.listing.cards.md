---
key: K45::XTM.vuio[glossary.content.lines.listing.cards]
---
## Identité et apparence

La bande diagonale colorée indique l'**identifiant d'affichage** de l'itinéraire. Un acronyme non vide est prioritaire ; sinon, le numéro d'itinéraire interne est affiché. Sélectionnez l'identifiant pour modifier les deux valeurs.

![Carte de ligne avec la bande d'identifiant, l'écusson, le nom, le type, les statistiques et la bande d'horaire](coui://xtm.k45/UI/images/xtm-line-card-anatomy.jpg)

Le petit écusson en dessous montre l'icône de transport. Sa forme suit le mode de transport, les itinéraires de fret reçoivent un badge fret, et le service jour seulement, nuit seulement ou désactivé reçoit un badge d'état coloré.

Sélectionnez l'écusson pour ouvrir le sélecteur de couleurs. Choisir une couleur crée un forçage de couleur fixe. Lorsque l'itinéraire a une palette affectée et que la carte reconnaît un forçage fixe, **Restaurer la couleur de la palette** rend le contrôle à la coloration automatique.

Sélectionnez le nom de l'itinéraire pour le renommer sur place. Quitter l'éditeur valide un nom modifié et non vide ; Échap annule la modification.

![Commandes d'édition de carte avec l'éditeur d'identifiant, le champ nom et le sélecteur de couleurs](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Type et détails

Sous le nom, la carte identifie le type localisé de ligne passagers ou d'itinéraire de fret. Sélectionnez **Détails** pour cibler cet itinéraire et ouvrir son panneau d'informations de sélection.

## Longueur, demande et véhicules

Une carte activée affiche la longueur de l'itinéraire suivie de sa statistique mensuelle passagers ou fret. Les valeurs passagers sont formatées comme un nombre avec l'étiquette passagers du mode. Les valeurs de fret sont formatées comme un poids localisé.

La ligne suivante montre le nombre de véhicules actifs de l'itinéraire et une plage d'occupation historique. La plage est l'occupation effective minimale et maximale trouvée sur les arrêts de l'itinéraire et six tranches de quatre heures. Les tranches antérieures à hier sont ignorées.

La plage utilise des pourcentages à une décimale. Sa couleur de fond suit la valeur maximale, ce qui facilite le repérage des itinéraires très occupés. Un nouvel itinéraire ou un itinéraire sans historique utilisable peut afficher **0,0%~0,0%**.

Les cartes désactivées affichent toujours la longueur de l'itinéraire, mais masquent la statistique passagers ou fret et remplacent les données véhicules et occupation par **Ligne désactivée**.

## Commandes de service

La bande en bas change directement l'itinéraire entre Jour et nuit, Jour seulement, Nuit seulement et Désactivé. Le bouton en surbrillance est l'état actuel. Modifier ces commandes met aussi à jour le filtre d'état de service qui inclut la carte.
