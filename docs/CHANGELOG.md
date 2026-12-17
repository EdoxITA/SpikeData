# Changelog

## Versione 36 · 17 dicembre 2026
- La scala federale è fissa: battuta, ricezione, attacco e alzata si valutano sempre con i voti # + ! − / =, anche nelle partite iniziate prima. Tolto l’interruttore dalle Impostazioni. Difesa, appoggio e muro restano con i loro esiti.
- Prima di scegliere il fondamentale lo Scout mostra già i sei voti (spenti) al posto di Bene, Neutro, Errore.
- Le partite registrate con gli esiti semplici mantengono le loro tabelle in Statistiche.
- Corretto: nell’editor «Identità della squadra» la scelta dei colori, dello stemma e l’importazione di una divisa da file non avevano effetto, perché la pagina si ridisegnava a ogni tocco. Il file della divisa si può ora scegliere anche su iPhone.

## Versione 35 · 17 dicembre 2026
- Scout ridisegnato sui riferimenti grafici: barra dell’app con marchio, navigazione, Time-out, Annulla e menu «⋯»; tabellone blu notte con nomi delle squadre, punti grandi, scelta del set, chi batte e rotazione. I «−» del punteggio e Formazione (su telefono) sono nel menu «⋯».
- Campo in prospettiva: parquet con listelli, bordo petrolio, rete con banda, antenne e pali imbottiti; campo blu notte nel tema scuro. Il parquet riempie il riquadro e il campo prende l’altezza che resta sullo schermo.
- Maglie al posto delle pedine: numero grande dentro il petto (più piccolo se ha due cifre), sotto cognome e ruolo; due angoli e una spunta per chi è selezionato, etichetta piena per chi riceve, pallone per chi batte. Il libero ha la sua divisa.
- Layout: telefono in una colonna con navigazione in basso e atleta, fondamentale e voti nella prima schermata; tablet a due colonne già da 700 px; PC a tre colonne con le ultime azioni. Fondamentali su due righe, voti in schede bianche 3 × 2, avversario in un gruppo a parte sotto i voti, «Sblocca tutti» e legenda nelle intestazioni.
- Ultime azioni con simbolo su fondo tenue, chi, cosa e punteggio del momento (solo se i conti tornano con il tabellone).
- Identità della squadra (Impostazioni e Squadra): stemma facoltativo (PNG, JPG, WebP, ridotto a 256 px), colori di maglia e dettagli per giocatori di campo e libero, interruttore Canotta indipendente, anteprima sul campo, Salva, Annulla, Ripristina colori, avviso se le maglie si confondono. È una preferenza personale legata a utente + squadra: non entra nei dati della partita, della rosa o della squadra, e gli altri membri non la vedono.
- Importazione privata di una divisa da file (solo dopo l’accesso e con una squadra scelta), con disegno sulla maglia attivabile o no. Nessuna grafica di squadra è inclusa nell’app pubblica.
- Maglia accanto a ogni atleta in Squadra (con il conto dei presenti) e nelle righe delle Statistiche; stemma sul tabellone.
- Statistiche: riquadro con la percentuale principale, «quanti su quanti» e di cosa è fatta (es. ricezione: 12 perfette e 8 positive su 32 = 62,5%), riquadri colorati con la distribuzione dei voti.
- Sincronizzazione delle preferenze personali tra dispositivi, attiva solo dopo aver creato la tabella `user_team_prefs` (script a parte, non in questa repository).
- Corretto: le pedine non si separavano quando chi batte veniva riportato dentro il campo (errore già presente prima); i riquadri che scorrono da soli non finiscono più sotto la navigazione.

## Versione 34 · 17 dicembre 2026
- Scala di valutazione federale (dalle lezioni del corso “Pallavolo e rilevazione statistica”): battuta, ricezione e attacco si valutano con sei voti (# + ! − / =), l’alzata con quattro (# + − =). Resta un tocco per azione. Sotto i tasti c’è “Cosa vuol dire ogni voto”. Interruttore in Impostazioni (“Scala di valutazione federale”); le partite nuove partono con la scala attiva, quelle già registrate restano con gli esiti semplici.
- Punteggio, servizio, rotazioni e statistiche di prima non cambiano: ogni voto scrive anche l’esito semplice corrispondente (es. attacco “/” = errore murato, ricezione “=” = ace subito).
- Statistiche: per battuta, ricezione, attacco e alzata tabella per voto con gli indici (battuta: positività ed efficienza; ricezione e alzata: perfette e positive; attacco: punti % ed efficienza). Le azioni senza voto compaiono sotto “n.c.”. Nel PDF tabella “Voti · scala federale”, nell’Excel foglio “Scala federale”.
- Correzione di un’azione: con la scala attiva si sceglie il voto; punteggio e tipo di errore seguono.
- Tipologia di errore più precisa: battuta in rete, fuori lunga, fuori a sinistra, fuori a destra, fallo di piedi; attacco murato, a rete, fuori lungo, fuori di lato, invasione. I “fuori” già registrati restano validi.
- Palleggio (Statistiche, “Alzate e attacco per palleggio”): distribuzione secondo la qualità della ricezione, attaccante di riferimento, gioco con il ricevitore-attaccante, ripetitività (anche dopo un punto e dopo un errore). Nell’Excel foglio “Regia su ricezione”.
- Statistiche a colpo d’occhio: sopra, i numeri chiave del fondamentale scelto (totale e indici) con una barra colorata dei voti; sotto, una riga per atleta con la sua barra (la lunghezza segue il numero di azioni). La tabella con i numeri resta, con il tasto “Tabella”. Vale anche per gli esiti semplici. I set stanno su una riga, i fondamentali su una riga che scorre.
- Impostazioni: un elenco solo con veri interruttori, una riga di spiegazione e il testo completo dietro “Come funziona”.
- Squadra: una riga per atleta con numero, cognome e nome, ruolo (S1/S2, C1/C2, L1/L2) e interruttore “Presente”; si modifica toccando il nome.
- Scout: la conferma dell’azione compare con una breve animazione su fondo colorato, la riga nuova tra le ultime azioni si evidenzia, il punteggio “salta” quando cambia; vibrazione breve dove il dispositivo la permette. Nessun comando spostato; con “riduci movimento” attivo le animazioni non partono.
- Non inseriti, perché richiedono il video o rallentano lo scout a bordo campo: tipo di colpo (forte, piazzato, pallonetto), composizione del punto (mani fuori, toccata dal muro), specifiche di ricezione e difesa, numero di giocatori a muro, chiamate del palleggio, punti rete e basi.

## Versione 33 · 10 dicembre 2026
- Rinnovo grafico generale, senza cambiare posizioni e comandi: colori dell’identità (Electric e Ink), punteggio su tabellone scuro, schede in alto a pillola, riquadri con ombra leggera, titoli e pulsanti in Barlow Condensed, tema scuro aggiornato.
- Tabellone a tutto schermo: preparato ma **in sospeso** per scelta del proprietario (il tasto è nascosto, il codice resta).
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
