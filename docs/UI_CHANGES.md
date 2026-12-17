# SpikeData · Modifiche visibili

Baseline: 20 schermate (telefono, tablet verticale/orizzontale, desktop × 5 schede). Dopo la fase B: **identiche al pixel**.

## Correzioni necessarie
- **Avviso di salvataggio non riuscito** (fase B). Compare solo se il dispositivo non riesce a salvare, sotto il punteggio, con bordo e testo nel rosso già usato per gli errori. Motivo: prima l'app non salvava senza dirlo (P01). In condizioni normali non si vede, quindi l'aspetto non cambia.
- **PDF del report**: i simboli “−” e “•” ora sono corretti (P04). Nessun cambio di impaginazione.

- **Dettaglio zone**: riga “errori senza zona di arrivo” (in rete, fuori, murati), perché il conteggio “0 errori” non tornava con il riepilogo.

## Integrazioni delle nuove funzioni
- **Correzione azioni** (2/11): le righe delle ultime azioni ora si toccano per correggerle; sotto c'è il link “Tutte le azioni · correggi”. Si apre la stessa schermata a pagina intera già usata per Salva partita e Time-out, con chip di atleta, fondamentale ed esito, impatto sul punteggio, “Salva correzione”, “Correggi le zone”, “Elimina azione” (due tocchi). Le azioni corrette mostrano “· corretta”. Prima/dopo: `ui_log_prima_dopo.png` (unica differenza nella baseline: il link sotto l'elenco).
- **Punti a mano da completare** (2/11): riga “Punto a noi/a loro · da completare” tra le azioni; schermata “Com’è stato fatto il punto?” con le stesse chip (azione nostra, errore avversario o nostro fallo).
- **Alzata brutta** (2/11): quarto pulsante di esito per l’alzata, stesso stile arancione già usato per “Sporcato” e “Brutta”.
- **Punto avversario su attacco** (2/11): pulsante tratteggiato rosso a tutta larghezza sopra “Errore avversario” (stesso stile di “Falli”), solo in modalità avanzata; pannello zone con i due campi già usato per i nostri attacchi; in Statistiche, nel riquadro dei falli, riga “Punti avversari su attacco” (il titolo diventa “Avversarie” se non ci sono falli).
- **Punto esatto** (26/11): nel riquadro zone di attacco e battuta la griglia a sei pulsanti del campo avversario diventa un campo unico da toccare (colori del campo già usati per la formazione, linee delle zone e numeri in trasparenza, pallino blu sul punto scelto). Il resto del riquadro è invariato. In Statistiche → Zone, sotto la mappa esistente, la mappa “Punti esatti” con un pallino per palla.
- **Scout punti avversari** (26/11): quattro chip di ruolo sopra le zone del punto avversario; scheda “Cosa sapere sugli avversari” nel time-out (stesso stile dei consigli alla squadra, bordo blu); tabella per ruolo nel riquadro Falli/Avversari di Statistiche; interruttore in Impostazioni. Con l’interruttore attivo il tasto “Punto avversario (attacco)” compare anche in modalità semplice.
- **Ace avversario** (26/11): il tasto “Punto avversario (attacco)” diventa una riga con due tasti, “attacco” e “ace”, nello stesso stile. Nei riquadri dei punti avversari il nostro campo è un campo unico da toccare (come quello avversario per i nostri attacchi). In Statistiche, riquadro Avversari: riga degli ace e mappa dei punti nel nostro campo.
- **Campo in prospettiva** (9/12): cambia l’aspetto del campo con le sei in campo nella scheda Scout (richiesta del proprietario): zona libera blu scuro dell’identità, campo nel colore già usato, rete in piedi, fascia del campo avversario che sfuma. Le pedine hanno lo stesso contenuto e gli stessi stati di prima (selezionata, in ricezione, libero). Il campo piatto resta disponibile dall’interruttore in Impostazioni.
- **Rinnovo grafico** (10/12, richiesta del proprietario): solo foglio di stile, stessa struttura e stessi comandi. Cambiano colori (identità Electric/Ink), intestazione con tabellone scuro, selettore delle schede a pillola, ombre e raggi dei riquadri, carattere dei pulsanti principali. Nuovi elementi: tasto “Immagine del risultato” accanto a PDF ed Excel, riquadro Regia, contatore dei cambi; i due tasti del punto avversario hanno ora un’etichetta sopra (“Punto avversario”) e i nomi corti “Attacco” e “Ace”. Il tasto “Tabellone” è nascosto (funzione in sospeso). Controllo automatico dei testi che escono dai pulsanti su 14 larghezze di schermo.
- **Scala federale** (17/12, richiesta del proprietario dalle lezioni del corso): con battuta, ricezione o attacco i tasti dell’esito diventano sei (tre per riga sul telefono, due per riga sugli schermi larghi), con l’alzata quattro; stessi colori già usati più un viola per “/”. Sotto, il link “Cosa vuol dire ogni voto”. Nuova scheda con interruttore in Impostazioni. In Statistiche la tabella mostra una colonna per voto; nel riquadro del palleggio una tabella e tre righe di analisi in più. Nel riquadro degli errori di battuta e attacco i tasti passano da 2–3 a 5.
- **Rifinitura grafica** (17/12, scelta dal proprietario su quattro proposte): Statistiche con riquadro dei numeri chiave e barre dei voti per atleta (tasto Barre/Tabella); selettore dei set a segmenti, fondamentali su una riga scorrevole; Impostazioni in un elenco con interruttori e “Come funziona”; Squadra con una riga per atleta (il tasto “Modifica” diventa il nome stesso, con una matita accanto); nello Scout sole animazioni di conferma, nessun comando spostato.
- **Un solo scout per partita** (2/11): chi segue una partita fatta da un'altra persona vede nella barra in alto “In diretta · scout: email” e il pulsante “Prendi lo scout” (due tocchi). Usa lo stile della barra esistente.

## Proposte estetiche facoltative (non applicate)
Nessuna.

## Modifiche approvate
- 2/11/2026: avviso di salvataggio, PDF corretto, errori senza zona nel dettaglio zone (approvate dopo la prova dell'anteprima).
