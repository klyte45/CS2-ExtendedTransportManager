---
key: K45::XTM.vuio[glossary.content.lines.listing.sorting]
---
## Clés de tri

Ouvrez **Trier les lignes** pour choisir le numéro de ligne interne, l'acronyme de la ligne, la longueur de la ligne, l'utilisation historique, les passagers ou le fret par mois, ou l'état de planification.

![Menu Trier les lignes ouvert avec chaque clé de tri et la flèche de direction](coui://xtm.k45/UI/images/xtm-listing-sort-menu.jpg)

La valeur par défaut est le numéro de ligne interne, avec les plus petits nombres en premier.

**Acronyme de la ligne** utilise un ordre de texte naturel, sans distinction de casse. Si une ligne n'a pas d'acronyme, son numéro interne sert d'identifiant triable.

**Utilisation de la ligne** utilise l'occupation historique non périmée la plus élevée enregistrée sur l'itinéraire. Sa direction principale place d'abord les lignes les plus fréquentées.

**Passagers/Fret par mois** commence aussi par la valeur la plus élevée. Les valeurs passagers et fret restent toujours dans leurs groupes de transport distincts.

**État de planification** commence par Jour et nuit, puis Jour seulement, Nuit seulement et Désactivé.

## Direction et regroupement

Sélectionner une clé différente applique la direction principale de cette clé. Resélectionner la même clé l'inverse. La flèche indique donc la direction actuelle, mais toutes les clés ne partent pas de la plus petite valeur numérique : l'utilisation et le tri passagers/fret partent volontairement de la valeur la plus élevée.

Le regroupement par transport est toujours conservé. Le tri réordonne les cartes dans chaque section bus, tramway, train, navire ou autre mode ; il ne produit pas un classement mixte à l'échelle de la ville.

Si les données d'itinéraire en direct changent après le tri, resélectionnez la clé de tri lorsque vous devez actualiser l'ordre exact.
