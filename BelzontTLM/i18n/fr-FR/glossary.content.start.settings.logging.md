---
key: K45::XTM.vuio[glossary.content.start.settings.logging]
---
## Niveaux de journalisation

**Normal** enregistre les informations ordinaires, les avertissements et les erreurs, et est recommandé pour le jeu habituel.

**Debug** ajoute des messages de diagnostic des fonctionnalités XTM. **Trace** ajoute une activité détaillée d'événements, de localisation, de sérialisation et de traitement. **Verbose** est extrêmement verbeux et ne doit être utilisé que brièvement sur demande.

Chaque entrée de journal XTM inclut l'identifiant XTM, la version complète du mod et le niveau du message.

## Traces de pile et fenêtres d'erreur

Les commandes de traces de pile et de fenêtres d'erreur sont disponibles lorsque la journalisation Debug, Trace ou Verbose est sélectionnée. Les traces de pile ajoutent le détail de l'emplacement du code aux exceptions journalisées. Les fenêtres d'erreur permettent aux erreurs du journaliseur XTM d'apparaître dans l'interface du jeu.

Revenir à la journalisation Normal désactive les deux effets.

![Section Journalisation des options XTM avec le sélecteur de niveau, les traces de pile et les fenêtres d'erreur](coui://xtm.k45/UI/images/xtm-settings-diagnostics.jpg)

## Signaler un problème

Notez la version du mod, sélectionnez Debug, reproduisez le problème une fois, et utilisez **Aller au dossier des journaux**. Envoyez le journal XTM avec les étapes qui ont déclenché le problème et les versions pertinentes du jeu et des mods.

Utilisez Trace uniquement lorsque Debug est insuffisant. Évitez de laisser Verbose activé. Remettez la journalisation sur Normal après avoir collecté le rapport.
