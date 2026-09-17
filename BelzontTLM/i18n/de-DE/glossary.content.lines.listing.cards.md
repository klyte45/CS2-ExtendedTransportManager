---
key: K45::XTM.vuio[glossary.content.lines.listing.cards]
---
## Identität und Aussehen

Der farbige Diagonalstreifen zeigt die **Anzeigekennung** der Linie. Ein nicht leeres Kürzel hat Vorrang; andernfalls wird die interne Liniennummer angezeigt. Wählen Sie die Kennung aus, um beide Werte zu bearbeiten.

![Linienkarte mit Kennungsstreifen, Schild, Name, Typ, Statistik und Fahrplanstreifen](coui://xtm.k45/UI/images/xtm-line-card-anatomy.jpg)

Das kleine Schild darunter zeigt das Transportsymbol. Seine Form richtet sich nach dem Verkehrsmittel, Frachtrouten erhalten ein Frachtabzeichen, und Nur-Tag-, Nur-Nacht- oder deaktivierter Betrieb erhält ein farbiges Statusabzeichen.

Wählen Sie das Schild aus, um die Farbauswahl zu öffnen. Durch die Auswahl einer Farbe wird eine feste Farbüberschreibung erstellt. Wenn der Linie eine Palette zugewiesen ist und die Karte eine feste Überschreibung erkennt, gibt **Palettenfarbe wiederherstellen** die Steuerung zur automatischen Farbgebung zurück.

Wählen Sie den Liniennamen aus, um ihn direkt umzubenennen. Beim Verlassen des Editors wird ein geänderter, nicht leerer Name übernommen. Escape bricht die Bearbeitung ab.

![Steuerelemente zur Kartenbearbeitung mit dem Kennungseditor, dem Namensfeld und der Farbauswahl](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Typ und Details

Unterhalb des Namens gibt die Karte den lokalisierten Fahrgastlinien- oder Frachtroutentyp an. Wählen Sie **Details**, um diese Linie zu fokussieren und den Bereich „Ausgewählte Informationen“ zu öffnen.

## Länge, Nachfrage und Fahrzeuge

Eine aktivierte Karte zeigt die Linienlänge, gefolgt von der monatlichen Fahrgast- oder Frachtstatistik. Fahrgastwerte werden als Anzahl mit der Fahrgastbezeichnung des Modus formatiert. Frachtwerte werden als lokalisiertes Gewicht formatiert.

Die nächste Zeile zeigt die Anzahl der aktiven Linienfahrzeuge und einen historischen Belegungsbereich. Der Bereich ist die minimale und maximale effektive Belegung an den Haltestellen der Linie und sechs Zeitintervallen von je vier Stunden. Intervalle, die älter als gestern sind, werden ignoriert.

Der Bereich verwendet Prozentsätze mit einer Dezimalstelle. Die Hintergrundfarbe folgt dem Maximalwert und erleichtert so das Erkennen stark belegter Linien. Eine neue Linie oder eine Linie ohne nutzbaren Verlauf kann **0,0 %~0,0 %** anzeigen.

Deaktivierte Karten zeigen weiterhin die Linienlänge an, verbergen jedoch die Fahrgast- oder Frachtstatistik und ersetzen Fahrzeug- und Belegungsdaten durch **Linie deaktiviert**.

## Dienststeuerungen

Der Streifen unten ändert die Linie direkt zwischen Tag und Nacht, nur Tag, nur Nacht und deaktiviert. Die hervorgehobene Schaltfläche zeigt den aktuellen Status an. Durch das Ändern dieser Steuerelemente wird auch aktualisiert, welcher Dienststatusfilter die Karte einschließt.
