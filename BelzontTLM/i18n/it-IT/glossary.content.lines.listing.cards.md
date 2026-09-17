---
key: K45::XTM.vuio[glossary.content.lines.listing.cards]
---
## Identità e aspetto

La striscia diagonale colorata mostra l'**identificatore visualizzato** della linea. Un acronimo non vuoto ha la priorità; altrimenti viene mostrato il numero interno della linea. Seleziona l'identificatore per modificare entrambi i valori.

![Scheda di linea con striscia identificativa, scudo, nome, tipo, statistiche e striscia di programmazione](coui://xtm.k45/UI/images/xtm-line-card-anatomy.jpg)

Il piccolo scudo sottostante mostra l'icona del trasporto. La sua forma segue la modalità di trasporto, le rotte merci ricevono un distintivo merci e il servizio solo giorno, solo notte o disabilitato riceve un distintivo di stato colorato.

Seleziona lo scudo per aprire il selettore colori. Scegliere un colore crea un override a colore fisso. Quando alla linea è assegnata una tavolozza e la scheda riconosce un override fisso, **Ripristina il colore della tavolozza** restituisce il controllo alla colorazione automatica.

Seleziona il nome della linea per rinominarla sul posto. Lasciando l'editor si conferma un nome modificato e non vuoto; Esc annulla la modifica.

![Controlli di modifica della scheda con editor identificatore, campo nome e selettore colori](coui://xtm.k45/UI/images/xtm-line-card-editing.jpg)

## Tipologia e dettagli

Sotto il nome, la scheda identifica il tipo localizzato di linea passeggeri o rotta merci. Seleziona **Dettagli** per mettere a fuoco quella linea e aprire il relativo pannello informazioni selezionato.

## Lunghezza, domanda e veicoli

Una scheda abilitata mostra la lunghezza della linea seguita dalle statistiche mensili su passeggeri o merci. I valori passeggeri sono formattati come conteggio con l'etichetta passeggeri della modalità. I valori merci sono formattati come peso localizzato.

La riga successiva mostra il numero di veicoli sulla linea attiva e un intervallo di occupazione storica. L'intervallo corrisponde all'occupazione effettiva minima e massima rilevata tra le fermate della linea e in sei intervalli di tempo di quattro ore. Gli intervalli più vecchi di ieri vengono ignorati.

L'intervallo usa percentuali con un decimale. Il colore di sfondo segue il valore massimo, rendendo più facili da individuare le linee molto occupate. Una linea nuova o senza cronologia utilizzabile può mostrare **0,0%~0,0%**.

Le schede disabilitate mostrano ancora la lunghezza della linea, ma nascondono le statistiche passeggeri o merci e sostituiscono i dati di veicolo e occupazione con **Linea disabilitata**.

## Controlli di servizio

La striscia lungo il fondo cambia direttamente la linea tra Giorno e notte, Solo giorno, Solo notte e Disabilitata. Il pulsante evidenziato rappresenta lo stato corrente. Modificare questi controlli aggiorna anche il filtro dello stato del servizio che include la scheda.
