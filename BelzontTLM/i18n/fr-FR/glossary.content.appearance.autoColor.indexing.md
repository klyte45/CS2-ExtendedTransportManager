---
key: K45::XTM.vuio[glossary.content.appearance.autoColor.indexing]
---
Pour une affectation valide et non vide, XTM sélectionne une couleur de palette à partir du **numéro d'itinéraire interne**. L'itinéraire 1 utilise la première couleur, l'itinéraire 2 la deuxième, et la séquence recommence après la dernière couleur.

L'itinéraire 0 revient à la dernière couleur, et les numéros d'itinéraire négatifs parcourent la séquence à rebours. L'identifiant d'affichage, l'acronyme et le nom n'affectent pas l'indexation.

Modifier le numéro interne peut changer la couleur de l'itinéraire. Modifier ou réorganiser une palette change la couleur représentée par chaque position.

Un itinéraire avec **Utiliser une couleur fixe** ignore les changements d'affectation, de numéro et de palette jusqu'à la suppression de cette option. Si une affectation est désactivée, manquante ou vide, le retour au contrôle par palette peut laisser la couleur actuelle inchangée.

![Positions de la palette correspondant aux numéros d'itinéraire](coui://xtm.k45/UI/images/xtm-palette-indexing.jpg)
