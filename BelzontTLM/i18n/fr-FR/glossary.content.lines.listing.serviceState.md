---
key: K45::XTM.vuio[glossary.content.lines.listing.serviceState]
---
## Quatre états de service

La liste reconnaît **Jour et nuit**, **Jour seulement**, **Nuit seulement** et **Désactivé**.

Une ligne marquée comme inactive est toujours classée comme désactivée, même si elle conserve encore un horaire jour ou nuit précédent. Les lignes actives utilisent leur horaire pour déterminer l'un des trois autres états.

## Filtrage par état de service

Chaque bouton d'état fonctionne comme une bascule d'inclusion. Les états sélectionnés restent visibles ; les états désélectionnés sont masqués. Les filtres d'état de service se combinent avec les filtres de mode de transport, donc une carte doit passer les deux ensembles de choix.

Les préréglages **Lignes passagers** et **Itinéraires de fret** conservent la sélection actuelle d'état de service. **Afficher tout** et **Tout masquer** réinitialisent les deux familles de filtres.

## Changer le service depuis une carte

Chaque carte a quatre boutons d'horaire dans cet ordre : Jour et nuit, Jour seulement, Nuit seulement et Désactivé. Sélectionner un horaire active la ligne et applique cet horaire. Sélectionner Désactivé arrête le service sans supprimer l'itinéraire ni modifier son trajet.

Les cartes désactivées sont grisées, indiquent leur longueur et remplacent les informations normales sur véhicule et occupation par **Ligne désactivée**. Les cartes jour seulement utilisent une teinte jaune pâle, les cartes nuit seulement du violet, et les cartes jour et nuit le texte clair normal.

![Cartes dans les états jour et nuit, jour seulement, nuit seulement et désactivé](coui://xtm.k45/UI/images/xtm-line-card-anatomy.jpg)
