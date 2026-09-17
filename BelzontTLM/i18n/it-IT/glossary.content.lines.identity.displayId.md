---
key: K45::XTM.vuio[glossary.content.lines.identity.displayId]
---
L'**identificatore visualizzato**, chiamato anche acronimo di linea o identificatore della linea in alcuni controlli, è un testo facoltativo mostrato al posto del numero interno della linea.

Seleziona l'identificatore su una scheda dell'elenco XTM per modificare insieme l'acronimo e il numero interno. L'acronimo può essere modificato anche nella sezione **Dati della linea** della linea selezionata. Cancellalo per far tornare nomi generati e scudi XTM al numero interno.

![Editor identificatore aperto su una scheda di linea, con i campi acronimo e numero interno](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Precedenza

Un nome di linea personalizzato resta indipendente e non viene sostituito dall'identificatore. Quando il gioco genera un nome di linea, un identificatore non vuoto viene usato come token numerico; altrimenti viene usato il numero interno.

XTM usa la stessa regola «prima l'identificatore» per gli scudi nella mappa lineare, nei report di occupazione, nei gruppi tariffari, nei gruppi di modelli di veicoli e nei dettagli dei segmenti. L'elenco lo mostra accanto allo scudo di trasporto. La selezione automatica del colore e l'ordinamento numerico usano ancora il numero interno della linea.

Mantieni gli identificatori brevi. Il testo dello scudo si restringe per adattarsi e il valore memorizzato ha un piccolo limite di byte UTF-8.
