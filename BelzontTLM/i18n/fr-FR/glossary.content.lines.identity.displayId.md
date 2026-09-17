---
key: K45::XTM.vuio[glossary.content.lines.identity.displayId]
---
L'**identifiant d'affichage**, aussi appelé acronyme de ligne ou identifiant d'itinéraire dans certaines commandes, est un texte facultatif affiché à la place du numéro d'itinéraire interne.

Sélectionnez l'identifiant sur une carte de liste XTM pour modifier ensemble l'acronyme et le numéro interne. L'acronyme peut aussi être modifié dans la section **Données de la ligne** de l'itinéraire sélectionné. Effacez-le pour que les noms générés et les écussons XTM reviennent au numéro interne.

![Éditeur d'identifiant ouvert sur une carte de ligne, avec les champs acronyme et numéro interne](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Priorité

Un nom d'itinéraire personnalisé reste indépendant et n'est pas remplacé par l'identifiant. Lorsque le jeu génère un nom d'itinéraire, un identifiant non vide est utilisé comme jeton numérique ; sinon le numéro interne est utilisé.

XTM applique la même règle « identifiant d'abord » pour les écussons dans la carte linéaire, les rapports d'occupation, les groupes tarifaires, les groupes de modèles de véhicules et les détails de segments. La liste l'affiche à côté de l'écusson de transport. La sélection automatique des couleurs et le tri numérique utilisent toujours le numéro d'itinéraire interne.

Gardez les identifiants courts. Le texte de l'écusson est réduit pour tenir, et la valeur stockée a une petite limite d'octets UTF-8.
