---
key: K45::XTM.vuio[glossary.content.lines.stopOrder.symmetric]
---
XTM détecte un itinéraire aller-retour lorsque les arrêts en positions miroir partagent la même gare ou le même bâtiment parent. La détection utilise l'ordre de l'itinéraire et l'identité du parent ; elle ne compare pas les noms, la distance ni la direction du quai.

Lorsque **Demi-trajet** est activé et que les véhicules sont masqués, la carte linéaire affiche l'itinéraire depuis son premier arrêt jusqu'au terminus médian. Les quais intermédiaires aller et retour partagent un marqueur d'arrêt scindé. Survolez-le pour inspecter les passagers ou le fret en attente dans chaque direction.

Un triangle à côté d'un arrêt sélectionné indique si son quai appartient au sens aller ou retour. Les valeurs d'occupation des segments utilisent des flèches bas et haut pour les deux directions.

Activez les véhicules ou désactivez **Demi-trajet** pour voir la boucle complète. Modifier le premier arrêt peut changer ou désactiver la détection de symétrie, car cela fait pivoter les positions utilisées pour l'appariement.

![Modes d'affichage demi-trajet et aller-retour de la même ligne](coui://xtm.k45/UI/images/xtm-linear-map-switch.jpg)
