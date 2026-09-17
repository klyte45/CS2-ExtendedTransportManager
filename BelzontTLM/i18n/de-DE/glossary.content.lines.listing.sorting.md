---
key: K45::XTM.vuio[glossary.content.lines.listing.sorting]
---
## Sortierschlüssel

Öffnen Sie **Linien sortieren**, um die interne Liniennummer, das Linienkürzel, die Linienlänge, die historische Nutzung, Fahrgäste oder Fracht pro Monat oder den Planungsstatus auszuwählen.

![Menü „Linien sortieren“ mit jedem Sortierschlüssel und dem Richtungspfeil](coui://xtm.k45/UI/images/xtm-listing-sort-menu.jpg)

Der Standardwert ist die interne Liniennummer mit kleineren Nummern zuerst.

**Linienkürzel** verwendet eine natürliche Textreihenfolge ohne Berücksichtigung der Groß- und Kleinschreibung. Wenn eine Linie kein Kürzel hat, wird ihre interne Nummer als sortierbare Kennung verwendet.

**Linienauslastung** verwendet die höchste nicht veraltete historische Belegung, die auf der gesamten Linie aufgezeichnet wurde. Seine Hauptrichtung stellt die am stärksten frequentierten Linien an die erste Stelle.

**Fahrgäste/Fracht pro Monat** beginnt ebenfalls mit dem höchsten Wert zuerst. Fahrgast- und Frachtwerte bleiben weiterhin in ihren separaten Transportgruppen.

**Planungsstatus** beginnt mit Tag und Nacht, dann nur Tag, nur Nacht und deaktiviert.

## Richtung und Gruppierung

Wenn Sie einen anderen Schlüssel auswählen, wird die primäre Richtung dieses Schlüssels übernommen. Durch erneutes Auswählen desselben Schlüssels wird die Reihenfolge umgekehrt. Der Pfeil gibt also die aktuelle Richtung an, aber nicht jeder Schlüssel beginnt beim kleinsten Zahlenwert: Nutzung und Fahrgast-/Frachtsortierung beginnen bewusst beim höchsten Wert.

Die Transportgruppierung bleibt immer erhalten. Die Sortierung ordnet Karten innerhalb jedes Bus-, Straßenbahn-, Zug-, Schiffs- oder anderen Verkehrsabschnitts neu; es entsteht kein einheitliches stadtweites Ranking.

Wenn sich Live-Liniendaten nach der Sortierung ändern, wählen Sie den Sortierschlüssel erneut aus, wenn Sie die genaue Reihenfolge aktualisieren müssen.
