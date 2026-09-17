---
key: K45::XTM.vuio[glossary.content.groups.fareTime.exceptions]
---
Verwenden Sie **Stundenausnahmen**, wenn ein Tarif während eines Teils des Tages vom Standard abweichen soll. **Ausnahme hinzufügen** erstellt einen einstündigen Bereich in der frühesten nicht abgedeckten Stunde und kopiert den gerundeten Standardtarif.

Legen Sie Beginn, Ende und Tarif fest. Die Stunden laufen von 0 bis 23, und beide Endpunkte sind eingeschlossen: 7 bis 9 gilt von 07:00 bis 09:59.

Der Beginn darf nicht später als das Ende liegen, und Bereiche dürfen nicht über Mitternacht hinausgehen. Nutzen Sie zwei Ausnahmen für einen Zeitraum über Nacht. Ausnahmen dürfen sich nicht überschneiden; da Endpunkte inklusiv sind, kollidieren auch Bereiche, die sich eine Stunde teilen.

XTM unterstützt höchstens 20 Ausnahmen. Bei ungültigen Bereichen wird eine Warnung angezeigt und alle aktuellen Gruppenänderungen werden vom Speichern blockiert, bis sie behoben oder entfernt werden.

Legen Sie einen Ausnahmetarif auf **0** für kostenlose Fahrt in diesem Zeitraum fest.

![Stundenausnahmen bei kostenpflichtigen und kostenlosen Bereichen](coui://xtm.k45/UI/images/xtm-fare-group-hour-exceptions.jpg)
