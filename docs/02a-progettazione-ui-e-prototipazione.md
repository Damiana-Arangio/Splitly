
# 02a – Progettazione UI e prototipazione

Dopo aver definito i [requisiti di Splitly](01-analisi-requisiti-plan.md), ho utilizzato Google Stitch per progettare l'interfaccia e realizzare una prima versione del prototipo interattivo.

Ho scelto di procedere in modo incrementale, partendo da una schermata statica e introducendo progressivamente le interazioni principali.

**🔗 [Clicca qui per provare il prototipo interattivo di Splitly](https://stitch.google.com/preview/3921419370842371541?node-id=d11161f28b1241e59d05ca7b2c4482f6)**

Di seguito documento le principali fasi che mi hanno portata alla realizzazione del prototipo, dalla progettazione dell'interfaccia iniziale all'introduzione progressiva delle interazioni.

## 1. Progettazione dello stato iniziale

Per guidare Google Stitch nella generazione dell'interfaccia, ho strutturato il prompt in sette sezioni: piattaforma, contesto e obiettivo, target, struttura dell'interfaccia, stile grafico, usabilità e accessibilità, vincoli.

Ho richiesto inizialmente una schermata statica, rimandando le interazioni a prompt successivi.

Nella progettazione dell'interfaccia ho tenuto conto di alcuni principi della Gestalt, in particolare la **prossimità**, raggruppando visivamente gli elementi correlati, e la **somiglianza**, mantenendo uno stile coerente per gli elementi con la stessa funzione.

<details>
<summary>💬 Clicca qui per visualizzare il prompt</summary>

**👤 Io — Prompt per la progettazione dello stato iniziale**

```text
PIATTAFORMA
Progetta l'interfaccia di una web app responsive con approccio mobile-first chiamata Splitly, da sviluppare successivamente con HTML, CSS e JavaScript Vanilla.

CONTESTO E OBIETTIVO
Splitly permette di dividere un conto tra amici in parti uguali, registrare i versamenti individuali e calcolare quanto ciascun partecipante deve ancora aggiungere o ricevere come resto.

TARGET
Persone di diverse fasce d'età che desiderano dividere rapidamente e facilmente un conto tra amici.

STRUTTURA DELL'INTERFACCIA
Realizza un'unica pagina, rappresentando per il momento soltanto lo stato iniziale dell'applicazione.

Organizza la pagina nelle seguenti sezioni, rispettando l'ordine indicato.

1. Header
- Mostra soltanto il nome Splitly, centrato e in grassetto.

2. Introduzione
- Inserisci una breve descrizione dello scopo dell'applicazione, allineata a sinistra.

3. Importo totale e divisione
Raggruppa in un unico riquadro i seguenti elementi:

- Un campo per l'importo totale del conto in euro, inizialmente vuoto, con placeholder «0,00».
- Un riquadro riepilogativo che mostri a sinistra l'operazione di divisione tra l'importo totale e il numero dei partecipanti e a destra la quota individuale.
- Rappresenta l'operazione in forma sintetica: «€ 0,00 ÷ 2 partecipanti».
- Evidenzia la quota individuale all'interno di un piccolo riquadro, mostrando inizialmente «— €», poiché non è ancora stata calcolata.
- Inserisci una nota informativa sull'arrotondamento per eccesso al centesimo superiore.

4. Partecipanti
Raggruppa tutti gli elementi della sezione in un unico riquadro.

- Mostra inizialmente due righe vuote per consentire l'inserimento dei dati di due partecipanti.
- Mostra il numero complessivo dei partecipanti accanto al titolo della sezione.
- Per ogni partecipante inserisci un numero identificativo, un campo per il nome con placeholder «Nome», un campo per l'importo versato con placeholder «0,00» e un pulsante con l'icona del cestino.
- Posiziona gli elementi di ciascun partecipante sulla stessa riga, assegnando al campo del nome una larghezza maggiore rispetto a quello dell'importo versato.
- Garantisci spazio sufficiente per visualizzare il nome e gli importi con il simbolo dell'euro e due cifre decimali.
- Sotto l'elenco inserisci un pulsante «Aggiungi partecipante» con un'icona che rappresenti una persona con il simbolo «+».

5. Calcolo e risultati
- Inserisci un pulsante «Calcola divisione» con l'icona della calcolatrice.
- Sotto il pulsante inserisci un riquadro che rappresenti lo stato vuoto dei risultati, con un'icona, il titolo «Nessun calcolo eseguito» e la descrizione «Inserisci i dati e calcola la divisione per visualizzare i risultati».

STILE GRAFICO

Stile generale e layout
- Design moderno, semplice e minimale.
- Interfaccia organizzata in un'unica colonna centrata.
- Layout adattabile alle diverse dimensioni dello schermo, prestando particolare attenzione agli smartphone con larghezze comprese tra 360 e 430 px.
- Angoli leggermente arrotondati.
- Spaziature regolari e coerenti.

Palette cromatica
- Sfondo della pagina grigio-azzurro molto chiaro.
- Riquadri principali bianchi.
- Campo dell'importo totale, riquadro della divisione stimata e righe dei partecipanti in azzurro molto chiaro.
- Campi del nome e dell'importo versato dai partecipanti bianchi.
- Quota individuale evidenziata in un piccolo riquadro blu notte con testo bianco.
- Nota informativa sull'arrotondamento con sfondo azzurro chiaro.
- Contatore e numeri identificativi dei partecipanti all'interno di piccoli cerchi azzurri.
- Pulsante secondario «Aggiungi partecipante» azzurro chiaro con testo blu scuro.
- Pulsante principale «Calcola divisione» blu notte con testo bianco.

Tipografia
- Utilizza il font Inter per tutta l'interfaccia.
- Testi prevalentemente scuri.
- Placeholder grigi, distinguibili dai valori inseriti.
- Gerarchia tipografica coerente, utilizzando dimensioni e pesi differenti per titoli, etichette, importi e testi informativi.

USABILITÀ E ACCESSIBILITÀ
- Raggruppa visivamente gli elementi correlati.
- Utilizza lo stesso stile grafico per gli elementi con la stessa funzione.
- Garantisci un buon contrasto tra testi e sfondo.
- Utilizza caratteri leggibili e campi e pulsanti di dimensioni adeguate all'interazione da smartphone.
- Evita di troncare i testi.
- Accompagna le icone con etichette testuali quando la loro funzione non è immediatamente comprensibile.

VINCOLI
- Tutti i testi devono essere in italiano.
- Non aggiungere loghi, menu, profili utente, badge promozionali, esempi rapidi o altri elementi non richiesti.
- Rispetta l'ordine delle sezioni indicato.
- Genera esclusivamente lo stato iniziale dell'applicazione.
- Realizza una schermata statica, senza implementare interazioni, logiche di calcolo o validazioni.
- Non aggiungere alert, modali o messaggi di errore non richiesti.
- Le interazioni e gli stati successivi saranno definiti progressivamente attraverso ulteriori prompt, mantenendo la coerenza grafica con la schermata iniziale.
```

</details>

### Stato iniziale ottenuto

| Parte superiore | Parte inferiore |
|---|---|
| <img src="design/prototipazione/02a-stato-iniziale.png" alt="Splitly - Stato iniziale" width="320"> | <img src="design/prototipazione/02a-stato-iniziale-risultati-vuoti.png" alt="Splitly - Stato vuoto dei risultati" width="320"> |

## 2. Prototipazione interattiva

Una volta definito lo stato iniziale, ho introdotto progressivamente le interazioni principali, verificandone il funzionamento attraverso l'anteprima del prototipo.

### 2.1 – Aggiunta dei partecipanti

Per permettere l'aggiunta di nuovi partecipanti, ho chiesto che, cliccando sul pulsante «Aggiungi partecipante», venisse inserita una nuova riga nella pagina, aggiornando automaticamente il contatore e la divisione stimata.

<details>
<summary>💬 Clicca qui per visualizzare la sintesi del prompt</summary>

**👤 Io — Sintesi del prompt**

- Al click sul pulsante «Aggiungi partecipante», inserisci una nuova riga direttamente nella pagina.
- Mostra il numero identificativo e i campi vuoti per il nome e l'importo versato.
- Aggiorna automaticamente il contatore dei partecipanti e il numero riportato nella divisione stimata.
- Mantieni lo stile grafico delle righe esistenti.

</details>

### Risultato ottenuto

<img src="design/prototipazione/02a-aggiunta-partecipante.png" alt="Aggiunta del terzo partecipante e aggiornamento del contatore" width="320">

### 2.2 – Calcolo dinamico della quota individuale

Dopo aver aggiunto la gestione dei partecipanti, ho chiesto di aggiornare automaticamente la quota individuale quando cambia l'importo totale o il numero dei partecipanti, mostrando anche l'eventuale eccedenza dovuta all'arrotondamento.

<details>
<summary>💬 Clicca qui per visualizzare la sintesi del prompt</summary>

**👤 Io — Sintesi del prompt**

- Aggiorna automaticamente la divisione stimata quando cambia l'importo totale o il numero dei partecipanti.
- Calcola la quota individuale, arrotondandola per eccesso al centesimo quando necessario.
- Mostra l'eventuale eccedenza complessiva generata dall'arrotondamento.
- Mantieni invariati la struttura dell'interfaccia e lo stile grafico già definiti.

</details>

### Risultato ottenuto

| Divisione tra 2 partecipanti | Divisione tra 3 partecipanti |
|---|---|
| <img src="design/prototipazione/02a-stima-due-partecipanti.png" alt="Conto di 10 euro diviso tra 2 partecipanti: quota di 5 euro" width="280"> | <img src="design/prototipazione/02a-stima-tre-partecipanti.png" alt="Conto di 10 euro diviso tra 3 partecipanti: quota di 3,34 euro ed eccedenza di 0,02 euro" width="280"> |

### 2.3 – Calcolo e visualizzazione dei risultati individuali

Per mostrare quanto ciascun partecipante deve aggiungere o ricevere, ho chiesto di rendere funzionante il pulsante «Calcola divisione» e di visualizzare i risultati in base ai dati inseriti.

<details>
<summary>💬 Clicca qui per visualizzare la sintesi del prompt</summary>

**👤 Io — Sintesi del prompt**

- Al click sul pulsante «Calcola divisione», sostituisci lo stato vuoto con la sezione «Risultati individuali».
- Mostra nel titolo della sezione anche la quota individuale, senza aggiungere icone decorative.
- Per ogni partecipante, mostra il numero identificativo, il nome e l'importo versato.
- Calcola la differenza tra l'importo versato e la quota individuale arrotondata.
- Distingui i tre possibili risultati:
  - **Da ricevere:** mostra la dicitura a sinistra e l'importo preceduto da `+` in un badge verde a destra.
  - **Da aggiungere:** mostra la dicitura a sinistra e l'importo preceduto da `−` in un badge rosso a destra.
  - **Quota saldata:** mostra una piccola spunta verde seguita dal testo nero «Quota saldata», senza badge, allineati a destra.
- Organizza i risultati in riquadri separati, mantenendo il nome e l'importo versato nella parte superiore e il risultato nella parte inferiore.
- Garantisci una disposizione leggibile su smartphone, evitando sovrapposizioni e testi troncati.
- Mantieni invariati lo stile grafico generale e le interazioni già definite.

</details>

### Risultato ottenuto

| Importo totale e dati inseriti | Risultati individuali |
|---|---|
| <img src="design/prototipazione/02a-dati-senza-arrotondamento.png" alt="Importo totale di 30 euro e dati dei tre partecipanti" width="320"> | <img src="design/prototipazione/02a-risultati-senza-arrotondamento.png" alt="Risultati individuali dopo il calcolo della divisione" width="320"> |

---

Una volta completata la prima versione del prototipo interattivo, sono passata alla [valutazione personale dell'usabilità](02a-valutazione-personale-usabilita.md), utilizzando le 10 euristiche di Nielsen per individuare eventuali criticità prima di confrontare le mie osservazioni con quelle di OpenCode.