---
key: K45::XTM.vuio[glossary.content.start.settings.localization]
---
## Traductions intégrées

XTM charge l'anglais comme langue de base pour chaque locale de jeu prise en charge. Le paquet actuel contient aussi des traductions CSV en portugais (Brésil) et en coréen.

Lorsqu'une clé traduite est manquante ou vide, la valeur CSV anglaise est utilisée.

## Fichiers CSV

Le fichier principal **i18n.csv** contient des colonnes de langue. Un fichier de langue distinct tel que **ko-KR.csv** n'est utilisé que lorsque cette langue n'a pas de colonne dans le fichier principal.

Les fichiers CSV sont séparés par des tabulations et exigent une ligne d'en-tête. Conservez inchangés les espaces réservés de formatage tels que les accolades. Utilisez les séquences littérales \n et \t lorsqu'une valeur CSV a besoin d'un saut de ligne ou d'une tabulation.

## Corps de glossaire Markdown

Les longues entrées de glossaire utilisent un fichier Markdown par clé sous **i18n/en-US**. Les autres langues peuvent superposer des entrées individuelles dans leur propre dossier de langue. Un fichier Markdown traduit manquant conserve automatiquement le corps anglais.

Chaque fichier Markdown exige un frontmatter contenant **key:** ou **entry:** suivi de la clé de localisation assemblée.

Les corps Markdown se chargent après les entrées CSV, donc un fichier Markdown remplace une valeur CSV ayant la même clé.

## Tester les traductions

Utilisez **Aller au dossier des traductions** pour ouvrir le répertoire i18n XTM installé. Après avoir modifié un fichier, utilisez **Recharger les traductions** pour supprimer et reconstruire toutes les sources de localisation XTM sans redémarrer le jeu.

![Page d'options avec le dossier des traductions et les boutons de rechargement à côté des raccourcis forum, dépôt et dossier des journaux](coui://xtm.k45/UI/images/xtm-settings-localization-support.jpg)

Si un texte déjà ouvert ne se rafraîchit pas visuellement, fermez et rouvrez ce panneau après le rechargement.
