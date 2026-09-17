---
key: K45::XTM.vuio[glossary.content.groups.incompatibilities.external]
---
Für jede Mitgliedslinie erwartet XTM, dass die Fahrzeugmodellliste genau mit den Kompositionen der Gruppe übereinstimmt, einschließlich Reihenfolge sowie Primär- und Sekundärmodellen. Vanilla-Aktionen oder ein anderer Mod können durch das Umschreiben dieser Liste zu Konflikten führen.

XTM prüft verwaltete Linien regelmäßig und wendet die Kompositionen der Gruppe nach einer Abweichung normalerweise erneut an. Ticketpreiskonflikte werden gesondert behandelt; dieser Watchdog überwacht nur die Modellauswahl.

## Konfliktabschaltung

**Nach der sechzehnten erkannten Abweichung stoppt XTM die Durchsetzung der Fahrzeugmodellgruppe für diese einzelne Linie.** Die ersten fünfzehn Abweichungen können eine erneute Anwendung auslösen; andere Mitglieder laufen normal weiter.

Derzeit gibt es keine sichtbare Konfliktwarnung. Entfernen oder deaktivieren Sie die Quelle der widersprüchlichen Änderungen, bearbeiten Sie dann die Gruppe oder entfernen Sie die betroffene Linie und weisen Sie sie neu zu, um die Durchsetzung fortzusetzen. Durch das Neuladen der Stadt wird dieser vorübergehende Konfliktzustand ebenfalls aufgehoben.
