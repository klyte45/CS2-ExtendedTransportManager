---
key: K45::XTM.vuio[glossary.content.lines.identity.displayId]
---
Die **Anzeigekennung**, in manchen Steuerelementen auch Linienkürzel oder Linienkennung genannt, ist ein optionaler Text, der anstelle der internen Liniennummer angezeigt wird.

Wählen Sie die Kennung auf einer XTM-Listenkarte aus, um Kürzel und interne Nummer gemeinsam zu bearbeiten. Das Kürzel kann auch im Abschnitt **Liniendaten** der ausgewählten Linie bearbeitet werden. Leeren Sie das Feld, um generierte Namen und XTM-Schilde wieder auf die interne Nummer zurückzusetzen.

![Kennungseditor auf einer Linienkarte mit den Feldern für Kürzel und interne Nummer](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Vorrang

Ein benutzerdefinierter Linienname bleibt unabhängig und wird nicht durch die Kennung ersetzt. Wenn das Spiel einen Liniennamen generiert, wird eine nicht leere Kennung als Nummern-Token verwendet; andernfalls wird die interne Nummer verwendet.

XTM verwendet dieselbe Kennung-zuerst-Regel für Schilde in der linearen Karte, Belegungsberichten, Tarifgruppen, Fahrzeugmodellgruppen und Segmentdetails. In der Liste wird sie neben dem Transportschild angezeigt. Die automatische Farbauswahl und die numerische Sortierung verwenden weiterhin die interne Liniennummer.

Halten Sie Kennungen kurz. Der Schildtext wird so verkleinert, dass er passt, und der gespeicherte Wert hat eine kleine UTF-8-Byte-Grenze.
