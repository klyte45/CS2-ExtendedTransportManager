---
key: K45::XTM.vuio[glossary.content.map.advanced.lap]
---
**Durée prévue de l'aller-retour** sous **Statistiques avancées** estime combien de minutes de jeu un véhicule met pour parcourir l'itinéraire une fois.

XTM additionne la durée de calcul de trajet de chaque segment d'itinéraire ayant des données de trajet, met à l'échelle ce total avec un facteur d'estimation fixe et ajoute une petite marge fixe par arrêt. Le résultat est converti en minutes de jeu selon la durée du jour de la ville.

Il s'agit d'une estimation de planification à partir des données de trajet, et non d'une mesure des tours réels des véhicules. Les segments sans données de trajet sont ignorés, donc les itinéraires incomplets peuvent sous-estimer le résultat. Associez la valeur au nombre de véhicules pour raisonner sur les intervalles ; le panneau ne calcule pas l'intervalle pour vous.

![Statistiques avancées des données de ligne avec la durée prévue de l'aller-retour visible](coui://xtm.k45/UI/images/xtm-sip-advanced-line-data.jpg)
