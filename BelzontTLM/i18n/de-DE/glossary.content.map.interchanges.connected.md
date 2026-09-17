---
key: K45::XTM.vuio[glossary.content.map.interchanges.connected]
---
**Linienverknüpfungen** ist eines der Overlays der linearen XTM-Karte und wird aktiviert. Neben der Linie wird ein zweites Geländer gezeichnet, in dem weitere Verkehrslinien rund um jede Haltestelle aufgeführt sind. Schilde verwenden dieselbe Linienidentität, die an anderer Stelle in XTM angezeigt wird.

Verbindungen sind nicht auf den genauen Bahnsteig beschränkt, den die angezeigte Linie verwendet. XTM durchsucht den Bahnhof oder das Gebäude, zu dem die Haltestelle gehört, die angeschlossene Straße und die unmittelbar angrenzenden Straßen. Nahegelegene Haltestellen steuern ihre Linien bei; Wartungs- und Arbeitslinien sind ausgeschlossen.

## Die Schilde lesen

Jede andere Linie erscheint einmal pro Haltestelle, auch wenn sie mehrere Bahnsteige desselben Bahnhofs anfährt. Die angezeigte Linie wird nicht wiederholt. Schilde werden nach Transportart und dann nach interner Liniennummer geordnet, wobei U-Bahn-Linien nach Zugpriorität gruppiert werden.

Wenn eine Haltestelle mehr als vier Anschlüsse hat, werden die Schilde kleiner gezeichnet. Der kurze Balken neben der Haltestelle fasst ihre Farben zusammen: eine Volltonfarbe, wenn alle übereinstimmen, Streifen für bis zu sechs Farben und Grau, wenn dort mehr als sechs verschiedene Farben zusammentreffen.

## Grenzen

**Linienverknüpfungen** und **Fahrzeuge** können nicht zusammen dargestellt werden. Wenn Sie eines der Overlays auswählen, wird das andere gelöscht, und durch das Ausblenden von Fahrzeugen werden die Verknüpfungen nicht automatisch wiederhergestellt.

Im Modus **Halbe Fahrt** kommen Verknüpfungen nur vom angezeigten Hin-Bahnsteig und werden nicht mit dem zugehörigen Rück-Bahnsteig zusammengeführt.

![Normale und kompakte Verbindungsgruppen mit gemischten Transporttypen, farbiger Zusammenfassungsleiste und einem schwebenden Tooltip](coui://xtm.k45/UI/images/xtm-map-interchanges-compact.jpg)
