
# 02b – Valutazione personale dell'usabilità

Dopo aver realizzato la [prima versione del prototipo interattivo di Splitly](02a-progettazione-ui-e-prototipazione.md), ho effettuato una valutazione personale dell'usabilità, utilizzando come riferimento le [10 euristiche di Nielsen](https://www.trapstudio.it/ui-design-le-10-euristiche-di-nielsen/).

Ho analizzato l'interfaccia e verificato il comportamento del prototipo in diverse situazioni, con l'obiettivo di individuare eventuali criticità prima di passare alla valutazione assistita da OpenCode.

Ho scelto di svolgere questa analisi in autonomia, mantenendo le mie osservazioni indipendenti da quelle dell'AI, per poterle confrontare successivamente.

La valutazione è stata condotta attraverso un'analisi euristica del prototipo, senza il coinvolgimento di utenti reali.

## 1. Valutazione attraverso le euristiche di Nielsen

Di seguito documento i problemi individuati durante la valutazione, associando a ciascuno le relative euristiche violate e mostrando, attraverso gli screenshot, il comportamento osservato nel prototipo.

### 1.1 – Avviso ridondante dopo il calcolo della quota

**Problema rilevato:** dopo il calcolo della quota individuale, l'avviso generale sull'arrotondamento rimane visibile anche quando non è più necessario. Se viene effettuato un arrotondamento, inoltre, la spiegazione si ripete accanto al messaggio sull'eccedenza generata.

| Evidenza visiva | Euristica violata e motivazione |
|---|---|
| <img src="design/usabilita/02b-avviso-arrotondamento.png" alt="Avviso generale sull'arrotondamento ancora visibile dopo il calcolo della quota, con e senza arrotondamento" width="700"> | **8 – Design estetico e minimalista**<br>L'avviso generale diventa un'informazione superflua dopo il calcolo della quota e, in presenza di arrotondamento, ripete informazioni già comunicate. |

### 1.2 – Calcolo consentito con dati mancanti

**Problema rilevato:** il prototipo permette di eseguire il calcolo anche quando l'importo totale o i dati di uno o più partecipanti non sono stati inseriti, mostrando risultati non validi senza segnalare quali campi devono essere compilati.

In particolare, ho riscontrato due situazioni:

- **Tutti i campi vuoti:** il prototipo esegue il calcolo e mostra «Quota saldata» con importi pari a 0,00 €.
- **Partecipanti non compilati:** il prototipo include nel calcolo anche i partecipanti con i campi vuoti, senza segnalare i dati mancanti.

| Evidenza visiva | Euristiche violate e motivazioni |
|---|---|
| <img src="design/usabilita/02b-calcolo-con-dati-mancanti.png" alt="Risultati del calcolo con tutti i campi vuoti e con un partecipante non compilato" width="440"> | **5 – Prevenzione degli errori**<br>Il sistema permette di eseguire il calcolo anche con dati mancanti o incompleti.<br><br>**9 – Aiutare gli utenti a riconoscere, diagnosticare e recuperare dagli errori**<br>Il sistema non mostra messaggi che aiutino l'utente a individuare e correggere i campi mancanti. |

### 1.3 – Validazione insufficiente dei campi di input

**Problema rilevato:** il prototipo permette di inserire caratteri non numerici nei campi degli importi e di eseguire comunque il calcolo, interpretando i valori non validi come 0,00 € senza segnalare l'errore.

In particolare, ho riscontrato che inserendo `abc` come importo versato, il prototipo mostra nei risultati «Versato: 0,00 €» e calcola quanto il partecipante deve aggiungere, nonostante il valore inserito non sia valido.

| Evidenza visiva | Euristiche violate e motivazioni |
|---|---|
| <img src="design/usabilita/02b-validazione-input.png" alt="Importo non numerico interpretato come zero senza segnalazione dell'errore" width="220"> | **5 – Prevenzione degli errori**<br>Il sistema permette di eseguire il calcolo utilizzando importi non validi.<br><br>**9 – Aiutare gli utenti a riconoscere, diagnosticare e recuperare dagli errori**<br>Il sistema non segnala il valore non valido, né indica all'utente come correggerlo. |

**Nota:** non considero un errore la possibilità di inserire numeri nel campo "Nome" perché preferisco lasciare agli utenti la libertà di utilizzare anche soprannomi o identificativi numerici.

### 1.4 – Calcolo consentito con un solo partecipante

**Problema rilevato:** il prototipo permette di ridurre il numero di partecipanti a uno e di eseguire comunque il calcolo. Sebbene il risultato sia matematicamente corretto, questo comportamento non è coerente con lo scopo dell'applicazione, pensata per dividere un conto tra più persone.

| Evidenza visiva | Euristica violata e motivazione |
|---|---|
| <img src="design/usabilita/02b-numero-minimo-partecipanti.png" alt="Calcolo consentito in presenza di un solo partecipante" width="220"> | **5 – Prevenzione degli errori**<br>Il sistema non impedisce all'utente di ridurre il numero di partecipanti al di sotto del minimo necessario per effettuare una divisione del conto. |
---

Terminata la valutazione personale dell'usabilità, sono passata alla [valutazione assistita da OpenCode](02c-valutazione-usabilita-ai.md), con l'obiettivo di confrontare le mie osservazioni con quelle dell'AI e individuare eventuali ulteriori criticità prima di perfezionare il prototipo.