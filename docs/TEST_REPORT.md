# SpikeData · Risultati dei test

Ambiente: Chromium headless (Playwright) su Linux, viewport simulati di telefono, tablet e desktop; Postgres 16 locale con lo schema di produzione e un'autenticazione simulata. **Nessuna prova su dispositivi reali** (iPhone, iPad, Android): da fare prima del rilascio.

## Fase B (1 novembre 2026)

| Suite | Cosa verifica | Esito |
|---|---|---|
| t8–t20, t23 | Scout, punteggio, rotazioni, formazioni, cambi, falli, zone, alzate, statistiche, stagione, PDF, Excel, time-out, salva partita (telefono e tablet) | tutte superate (42, 36, 107, 40, 30, 24, 40, 26, 24, 76, 28, 22, 36) |
| t11, tpwa | App installabile: avvio, offline, import CSV/Excel/PDF | 42/42, 22/22 |
| t21 | Account, squadre, inviti, ruoli, sincronizzazione (backend simulato) | 53/53 |
| t22 | Dati malevoli dal server | 12/12 |
| **t24 (nuova)** | Rimedi fase B: avviso salvataggio, PDF con `isEvalSupported:false`, Excel isolato, file > 5 MB, file rotto, cache del service worker, partita eliminata | 14/14 |
| t24 su versione pubblicata | Controprova: il test sulle partite eliminate **fallisce** sulla versione online (la partita ritorna) e passa sulla nuova | confermato |
| SQL locale | Permessi per ruolo (28/28), limiti e sicurezza (15/15), correzioni fase B (10/10) | superati |
| Baseline visiva | 20 schermate prima/dopo confrontate pixel per pixel | nessuna differenza |
| PDF report | Simboli “−” “•” e parentesi nel PDF generato dall'app installabile | errati prima, corretti dopo |

## 2 novembre 2026

| Suite | Cosa verifica | Esito |
|---|---|---|
| **t25** | Correzioni: punto spostato, punto aggiunto nel posto giusto della sequenza, eliminazione con posizioni scalate, annulla correzione, solo statistica, set chiuso bloccato, persistenza, rotazione e servizio ricalcolati (telefono e tablet) | 37/37 |
| **t26** | Due dispositivi: chi segue vede in diretta e non modifica, subentro in due tocchi, l'altro passa a seguire, scout inattivo, lavoro offline conservato come copia, partita online non sovrascritta | 16/16 |
| **t27** | Punti a mano: diventano azioni, si completano (ace, 4 tocchi, errore avversario), avviso se l’esito sposta il punto, il − toglie il punto da completare o lo stacca dall’azione vera | 30/30 |
| **t28** | P1 in ricezione: opposto da 4 e banda da 2 sul primo attacco, poi scambio normale; in battuta e nelle altre rotazioni nessun cambiamento | 9/9 |
| **t29** | Alzata brutta: 4 esiti, nessun punto, colonna in Statistiche, correzione; l’attacco mantiene “Sporcato” | 16/16 |
| **t30** | Punto avversario su attacco: tasto solo in avanzata, punto a loro, zone (una o due), testo nell’elenco, correzione delle zone anche in modalità semplice e su azioni non recenti, completamento di un punto a mano, eliminazione, Statistiche | 40/40 |
| **t31** | Punto esatto: tocco e trascinamento (mouse e dito), zona ricavata dal punto, bordi, battuta sbagliata senza campo, dati conservati dopo ricarica, mappa in Statistiche, correzione su azione non recente, azione vecchia con sola zona, cambio fondamentale | 42/42 |
| **t32** | Altri riquadri zone dopo la modifica: ricezione, alzata, attacco sbagliato e sporcato, punto avversario, annulla, punto a mano, Statistiche | 22/22 |
| **t34** | Punti avversari per ruolo: chip, zona proposta, salvataggio, elenco, dati dopo ricarica, consigli nel time-out, tabella in Statistiche, ruolo aggiunto dopo, interruttore (anche in modalità semplice) | 38/38 |
| **t35** | Ace avversario: punto a loro, punto esatto nel nostro campo (tocco e trascinamento), zona ricavata, elenco, ricarica, consiglio nel time-out, Statistiche e mappa, correzione, punto a mano completato come ace, eliminazione; punto esatto anche per l’attacco avversario | 38/38 |
| **t36** | Campo in prospettiva su telefono, telefono piccolo e tablet: sei pedine, tocco, rotazione con animazione (fotogramma intermedio), battitore dietro la linea con la palla, tutte le rotazioni in battuta, ricezione e attacco senza sovrapposizioni e con pedine di almeno 44×38 px, cambio set, interruttore, movimento ridotto | 49/49 |
| **t37** | Tabellone a tutto schermo (apertura, nomi, parziali, palla di chi batte, punto con un tocco, togli punto, dimensioni), cambi secondo le regole (conteggio, rientro solo per il sostituto, limite di 6, fuori regola segnalato ma registrabile, libero escluso), regia (quote che sommano a 100%), immagine del risultato (PNG 1080×1350) | 58/58 |
| **t38** | Scala federale su telefono e tablet: partita nuova attiva e partita vecchia invariata, sei voti (quattro per l’alzata), legenda, punteggio per ogni voto, tipologia di errore di battuta e attacco, voto che segue il tipo di errore, ricarica, correzione con cambio di punteggio, azione vecchia senza voto, tabelle per voto e indici, interruttore; partita di esempio tutta con i voti: somme uguali a un conteggio indipendente, analisi del palleggio, Excel (fogli nuovi) e PDF; riquadro dei numeri chiave e barre uguali ai conteggi, vista Tabella, riga atleta in Squadra (ruolo, presenza, modifica dal nome) | 152/152 |
| **t39** | Identità della squadra su telefono e PC: ospite con valori standard, anteprima dal vivo, Canotta indipendente per campo e libero, stemma (immagine illeggibile rifiutata, riduzione a 256 px con proporzioni e trasparenza), Annulla (colori, taglio, stemma), Ripristina colori, avviso maglie simili, salvataggio e ricarica, maglia in Squadra, nulla scritto nei dati della partita; matrice di riservatezza con accesso simulato: utente A su una squadra, A su un’altra squadra, utente B sulla stessa squadra, ospite; file non valido o con disegno non sicuro rifiutato; copia online simulata (solo le proprie righe, B non sovrascrive A, ritorno su un dispositivo vuoto, risposta in ritardo scartata) | 88/88 |
| **t40** | Dimensioni di riferimento 390×844, 402×874, 768×1024, 1024×768, 1366×768, 1440×900 con formazione in ricezione: atleta, fondamentale e sei voti senza scorrere, colonne e navigazione attese, numero di ultime azioni, cognome lungo; 320×568 e telefono orizzontale; rotazione del dispositivo; tocchi veloci; tema scuro; aggiornamento dalla versione 34 con partita in corso conservata; riapertura e registrazione senza rete | 85/85 |
| **t41** | Versione 36, telefono e PC: un tocco a vuoto non ridisegna l’editor; campo colore che resta dopo il tocco e durante gli aggiornamenti in arrivo; importazione della divisa e stemma con vera scelta del file (anche con ridisegno a metà); divisa sul campo e stemma sul tabellone dopo Salva; partita già iniziata e vecchia preferenza salvata: voti federali comunque, nessun interruttore. | 39/39 |
| **audit** | Testi che escono o vanno a capo male in pulsanti, pillole e titoli: 14 larghezze da 320 a 1440 px (anche telefono in orizzontale), Scout in più stati, time-out, cambio, elenco azioni e tutte le schede; ripetuto con la scala federale attiva (tasti dei voti, legenda, tabelle per voto, barre, modifica atleta, impostazioni aperte) | 0 problemi |
| SQL locale `sec_test_scout` | Blocco scout, subentro, ruoli (sola visione non subentra), archiviazione | 15/15 |
| Tutte le suite precedenti | regressione | tutte superate |

Una suite (t18) è stata aggiornata nella sessione precedente per l'efficienza che ora può essere negativa.
