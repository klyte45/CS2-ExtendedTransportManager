---
key: K45::XTM.vuio[glossary.content.appearance.autoColor.indexing]
---
Für eine gültige, nicht leere Zuweisung wählt XTM eine Palettenfarbe anhand der **internen Liniennummer**. Linie 1 verwendet die erste Farbe, Linie 2 die zweite, und nach der letzten Farbe beginnt die Sequenz von vorn.

Linie 0 springt zur letzten Farbe, und negative Liniennummern laufen in der Sequenz rückwärts weiter. Anzeigekennung, Kürzel und Name haben keinen Einfluss auf die Indizierung.

Durch Ändern der internen Nummer kann sich die Linienfarbe ändern. Wenn Sie eine Palette bearbeiten oder neu anordnen, ändert sich die Farbe, die an jeder Position dargestellt wird.

Eine Linie mit **Feste Farbe verwenden** ignoriert Zuweisungs-, Nummern- und Palettenänderungen, bis die Überschreibung entfernt wird. Wenn eine Zuweisung deaktiviert ist, fehlt oder leer ist, bleibt die aktuelle Farbe möglicherweise unverändert, wenn Sie zur Palettensteuerung zurückkehren.

![Palettenpositionen entsprechen den Liniennummern](coui://xtm.k45/UI/images/xtm-palette-indexing.jpg)
