---
key: K45::XTM.vuio[glossary.content.map.advanced.lap]
---
Die **Erwartete Umlaufzeit** unter **Erweiterte Statistiken** gibt an, wie viele Spielminuten ein Fahrzeug benötigt, um die Linie einmal abzuschließen.

XTM addiert die Wegfindungsdauer jedes Liniensegments, das über Wegdaten verfügt, skaliert diese Summe mit einem festen Schätzfaktor und fügt pro Haltestelle einen kleinen festen Betrag hinzu. Das Ergebnis wird anhand der Tageslänge der Stadt in Spielminuten umgerechnet.

Hierbei handelt es sich um eine Planungsschätzung anhand von Streckendaten, nicht um eine Messung tatsächlicher Fahrzeugumläufe. Segmente ohne Pfaddaten werden übersprungen, sodass unvollständige Linien das Ergebnis möglicherweise zu niedrig anzeigen. Kombinieren Sie den Wert mit der Fahrzeuganzahl, wenn Sie über den Abstand nachdenken. Das Panel berechnet den Fortschritt nicht für Sie.

![Liniendaten – Erweiterte Statistiken mit sichtbarer erwarteter Umlaufzeit](coui://xtm.k45/UI/images/xtm-sip-advanced-line-data.jpg)
