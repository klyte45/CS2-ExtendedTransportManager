---
key: K45::XTM.vuio[glossary.content.statistics.occupancy.howCalculated]
---
XTM enregistre l'occupation historique lorsqu'un véhicule passagers ou fret termine l'embarquement et commence à se diriger vers son prochain arrêt. L'échantillon appartient au segment dirigé qui commence à l'arrêt de départ.

Chaque segment a six périodes : **00:00–04:00**, **04:00–08:00**, **08:00–12:00**, **12:00–16:00**, **16:00–20:00** et **20:00–24:00**. **Heure actuelle** sélectionne la période contenant l'heure de simulation actuelle. **Moyenne quotidienne** est la moyenne simple des périodes non périmées.

## Lissage orienté pics

Un échantillon au-dessus de la valeur stockée la remplace immédiatement. Un échantillon inférieur mélange 70 % de la valeur précédente avec 30 % du nouvel échantillon. La capacité suit la même règle. Cela révèle rapidement une affluence soudaine, tandis que des départs plus calmes répétés réduisent progressivement l'historique.

Une période devient périmée lorsque son dernier échantillon est antérieur à hier. Les périodes périmées apparaissent comme des lacunes dans les graphiques et sont exclues des moyennes, des plages de liste et des classements. Les valeurs de carte manquantes ou périmées apparaissent actuellement comme 0 %.

![Historique d'occupation de segment avec six périodes de quatre heures et la moyenne quotidienne non périmée](coui://xtm.k45/UI/images/xtm-linear-map-segment-detail.jpg)
