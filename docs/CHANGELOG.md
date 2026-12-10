# Changelog

## Non pubblicato
- Rinnovo grafico generale, senza cambiare posizioni e comandi: colori dell’identità (Electric e Ink), punteggio su tabellone scuro, schede in alto a pillola, riquadri con ombra leggera, titoli e pulsanti in Barlow Condensed, tema scuro aggiornato.
- Tabellone a tutto schermo (tasto “Tabellone” nello Scout): punteggio in grande, set vinti, parziali, chi batte; un tocco sul punteggio aggiunge il punto. Tiene lo schermo acceso dove il dispositivo lo permette. Disponibile anche a chi segue in sola visione.
- Immagine del risultato (in Statistiche, accanto a PDF ed Excel): immagine 1080×1350 con risultato, parziali, punti in attacco, ace e muri. Nessun nome di atleta.
- Regia del palleggio (Statistiche, riquadro “Alzate e attacco per palleggio”): quota delle alzate in posto 4, 3, 2 e seconda linea, con l’efficienza degli attacchi che seguono; nuovo consiglio nel time-out quando il gioco è sbilanciato.
- Cambi secondo le regole: conteggio dei cambi del set (massimo 6, anche sul tasto “Cambio”), indicazione di chi può rientrare e al posto di chi; i cambi fuori regola restano registrabili ma sono segnalati. I cambi del libero non contano.
- Campo in prospettiva nello Scout (con formazione e rotazioni attive): la nostra metà in primo piano, la rete e una fascia del campo avversario sullo sfondo. Le pedine restano i tasti delle atlete (numero, cognome, ruolo) e scivolano nella nuova posizione quando la squadra ruota, cambia fase o entra un cambio. Chi batte va dietro la linea di fondo con la palla; quando battono gli avversari la palla compare accanto al loro nome. Interruttore “Campo in prospettiva” in Impostazioni (attivo di partenza) per tornare al campo piatto. Con “riduci movimento” attivo sul dispositivo non ci sono animazioni.

## Versione 32 · 26 novembre 2026
- Nuovo tasto “Punto avversario: ace”: punto a loro e punto esatto del nostro campo in cui è caduta la battuta (tocco, oppure tieni premuto e trascina). Anche un punto “a loro” messo a mano si può completare come ace avversario.
- Punto avversario su attacco: anche qui il punto di caduta nel nostro campo si tocca con precisione (la zona si ricava dal punto). Il riquadro è più compatto.
- Statistiche: “Punti avversari su battuta (ace)” per zona e mappa “Nostro campo · dove fanno punto” (attacchi e ace). Time-out: consiglio sugli ace subiti per zona (conta anche quelli segnati sulla ricezione).
- Time-out: nel conteggio “nostri errori” non entrano più i punti di merito avversario e i punti ancora da completare.
- Su schermi bassi, quando il riquadro zone non ci sta tutto, la pagina si ferma all’inizio del riquadro invece che alla fine.

## Versione 31 · 26 novembre 2026
- Punto esatto per attacco e battuta (modalità avanzata): al posto delle sei zone del campo avversario si tocca il punto preciso in cui cade la palla; tenendo premuto e trascinando si aggiusta, al rilascio si conferma. La zona si ricava dal punto, quindi le statistiche per zona non cambiano. In Statistiche → Zone c’è la mappa “Punti esatti”; nell’Excel due colonne nuove nel foglio Azioni.
- Scout dei punti avversari: nel riquadro di “Punto avversario (attacco)” si sceglie il ruolo di chi ha attaccato (banda, opposto, centrale, palleggio; nessun nome e nessun numero); la zona di partenza viene proposta dal ruolo. Nel time-out compare “Cosa sapere sugli avversari” con i consigli (es. l’opposto fa punto soprattutto in zona 5). In Statistiche, PDF ed Excel il riepilogo per ruolo. Nuovo interruttore “Scout punti avversari” in Impostazioni: il tasto ora c’è anche in modalità semplice.
- Statistiche → Zone: le mappe dicono “Campo avversario” e “Nostri attacchi / Nostre battute” invece di “Loro”.
- “Correggi le zone” ora funziona anche sulle azioni non recenti (prima si apriva solo sull’ultima).

## Versione 30 · 2 novembre 2026
- Nuovo tasto “Punto avversario (attacco)” (modalità avanzata, accanto a “Errore avversario”): punto a loro e scelta delle zone (da dove attaccano e dove cade la palla nel nostro campo). Anche un punto “a loro” messo a mano si può completare come attacco avversario. In Statistiche, PDF ed Excel: totale e conteggio per zona.

## Versione 29 · 2 novembre 2026
- Alzata: nuovo esito “Brutta” (conta tra le neutre, nessun punto); in Statistiche colonna “di cui brutte”; si può scegliere anche nella correzione.
- Palleggio in 1 in ricezione: sul primo attacco dello scambio l’opposto attacca da zona 4 e la banda da zona 2 (zona d’attacco automatica e disegno del campo); dal secondo attacco si torna allo scambio normale.
- I punti messi a mano con + compaiono tra le azioni come “da completare”: dopo (anche rivedendo il video) si sceglie com’è stato fatto (azione di un’atleta, errore delle avversarie o nostro fallo). Il − toglie il punto anche dall’azione collegata, senza lasciare dati incoerenti.

## Versione 28 · 2 novembre 2026
- Correzione ed eliminazione di qualsiasi azione registrata, con ricalcolo di punteggio, servizio, rotazioni e statistiche; annulla correzione.
- Un solo scout per partita: gli altri membri la seguono in diretta e possono subentrare; il lavoro offline non inviato non si perde (copia in Stagione). Database aggiornato il 2/11 (scout unico, inviti con codici più lunghi e limite di tentativi, partite eliminate definitive).

## Versione 27 · 2 novembre 2026
- Sorgenti e script di build nel progetto.
- Avviso quando il salvataggio sul dispositivo non riesce.
- PDF del report: simboli e parentesi corretti.
- Import della distinta: PDF aperti in modo sicuro, Excel letti in un processo isolato, limite 5 MB.
- Le partite eliminate non ricompaiono da copie vecchie su altri dispositivi.
- Il service worker cancella solo le proprie cache.
- Inviti: codice non valido gestito senza errore (pronto per il limite di tentativi lato server).
- Zone: gli errori senza zona di arrivo compaiono anche nel dettaglio delle zone.
