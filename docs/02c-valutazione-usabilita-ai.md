# 02c – Valutazione dell'usabilità assistita da AI

Dopo aver effettuato la [valutazione personale dell'usabilità](02b-valutazione-personale-usabilita.md), ho utilizzato OpenCode per ottenere una seconda valutazione indipendente del prototipo, con l'obiettivo di confrontare le mie osservazioni con quelle dell'AI e individuare eventuali ulteriori criticità.

## 1. Collegamento di OpenCode a Chrome DevTools tramite MCP

Per consentire all'agente AI di interagire direttamente con il browser, ho collegato OpenCode a Chrome DevTools tramite MCP (Model Context Protocol).
<br>Successivamente, ho fornito all'agente il link al prototipo interattivo realizzato con Google Stitch, permettendogli di compilare i campi, utilizzare i pulsanti e verificare il comportamento del prototipo in diverse situazioni.

## 2. Valutazione attraverso le euristiche di Nielsen

Ho chiesto all'agente di valutare l'usabilità del prototipo attraverso le 10 euristiche di Nielsen, senza consultare i risultati della mia valutazione personale.

Di seguito riporto i passaggi più significativi della conversazione con OpenCode.

<details>
<summary>💬 Clicca qui per visualizzare il prompt e la risposta di OpenCode</summary>

**👤 Io — Prompt per la valutazione dell'usabilità (sintesi)**

```text
Ora vorrei procedere con una valutazione indipendente dell'usabilità del prototipo iniziale di Splitly, utilizzando le 10 euristiche di Nielsen.

## Richiesta

1. Esamina il prototipo interattivo di Splitly attraverso Chrome DevTools MCP.
2. Esplora le principali interazioni e prova anche situazioni con dati mancanti, incompleti o altri casi limite.
3. Per ogni problema individuato, indica:
   - Problema rilevato e situazione in cui si verifica.
   - Euristica di Nielsen violata e breve motivazione.

## Vincoli

- Non consultare il file 02b-valutazione-personale-usabilita.md, per evitare di influenzare la tua analisi.
- Non apportare modifiche al progetto o al prototipo.
- Tieni conto dei requisiti già documentati.
- Evita osservazioni generiche o miglioramenti puramente estetici.
- Segnala eventuali limitazioni riscontrate durante la verifica.

## Output

Presenta i problemi in ordine di importanza, riportando osservazioni concrete e motivazioni sintetiche.

Al termine attendi le mie indicazioni: confronteremo la tua analisi con quella che ho già svolto autonomamente.
```

---

**🤖 OpenCode — Estratto della risposta**

### Criticità verificate

| Priorità | Problema e situazione osservata | Euristica di Nielsen |
|---|---|---|
| **1 · Alta** | **Arrotondamento applicato anche quando non serve.** Con un conto di **2,20 €** e due versamenti da **1,10 €**, Splitly mostra una quota di **1,11 €**, un’eccedenza di **0,02 €** e chiede a entrambi di aggiungere **0,01 €**. Anche **0,14 € ÷ 2** produce **0,08 €** anziché **0,07 €**. | **H2 – Corrispondenza con il mondo reale.** È anzitutto un errore funzionale: il messaggio «Da aggiungere» contraddice sia il saldo reale sia il requisito di arrotondare *solo quando necessario*. |
| **2 · Alta** | **Risultati superati presentati come attuali.** Dopo aver eliminato Giulia, il contatore è passato a **1** e la stima si è aggiornata, ma nei «Risultati individuali» comparivano ancora **Marco e Giulia** con la vecchia quota. Ho osservato la stessa discrepanza modificando il totale. | **H1 – Visibilità dello stato del sistema.** Il calcolo su richiesta è coerente con il progetto; ciò che manca è un segnale che distingua l’ultimo calcolo dai dati correnti. |
| **3 · Alta** | **Un conto mai inserito può risultare saldato.** Dallo stato iniziale, premendo «Calcola divisione» senza compilare nulla, la stima resta **«— €»**, ma nei risultati la quota diventa **0,00 €** ed entrambi i partecipanti risultano con **«Quota saldata»**. | **H5 – Prevenzione degli errori; H9 – Riconoscimento e recupero dagli errori.** L’assenza del totale viene trasformata in un esito positivo, senza indicare cosa manca. |
| **4 · Alta** | **Importi non validi vengono reinterpretati in silenzio.** Il totale `12abc` è rimasto visibile nel campo, ma la divisione è stata calcolata su **12,00 €**. Un versamento di `-2` è rimasto nel campo mentre il risultato riportava **«Versato: 0,00 €»**. | **H5 e H9.** Il sistema accetta un dato e ne usa un altro senza spiegazione: l’utente può fidarsi del saldo senza accorgersi dell’errore di inserimento. |
| **5 · Media** | **Eliminazione senza recupero.** Attivando il cestino di Giulia, la riga già compilata è scomparsa immediatamente. Non è comparso un comando per ripristinarla. | **H3 – Controllo e libertà dell’utente.** Un’attivazione accidentale fa perdere nome e versamento; aggiungere una riga vuota non recupera i dati. |
| **6 · Media** | **I campi ripetuti sono poco distinguibili senza il contesto visivo.** Nello snapshot di accessibilità, i campi dei partecipanti si chiamano tutti «Nome» oppure «0,00». I cestini, invece, specificano già «Elimina partecipante 1», «Elimina partecipante 2». | **H6 – Riconoscimento anziché ricordo.** Il nome del campo importo comunica un valore di esempio, ma non dice né che si tratta del versamento né a chi appartiene. |

</details>

## 3. Valutazione delle osservazioni dell'AI

Dopo aver confrontato le osservazioni dell'agente AI con quelle emerse durante la mia valutazione personale, ho analizzato le criticità segnalate e deciso quali prendere in considerazione per la revisione del prototipo.

| Criticità | Euristiche&nbsp;violate | Decisione | Motivazione |
|---|:---:|---|---|
| Arrotondamento applicato anche quando non necessario | H2 | Rimandata all'implementazione | La verifica personale ha confermato il comportamento segnalato dall'AI. La criticità riguarda principalmente la correttezza della logica di calcolo, piuttosto che la progettazione dell'interfaccia. Per questo motivo, verrà affrontata durante lo sviluppo e il testing dell'applicazione. |
| Risultati non aggiornati dopo la modifica dei dati | H1 | Presa in considerazione | La verifica personale ha confermato la presenza di risultati non coerenti con i dati correnti. La gestione delle modifiche successive al calcolo verrà rivista durante la revisione del prototipo. |
| Calcolo consentito con dati mancanti | H5, H9 | Già individuata | Criticità già documentata nella fase 02b. |
| Validazione insufficiente dei campi di input | H5, H9 | Già individuata | Criticità già documentata nella fase 02b. |
| Eliminazione dei partecipanti senza possibilità di recupero | H3 | Presa in considerazione | La verifica personale ha confermato che l'eliminazione di un partecipante avviene senza richiesta di conferma né possibilità di annullare l'operazione. La gestione dell'eliminazione verrà rivista durante la revisione del prototipo. |
| Campi poco distinguibili senza il contesto visivo | H6 | Non presa in considerazione | Data la presenza del titolo «Partecipanti», ritengo che nel contesto visivo le etichette attuali siano sufficientemente chiare. Per averne conferma, sarebbe comunque necessario effettuare dei test con utenti reali. |

## 4. Problemi presi in considerazione

Di seguito documento i problemi individuati durante la valutazione dell'AI che ho scelto di prendere in considerazione per la revisione del prototipo.

### 4.1 – Risultati non aggiornati dopo la modifica dei dati

**Problema rilevato:** dopo aver effettuato il calcolo, il prototipo permette di modificare i dati inseriti, continuando a mostrare i risultati precedenti come se fossero ancora validi.

| Evidenza visiva | Euristica violata e motivazione |
|---|---|
| <img src="design/usabilita/02c-risultati-non-aggiornati.png" alt="Risultati individuali non aggiornati dopo la modifica dei dati" width="700"> | **1 – Visibilità dello stato del sistema**<br>Il sistema non aggiorna né rimuove i risultati precedenti dopo la modifica dei dati, mostrando informazioni che non corrispondono più allo stato attuale dell'applicazione. |

### 4.2 – Eliminazione dei partecipanti senza possibilità di recupero

**Problema rilevato:** il prototipo permette di eliminare un partecipante senza richiedere una conferma e senza offrire la possibilità di annullare l'operazione.

| Evidenza visiva | Euristica violata e motivazione |
|---|---|
| <img src="design/usabilita/02c-eliminazione-partecipante.png" alt="Eliminazione di un partecipante senza possibilità di recupero" width="600"> | **3 – Controllo e libertà dell'utente**<br>Il sistema non permette all'utente di annullare un'eliminazione effettuata per errore, costringendolo a inserire nuovamente i dati del partecipante. |

---

Il passo successivo sarà la [revisione e il perfezionamento del prototipo](02d-revisione-prototipo.md), tenendo conto delle criticità emerse durante la valutazione personale e di quelle prese in considerazione a seguito della valutazione dell'AI.