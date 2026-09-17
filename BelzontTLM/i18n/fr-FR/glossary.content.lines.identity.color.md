---
key: K45::XTM.vuio[glossary.content.lines.identity.color]
---
Chaque itinéraire a une couleur actuelle. XTM peut soit conserver une **couleur fixe** choisie pour cet itinéraire, soit laisser une palette de ville affectée la contrôler.

Dans le panneau d'informations de sélection de l'itinéraire, activez **Utiliser une couleur fixe** pour afficher le sélecteur de couleurs. Dans la liste XTM, choisir une nouvelle couleur depuis l'écusson de la carte rend automatiquement cet itinéraire fixe. Un itinéraire fixe conserve sa couleur lorsque son numéro interne, sa palette affectée ou le contenu de la palette changent.

## Couleur contrôlée par la palette

Les palettes sont affectées par type de transport, séparément pour les lignes passagers et les itinéraires de fret, sur l'écran **Palettes disponibles**. Les types passagers bus, tramway, métro, train, navire, avion et ferry prennent en charge les affectations. Les affectations fret sont disponibles pour les itinéraires train, navire et avion.

Seules les palettes enregistrées dans la bibliothèque de palettes de la ville actuelle peuvent être affectées. Les palettes de bibliothèque importées ou fournies doivent d'abord être ajoutées à la ville.

Pour une affectation valide et non vide, le numéro d'itinéraire interne sélectionne une entrée de palette et recommence au début de la palette si nécessaire. L'identifiant d'affichage n'affecte pas cette sélection.

Désactivez **Utiliser une couleur fixe**, ou sélectionnez **Restaurer la couleur de la palette** sur une carte de liste lorsqu'elle est proposée, pour renvoyer l'itinéraire au contrôle par palette. Si la coloration automatique est désactivée pour ce type de transport, ou si sa palette est manquante ou vide, la suppression du forçage fixe ne sélectionne pas de nouvelle couleur ; la couleur actuelle peut rester.
