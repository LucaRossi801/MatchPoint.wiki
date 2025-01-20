# MatchPoint
DOCUMENTAZIONE V. 1.5.2
## 1. Gestione del progetto
In questo capitolo vengono discussi i temi riguardanti la gestione del progetto, la divisione del lavoro negli sprint, e l'organizzazione del personale.  

### 1.1 SCRUM Team
Per la gestione del progetto si è adottato un approccio di tipo SCRUM per il quale vengono definiti diversi Sprint organizzati come segue:
#### 1.1.1 Stesura del Project Plan (V.1.0)
02/11/2024 - 09/11/2024  
In questo Sprint la stesura del Project Plan è stata divisa in 3 parti e ognuna è stata assegnata a un componente del team differente, infine si collabora tutti al controllo finale per correggere eventuali refusi e rivedere degli aspetti alla luce di nuove idee.  Inoltre questo approccio permette almeno un doppio, se non triplo, controllo che garantisce un'alta qualità della documentazione.  Lo Sprint backlog era la creazione della prima versione del Project Plan presente anche in formato PDF, in modo tale che nella cartella "Documentazione" e poi "Versioni del Project Plan" si trovino tutte le versioni create.
#### 1.1.2	Stesura dei requisiti e diagrammi UML
09/11/2024 - 16/11/2024  
In questo Sprint il team si è focalizzato principalmente sulla creazione di diagrammi UML, in particolare il diagramma delle classi, da cui poi si è sviluppata la parte lato codice, seguendo la Model Drive Architecture (MDA) secondo cui, prima di effettuare qualsiasi modifica al codice, bisognerà modificare il modello. Abbiamo creato un diagramma delle classi UML utilizzando Papyrus su Eclipse per generare una prima bozza di codice Java da cui poi siamo partiti per sviluppare il codice completo. Ci siamo divisi le classi equamente, poi a turno abbiamo controllato il lavoro altrui per verificare la qualità di esso. Oltre al diagramma delle classi si sono sviluppati altri diagrammi:
- diagramma dei casi d'uso
- diagramma della macchina a stati sullo stato di prenotazione
- diagramma di sequenza su login e register   
- diagramma di comunicazione
- diagramma delle attività  
- diagramma dei componenti
- diagramma dei package  

(La spiegazione dettagliata di essi verrà fornita nel capitolo 3.1).   
  
Inoltre si sono spesi tempo ed energie, prima della fase di programmazione, nella stesura del file di testo "Documentazione", in particolare sono stati sviluppati i capitoli 1 ("Gestione del progetto") e 2 ("Requisiti") con i rispettivi sotto-capitoli. In più, come appena ribadito, il capitolo 3.1 è già in fase di scrittura dato che man mano che vengono creati i diagrammi essi vengono dettagliatamente documentati nel suddetto capitolo.
#### 1.1.3 Bozza GUI e implementazione DB   
17/11/2024 - 30/11/2024   
In questo Sprint si sono dedicate molte energie per il perfezionamento dei primi due capitoli della documentazione, inoltre il team si è focalizzato molto sulla creazione di una prima bozza di interfaccia grafica: dopo aver scelto accuratamente il logo e lo sfondo dell'interfaccia è stata implementata una schermata di esso sfocata con la scritta "Clicca ovunque per continuare", una volta cliccato con il mouse la sfocatura scompare e al suo posto si presentano tre bottoni uno per il login e due per i due casi di registrazione (Gestore e Giocatore). In questa fase ci si è fermati fino all'inserimento dei dati nella fase di register e login con conseguente controllo della correttezza di essi. Per fare ciò il team di sviluppo ha deciso di utilizzare DB Browser for SQLite che ha permesso di avere un DataBase su cui affidarsi per le uniche operazioni implementate finora, ovvero login e register (maggiori dettagli sull'interfaccia grafica verranno forniti nel capitolo 2.2 ("Requisiti GUI").

#### 1.1.4 Testing e Implementazione GUI   
01/12/2024 - 20/12/2024   
In questo sprint più lungo degli altri, dopo aver sviluppato i casi di test, si ha lavorato moltissimo sull'interfaccia grafica e ovviamente sull'aggiunta, ove necessario, di metodi utili per il lato grafico. Il team non si è limitato a fare un'interfaccia basilare, ma ha investito molte energie per renderla quantomeno gradevole alla vista oltre a essere ovviamente funzionale. Sono state implementate tutte le funzionalità del software, ciononostante manca ancora un'ultima fase di verifica e l'inserimento di ulteriori vincoli per evitare lo svilupparsi di errori anomali.  

#### 1.1.5  Implementazione pagamento   
21/12/2024 - 29/12/2024   
In questo sprint natalizio il team di sviluppo ha lavorato molto sull'implementazione dell'interfaccia di pagamento.

#### 1.1.6 Perfezionamento dettagli e documentazione   
30/12/2024 - 15/01/2025   
Il team ha lavorato per correggere piccoli errori o imprecisioni lavorando in modo concorrente per la conclusione del progetto.
    
### 1.2 People Management e Team Organization   
L'organizzazione delle persone è stata effettuata seguendo il modello del team Agile, esso gestisce autonomamente il proprio lavoro durante lo Sprint, un ciclo di lavoro che dura solitamente tra 1 e 4 settimane, con l'obiettivo di raggiungere i risultati stabiliti nello Sprint Backlog. Il team ha ovviamente seguito sempre quelli che sono i principi cardine dell'Agile:
-	Individui e interazioni sopra processi e tools: molta importanza alle persone e a come la loro comunicazione si organizza, come un team è organizzato.  
-	Software funzionante sopra documentazione integrale.  
-	Collaborazione con il cliente sopra negoziazione del contratto: comunicazione tra colleghi, senza necessariamente formalizzare tutto.  
-	Rispondere ai cambiamenti sopra seguire un piano: rispondere al cambiamento seguendo un piano adatto.    
#### 1.2.1 Comunicazione   
Il team ha comunicato principalmente vis a vis e, quando non possibile, è stato sfruttato un gruppo Whatsapp creato ad hoc in cui tenere traccia dei progressi e per esporre eventuali dubbi o perplessità. In particolare coloro che hanno coperto la maggior parte del codice si sono trovati praticamente tutti i giorni di persona per poter avere un riscontro immediato e per garantire uno sviluppo efficiente del codice, mentre l'altro membro ha lavorato principalmente in smart working, escludendo ovviamente riunioni occasionali per garantire che tutti fossero al passo con i progressi.   
#### 1.2.2 Suddivisione ruoli  
Dunque, entrando nello specifico, dopo una prima fase in cui gli studenti hanno lavorato in modo concorrente per la stesura del Project Plan e dei requisiti i compiti sono stati suddivisi equamente:  
- Luca Rossi: il capo gruppo, colui che ha coordinato il lavoro di tutto il progetto e ha seguito attentamente tutte le sue fasi, in particolare si è dedicato al codice (programmazione e testing) e alla stesura del capitolo 1, tenendo traccia dei vari sprint, inoltre ha steso il diagramma UML state machine.
- Filippo Bonfanti: il programmatore più esperto del team, ha seguito attentamente tutta la fase di progettazione e testing, ha aiutato i suoi colleghi in momenti di difficoltà. Ha creato il diagramma UML dei casi d'uso.
- Matteo Colombi: si è dedicato principalmente alla stesura della documentazione rimanente, oltre che aver dato un apporto significativo alla programmazione soprattutto nei momenti dove il carico di lavoro era alto. Ha creato i diagrammi UML rimanenti.

### 1.3 Kanban Board  
Per un'ottima organizzazione del lavoro il team di sviluppo ha deciso di creare una Kanban Board per tenere traccia dei compiti da svolgere e del loro stato attuale, ci sono 4 stati: "To Do", "In Progress", "Done", "In revision" e questa è la suddivisione verticale, mentre quella orizzontale è basata sulle persone a cui è stato assegnato un determinato compito, e può essere una persona singola oppure più persone. Questo metodo aiuta anche visivamente i partecipanti del team di sviluppo e li mantiene motivati.

### 1.4 Decisioni
#### Decisione 1: Rimozione della feature dei servizi offerti dal campo  
Rispetto al Project Plan il team di sviluppo ha deciso di abbandonare la feature dei servizi offerti dal campo poiché poco inerente allo scopo dell'applicazione e si assume che l'unico servizio sia lo spogliatoio e che esso sia sempre disponibile e incluso nel prezzo. Questa decisione è stata anche presa per mancanza di tempo per lo sviluppo, ciò non toglie che in futuro ci possa essere una nuova implementazione a riguardo.  
Problema: La feature dei servizi offerti dal campo è poco inerente allo scopo dell'applicazione e risulta difficile da implementare entro i tempi previsti.  
Decisione: Rimuovere la feature, assumendo che l'unico servizio disponibile sia lo spogliatoio, sempre incluso nel prezzo.
- Stato: implementazione sospesa, feature non inclusa nel progetto attuale.
- Presupposti: si ritiene che la mancanza di questa feature non comprometta gli obiettivi principali dell'applicazione.
- Alternative: mantenere la feature con una versione semplificata, posticipare lo sviluppo a un aggiornamento futuro.
- Motivazioni: mancanza di tempo per lo sviluppo e basso valore aggiunto rispetto agli obiettivi principali.
- Implicazioni: riduzione del carico di lavoro attuale, possibilità di aggiungere la feature in una futura iterazione.
- Appunti: monitorare il feedback degli utenti per valutare la necessità di reintegrare la feature in futuro.      
Un'altra scelta presa dal team di sviluppo è quella di creare un pagamento fittizio che viene effettuato cliccando con il mouse sulla schermata che appare, poiché è un progetto universitario e per essere testato senza inserire carte di credito o altri dati sensibili, dato che non è lo scopo del progetto.   
#### Decisione 2: Pagamento fittizio per simulare transazioni  
Un'altra scelta presa dal team di sviluppo è quella di creare un pagamento fittizio che viene effettuato cliccando con il mouse sulla schermata che appare, poiché è un progetto universitario e per essere testato senza inserire carte di credito o altri dati sensibili, dato che non è lo scopo del progetto.  
- Problema: necessità di implementare un sistema di pagamento senza richiedere dati sensibili, dato il contesto universitario del progetto.
- Decisione: creare un pagamento fittizio che si effettua cliccando su una schermata dedicata.
- Stato: soluzione implementata per soddisfare i requisiti di test.
- Presupposti: si considera sufficiente una simulazione per validare il flusso di pagamento.
- Alternative: integrare un sistema di pagamento reale o utilizzare sandbox di provider esterni.
- Motivazioni: evitare complicazioni legate alla gestione di dati sensibili e mantenere il focus sugli obiettivi del progetto.
- Implicazioni: test semplificati, nessuna gestione di dati sensibili, ma impossibilità di verificare transazioni reali.
- Appunti: esplorare integrazioni con sandbox o metodi reali in caso di sviluppo futuro.    



## 2.	Requisiti
### 2.1 Tecniche di elicitazione dei requisiti
L’elicitazione dei requisiti per relativi a MatchPoint è stata effettuata adottando tecniche compatibili con le risorse e il tempo a disposizione, in particolare:
-	Discussioni di gruppo:  il team ha organizzato meeting per identificare e analizzare le funzionalità principali del progetto. Questi momenti di confronto hanno permesso di definire i requisiti chiave, come la gestione delle prenotazioni, il sistema di login e registrazione, e l’interfaccia grafica.
-	Feedback simulato dagli utenti:  sono stati coinvolti amici e colleghi universitari come utenti simulati per raccogliere feedback preliminari sulle funzionalità desiderate. Questo metodo ha aiutato a capire le necessità di usabilità e semplicità dell’interfaccia.
-	Analisi di scenari d’uso:  sono stati creati scenari pratici basati su casi d’uso ipotetici, come la prenotazione di un campo da parte di un giocatore o l’aggiunta di un nuovo centro da parte di un gestore. Questo ha permesso al team di individuare funzionalità fondamentali e di sviluppare i diagrammi UML.

### 2.2 Requisiti funzionali   
| **ID**   | **Requisito**                                                                                                                                                                                                                                                                                                                                                   | **Rationale**                                                                                                                                                                                                                       |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FUN.1    | Il sistema deve consentire la registrazione di giocatori con i seguenti attributi: nome, cognome, data di nascita, email (univoca), username (univoco), password, nome squadra. Deve inoltre consentire la registrazione di gestori con i seguenti attributi: nome, cognome, data di nascita, email (univoca), username (univoco), password, certificazioni, competenze. | È fondamentale garantire che sia i giocatori sia i gestori possano registrarsi con un set minimo di informazioni necessarie per identificare gli utenti, gestire correttamente i dati e creare un sistema sicuro e personalizzato.    |
| FUN.2    | Il sistema deve permettere il login mediante l’inserimento di username e password.                                                                                                                                                                                                                                      | Consente agli utenti di accedere al sistema in modo sicuro, verificando la loro identità per accedere a funzioni personalizzate.                                                            |
| FUN.3.1  | I giocatori devono poter inserire una prenotazione selezionando il centro e i campi associati al centro scelto, specificando la data e l’ora (dalle 8:00 alle 23:00). Una volta selezionati, devono visualizzare un riepilogo che confermi la disponibilità e, se possibile, procedere alla conferma della prenotazione.                      | Permette ai giocatori di organizzare e gestire le loro partite in modo semplice e intuitivo, garantendo che la disponibilità dei campi sia rispettata.                                       |
| FUN.3.2  | Dopo aver confermato una prenotazione disponibile, il sistema deve attivare una funzione di pagamento che consenta il saldo tramite carta.                                                                                                                                                                             | Garantisce che il processo di prenotazione sia completato in modo efficace e immediato, con un sistema di pagamento sicuro integrato.                                                       |
| FUN.3.3  | I giocatori devono poter visualizzare tutte le loro prenotazioni, ordinate in base alla data e all’orario.                                                                                                                                       | Fornisce ai giocatori una panoramica chiara e organizzata delle loro prenotazioni, rendendo più facile la gestione delle attività programmate.                                               |
| FUN.3.4  | I giocatori devono poter modificare una prenotazione entro 24 ore dall’orario di inizio.                                                                                                                                                                                                                                | Consente una certa flessibilità per l’utente senza compromettere l’organizzazione generale del sistema e la gestione delle risorse.                                                         |
| FUN.3.5  | I giocatori devono poter eliminare una prenotazione entro 24 ore dall’orario di inizio. Non possono eliminare prenotazioni già passate.                                                                                                                                                                                 | Riduce gli imprevisti per i gestori e garantisce una gestione coerente delle risorse senza conflitti con le prenotazioni precedenti.                                                         |
| FUN.3.6  | Se una prenotazione viene modificata, il sistema deve verificare se il costo è maggiore o minore rispetto all’importo originale. In caso di aumento del costo, l’utente deve saldare l’importo mancante. In caso di diminuzione, l’utente può richiedere un rimborso.                                                     | Garantisce una gestione trasparente ed equa delle modifiche, tutelando sia gli utenti sia il gestore.                                                                                       |
| FUN.4.1  | I gestori devono poter inserire un centro, specificando il nome, la provincia e il comune. Durante la creazione, possono aggiungere i campi associati al centro, ma possono anche crearne uno senza campi, aggiungendoli successivamente.                                                                                  | Consente ai gestori di creare e gestire i centri con flessibilità, supportando la configurazione iniziale e future espansioni o modifiche.                                                  |
| FUN.4.2  | I gestori devono poter modificare tutti i dettagli di un centro, come il nome, la provincia e il comune.                                                                                                                                                                                                                | Garantisce che i centri possano essere aggiornati per riflettere eventuali cambiamenti amministrativi o gestionali.                                                                          |
| FUN.4.3  | I gestori devono poter aggiungere campi a un centro in qualsiasi momento, specificando parametri come la tipologia, il costo notturno, il costo diurno, la dimensione e se è coperto.                                                                                                                                     | Fornisce flessibilità nella gestione e ottimizzazione delle risorse disponibili in un centro.                                                                                                |
| FUN.4.4  | I gestori devono poter modificare i dettagli di un campo, inclusi la tipologia, il costo notturno, il costo diurno, la dimensione e se è coperto.                                                                                                                                                                       | Supporta l’aggiornamento delle strutture in base a cambiamenti nei costi, configurazioni o preferenze degli utenti.                                                                          |
| FUN.4.5  | I gestori devono poter eliminare uno o più campi, anche tutti i campi di un centro.                                                                                                                                                                                                                                   | Fornisce controllo totale sulle risorse del centro, permettendo la rimozione di strutture non più utilizzate o rilevanti.                                                                    |
| FUN.4.6  | I gestori devono poter eliminare uno o più centri.                                                                                                                                                                                                                                                                     | Consente di mantenere aggiornato il sistema eliminando centri non più attivi o gestiti.                                                                                                     |
| FUN.4.7  | I gestori devono poter visualizzare tutte le prenotazioni per ogni campo e centro, ordinate per giorno e orario.                                                                                                                                                                                                       | Offre una panoramica organizzata e dettagliata delle attività, semplificando la gestione e la supervisione delle risorse prenotate.                                                         |

### 2.3 Requisiti GUI    
| **ID**   | **Requirement / Rationale**                                                                                                                                      | **Input Ref.**              |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| GUI.1    | La GUI deve adottare il colore predominante verde acqua per garantire un’identità visiva coerente in tutte le schermate, inclusi logo, sfondo e bottoni.           |                             |
| GUI.2    | Il logo deve essere progettato in modo che includa un’icona simile a quella di Google Maps e rappresenti una pallina sportiva, evidenziando lo scopo del software.|                             |
| GUI.3    | Lo sfondo principale deve includere un’immagine che richiami il calcio, mantenendo la semplicità per evitare di appesantire l’interfaccia.                        |                             |
| GUI.4    | All’avvio, lo sfondo deve essere sfocato e accompagnato dalla scritta "CLICCA OVUNQUE PER CONTINUARE!" per rendere dinamica la transizione alla schermata Home.    |                             |
| GUI.5    | Il titolo della schermata principale deve utilizzare il font SansSerif in grassetto, colore verde acqua con sfumatura nera opaca e dimensione di 100 pixel.       |                             |
| GUI.6    | I bottoni devono avere angoli arrotondati, colore verde acqua (hover più scuro) e utilizzo coerente del metodo `createFlatButton` per stile uniforme.             |                             |
| GUI.7    | La schermata di Login deve includere il titolo "Login" e campi per Username e Password, con font "Montserrat" e contrasti cromatici chiari.                      | FUN.2                       |
| GUI.8    | La schermata di registrazione deve differenziare le informazioni richieste per Giocatore e Gestore, utilizzando un calendario per la selezione della data.       | FUN.1                       |
| GUI.9    | La schermata di registrazione per il Gestore deve includere campi aggiuntivi come "Certificazione" e "Competenze".                                                | FUN.1                       |
| GUI.10   | Dopo il login, il Giocatore deve accedere a una schermata che permetta di selezionare il centro sportivo e il campo per effettuare una prenotazione.              | FUN.3.1                     |
| GUI.11   | La schermata di selezione del centro deve includere un menù a tendina per la scelta della provincia, che aggiorna dinamicamente i centri sportivi disponibili.    | FUN.4.1                     |
| GUI.12   | La selezione del centro sportivo deve avvenire tramite un pulsante "V" accanto al nome del centro, garantendo chiarezza e semplicità.                             | FUN.4.1                     |
| GUI.13   | Dopo la selezione del centro sportivo, deve aprirsi una finestra per la scelta del campo. Deve includere informazioni come tipologia e dimensioni del campo.       | FUN.4.3                     |
| GUI.14   | La selezione del campo deve avvenire nello stesso modo del centro sportivo, con un pulsante "V" accanto a ogni opzione.                                           | FUN.4.3                     |


### 2.4 Qualità che hanno guidato il progetto      
Durante lo sviluppo del progetto si è tenuto conto dei fattori di qualità del software (tassonomia di McCall) e degli standard ISO 9126 e IEEE 730; in particolare ci si è focalizzati su alcuni aspetti fondamentali:
* Qualità del prodotto  
•	  Correttezza: aderenza alle specifiche funzionali.  
•	  Affidabilità: prestazioni costanti nel tempo.  
•	  Efficienza: utilizzo ottimale delle risorse.  
•	  Usabilità: facilità di apprendimento e utilizzo.  
* Qualità del processo  
•	  Manutenibilità: facilità di individuare e correggere errori.  
•	  Flessibilità: capacità di implementare cambiamenti.  
•	  Testabilità: facilità di verifica delle funzionalità.  
* Aspetti legati alla transizione del prodotto  
•	  Portabilità: adattabilità a diversi ambienti.  
•	  Interoperabilità: capacità di interfacciarsi con altri sistemi.    
  
Inoltre, il progetto è sempre stato orientato verso il Capability Maturity Model (CMM), adottando un approccio strutturato e sistematico per la gestione dei requisiti, la pianificazione, il controllo della qualità e il miglioramento continuo.   

## 3.	Architettura e Design
Nel terzo capitolo viene illustrato il design del progetto: partendo dai diagrammi UML, passando per le misurazioni fino ai pattern di design; in questo modo sarà possibile spiegare ogni dettaglio di "MatchPoint".     

### 3.1 Architettura  
#### 3.1.1 Architettura a Strati (Layered)   

Il nostro progetto si basa sull'adozione di un'architettura a strati (layered), un modello ben strutturato che consente di organizzare i componenti del sistema in livelli gerarchici e logicamente separati. Questo stile architetturale offre chiarezza nella gestione del flusso di dati e delle responsabilità, migliorando la manutenibilità, la modularità e la scalabilità del sistema. Di seguito, analizziamo come lo stile a strati è stato implementato nel nostro progetto e quali vantaggi ha offerto.


**Problema Affrontato**   
Nel nostro sistema, possiamo identificare chiaramente classi distinte di servizi che si prestano a essere organizzate gerarchicamente. Ad esempio, la gestione delle prenotazioni, la registrazione degli utenti e il pagamento richiedono un'architettura che separi le funzionalità di base (come l'accesso ai dati) dalla logica applicativa e dall'interfaccia utente. 

Per evitare che i componenti interagiscano in modo eccessivamente complesso o disordinato, abbiamo deciso di suddividere il sistema in strati ben definiti, dove ogni strato dipende dai servizi forniti dagli strati inferiori. In questo modo, ogni livello è responsabile di specifici compiti, garantendo una chiara divisione delle responsabilità.


**Contesto**   
Il nostro sistema comprende funzionalità complesse, come:
- **Registrazione e autenticazione degli utenti** (giocatori e gestori).
- **Gestione delle prenotazioni**, inclusi filtri per provincia, centri e campi associati.
- **Elaborazione dei pagamenti**, con gestione di eventuali rimborsi o costi aggiuntivi.
- **Gestione delle risorse da parte dei gestori**, come centri sportivi, campi e prenotazioni associate.

Ogni classe di servizio è stata assegnata a uno specifico livello per ridurre l’interdipendenza tra componenti, mantenendo una chiara separazione tra le funzioni. Tuttavia, questa organizzazione ha richiesto un'attenta analisi per posizionare correttamente le varie funzionalità all'interno dei livelli più appropriati.


**Soluzione**   
L'architettura a strati utilizzata nel nostro progetto si compone dei seguenti livelli principali:

1. Livello di Accesso ai Dati (Data Layer)   
Questo strato è responsabile della gestione dell'interazione con il database e della persistenza dei dati. Comprende tutte le operazioni di lettura, scrittura, aggiornamento ed eliminazione dei dati relativi agli utenti (giocatori e gestori), ai centri, ai campi e alle prenotazioni.  
Esempi di responsabilità:
- Registrazione dei dati degli utenti e verifica dell'univocità di email e username.
- Archiviazione delle prenotazioni con informazioni su data, ora e campo selezionato.
- Memorizzazione e recupero dei dettagli di pagamento.

2. Livello di Logica Applicativa (Business Logic Layer)   
Questo livello gestisce la logica centrale del sistema. Qui vengono elaborate le regole per la gestione delle prenotazioni, i controlli sulla disponibilità dei campi e la gestione dei pagamenti.  
Esempi di responsabilità:
- Validazione della disponibilità dei campi in base a data e ora.
- Calcolo di eventuali rimborsi o costi aggiuntivi in caso di modifiche alle prenotazioni.
- Implementazione delle regole che limitano la modifica o l'eliminazione delle prenotazioni entro 24 ore dall'inizio.

3. Livello di Presentazione (Presentation Layer)   
Questo livello è responsabile dell'interazione con l'utente, fornendo un'interfaccia chiara e intuitiva sia per i giocatori sia per i gestori.  
Esempi di responsabilità:
- Visualizzazione delle prenotazioni ordinate per data e orario.
- Form per la registrazione degli utenti, suddivisi tra giocatori e gestori.
- Feedback immediato sulla disponibilità dei campi selezionati.


**Comunicazione tra gli Strati**   
L'interazione tra i livelli avviene attraverso chiamate di procedure, con visibilità limitata agli strati immediatamente successivi. Questo approccio riduce le dipendenze tra componenti e migliora l'isolamento dei livelli, facilitando il testing e la manutenibilità. Ad esempio:
- Il livello di presentazione invia richieste al livello di logica applicativa per verificare la disponibilità dei campi o elaborare i pagamenti.
- Il livello di logica applicativa utilizza il livello di accesso ai dati per leggere e scrivere informazioni nel database.


**Struttura di Controllo**   
Il sistema utilizza un singolo thread di controllo per orchestrare il flusso delle operazioni. Questo semplifica la gestione dei processi e garantisce che ogni richiesta venga elaborata in modo sequenziale e consistente.


**Varianti dello Stile a Strati**   
Nel nostro progetto, lo stile a strati è stato adattato in modo tale che ogni livello funzioni come una sorta di "macchina virtuale", offrendo un set di istruzioni ai livelli superiori. Ad esempio:
- Il livello di logica applicativa fornisce un'interfaccia astratta al livello di presentazione, che può concentrarsi esclusivamente sull'interazione con l'utente senza preoccuparsi delle complessità sottostanti.
- Allo stesso modo, il livello di accesso ai dati si occupa dei dettagli tecnici relativi alla persistenza, nascondendo queste complessità agli strati superiori.


**Vantaggi dell'Architettura a Strati nel Progetto**   
1. **Manutenibilità**: ogni livello è indipendente dagli altri, il che semplifica l'aggiornamento e la correzione dei singoli componenti.
2. **Modularità**: la separazione delle responsabilità rende più semplice aggiungere nuove funzionalità o modificarne di esistenti.
3. **Riutilizzabilità**: le componenti di ciascun livello possono essere riutilizzate in altri progetti o contesti con requisiti simili.
4. **Testabilità**: ogni livello può essere testato in modo indipendente, migliorando la qualità complessiva del sistema.


L'architettura a strati ha rappresentato una scelta strategica per il nostro progetto, consentendo di gestire la complessità del sistema in modo organizzato e robusto.   

#### 3.1.2 Stili Architetturali   
**Vista logica**    
Questa viewpoint descrive i principali elementi di design e le loro interazioni. In particolare utilizziamo un diagramma delle classi in UML, molto utile per dare una prima visione generale dello scheletro dell'architettura.          
All'interno del diagramma delle classi è presente la classe "_Utente_", i cui attributi sono: "_ID_" (tipo integer), "_Nome_" (string), "_Cognome_" (string), "_DataNascita_" (EDate), "_Età_" (integer), "_Username_" (string) e "_Password_" (string). Le operazioni appartenenti alla classe sono: "_registrazione(tutti gli attributi)_" e "_login(Username, Password)_", entrambi pubblici. Questa classe generalizza la classe "_Giocatore_" e "_Gestore_". Partendo dalla prima, gli attributi (oltre a quelli ereditati) sono "_Certificazione_" (string) e "_Competenze_" (string). Per la seconda invece l'unico attributo aggiuntivo è "_NomeSquadra_" (string). La classe del gestore ha un'associazione con molteplicità 1 a 1...* con la classe "_Centro Sportivo_", i cui attributi sono: "_ID_" (integer), "_Nome_" (string), "_Provincia_" (string) e "_Comune_" (string), in quanto il gestore è in grado di inserire centri sportivi in applicazioni rendendoli così disponibili ad eventuali prenotazioni. Procedendo in ordine, quest'ultima classe ha un'aggregazione con molteplicità 1 a 1..* con la classe "_Campo_" (sportivo), in quanto un centro sportivo contiene uno o più campi da gioco. I suoi attributi sono: "_ID_" (integer), "_tipologiaCampo_" (enumeration), "_costoOraNotturna_" (integer), "_costoOraDiurna_" (integer), "_lunghezza_" (integer), "_larghezza_" (integer) e "_coperto_" (boolean). La singola operazione presente è denominata "_libero ( in inizio: EDate, in fine: EDate)_", che permette di controllare se il campo sia occupato o meno. La classe di enumerazione per la definizione della tipologia del campo contiene: "_calcioA5_", "_calcioA7_", "_calcioA9_", "_calcioA11_", "_basket_", "_tennis_", "_padel_", e "_volley_". Infine, anche la classe del giocatore è legata tramite associazione con quella del campo, in quanto il giocatore deve essere in grado di visionare i diversi campi. Inoltre è presente una classe associativa "_Prenotazione_" che specifica che il giocatore può effettuare una o più prenotazioni ad uno o più campi da gioco. Gli attributi di quest'ultima sono "_ID_" (integer), "_oraInizio_" (EDate) e "_oraFine_" (EDate).        
<img width="570" alt="image" src="https://github.com/user-attachments/assets/511c31b9-dd85-4d6d-8dc9-db2ef30a3055" />       

**Vista implementativa**    
Questa vista si focalizza sull'organizzazione in moduli e pacchetti. Utilizziamo il diagramma UML dei package.             
Nel diagramma compare il pacchetto "_Utente_", che contiene due singoli pacchetti: "_Giocatore_" e "_Gestore_". Successivamente è presente il pacchetto "_GUI_", contenente tutte le interfacce grafiche dell'applicazione. In particolare vengono visualizzati all'interno tre pacchetti: "_Interfaccia Giocatore_", "_Interfaccia Gestore_" ed "_Interfaccia Per Pagamento_". Il pacchetto della GUI necessita (<<_needs_>>) del pacchetto "_JAVA_" per la sue esecuzione. Il pacchetto giocatore ha dipendenza con il pacchetto "_Interfaccia Giocatore_" (che comprende quindi tutte le interfacce relative al giocatore), che a sua volta a dipendenza con il pacchetto "_System_" (ovvero il responsabile per le operazioni di registrazioni, login, ed in generale l'interazione delle interfacce su cui agisce l'utente con il Database). System interagisce quindi con il pacchetto "_Database_" attraverso una <<_access_>>, in modo da accedere ai suoi contenuti evitando di importarlo. Con la stessa modalità il pacchetto gestore interagisce con il pacchetto "_Interfaccia Gestore_" (che comprende quindi tutte le interfacce relative al gestore), che a sua volta ha dipendenza con "_System_" che ha accesso al "_Database_". infine, il pacchetto "_Utente_" ha dipendenza con "_Interfaccia Per Pagamento_". Il pacchetto "_Pagamento_" necessita (<<_needs_>>) di quest'ultima. Inoltre il pacchetto "_Pagamento Online_" effettua una <<_merge_>> con il pacchetto "_Pagamento_", in quanto il suo contenuto può essere incluso nel pacchetto destinatario.      
<img width="550" alt="image" src="https://github.com/user-attachments/assets/c8a90c18-7931-4983-b2db-0a0c0161b7c6" />       

**Vista Processi**   
In un contesto locale, il sistema è descritto come una serie di processi interni eseguiti nell'ambiente dell'applicazione, tutti ospitati nello stesso dispositivo. Le comunicazioni tra i processi avvengono attraverso richiami diretti (metodi o funzioni) o tramite accesso diretto al database embedded.   

I processi principali sono responsabili di diverse attività dell'applicazione:   

Processo GUI (Interfaccia Utente):   
Gestisce tutte le interazioni con l'utente.   
Fornisce funzionalità per login, registrazione, prenotazioni e gestione dei dati dei centri sportivi.
Processo Logico (Backend Interno):
Esegue la logica applicativa, tra cui validazioni, calcoli e sincronizzazioni interne.
Comunica direttamente con il database embedded per leggere e scrivere dati.
Processo Database Embedded:
MySQL embedded gestisce la persistenza dei dati direttamente sul dispositivo.
Consente operazioni di lettura e scrittura attraverso query SQL invocate dal processo logico.
Questa architettura garantisce semplicità e prestazioni ottimali per un sistema monolitico locale, eliminando la necessità di componenti distribuiti o comunicazioni di rete.

Componenti   
Processo GUI:  

Implementa l'interfaccia utente.   
Scomposto in sottoprocessi per gestire specifiche funzionalità:   
- Login e Registrazione: Inserimento delle credenziali e creazione dell'account.  
- Gestione Prenotazioni: Selezione di centri sportivi, campi e verifica disponibilità.   
- Visualizzazione Dati: Mostra prenotazioni, elenco di centri e dettagli dei campi.  
Processo Logico:     
 
Contiene la logica applicativa e si occupa della comunicazione tra GUI e database.  
Esegue:   
- Validazione Input: Controlla i dati forniti dall'utente.   
- Calcolo e Gestione Dati: Aggiorna lo stato delle risorse (prenotazioni, centri, campi).  
- Sincronizzazione Dati Interna: Garantisce la consistenza dei dati nell'applicazione.   
Processo Database Embedded (MySQL):  
 
Memorizza e recupera tutti i dati richiesti dall'applicazione.  
Gestisce operazioni SQL (lettura, scrittura, aggiornamento, eliminazione).  
Include funzionalità di backup automatico e integrità dei dati.  
Connettori   
Richiami Diretti: La GUI comunica con il processo logico attraverso invocazioni di metodo.  
Query SQL Embedded: Il processo logico comunica con il database embedded per eseguire operazioni di lettura/scrittura.  
Sincronizzazione Interna: Le modifiche ai dati sono immediatamente sincronizzate grazie alla struttura monolitica.  

In questo progetto, il sistema utilizza questo stile per implementare funzionalità legate alla gestione delle prenotazioni, dei dati utente, e dell'interazione con i gestori dei centri sportivi. Questa organizzazione consente una chiara separazione delle responsabilità e supporta la scalabilità del sistema, oltre a facilitare la manutenzione.   

### 3.2 Descrizione design    
* Diagramma dei casi d'uso    
Nel diagramma dei casi d’uso ci sono due tipologie di utenti: giocatori e gestori; tutti gli utenti possono effettuare la registrazione ed il login, mentre la prenotazione può essere effettuata (previo login) solo dai giocatori. I gestori, quando inseriscono un centro sportivo possono anche inserire un campo da gioco (sempre previo login). Visto che il sistema di pagamento non è integrato nel software (i giocatori pagano direttamente al centro sportivo in contanti o tramite pagamento elettronico) non è previsto un caso d’uso di pagamento.
L’annullamento di una prenotazione può avvenire entro massimo 24 ore dall’ora prenotata.     
<img width="466" alt="image" src="https://github.com/user-attachments/assets/948a5e91-644c-4804-811e-ee53072ecea4" />      

* Diagramma macchina a stati sul funzionamento della prenotazione  
Il primo stato effettivo dopo l'inizio è "Inizializzazione" in cui attende un'evento di prenotazione, una volta avviata l'evento cambia lo stato da "inizializzazione" a "creazione" che chiede l'inserimento di tutte le informazioni necessarie, quali nome del campo, data e ora. Se l'utente avrà inserito tutte le informazioni richieste la prenotazione andrà a "InAttesaDiConferma" in cui il software controlla la disponibilità del campo alle rispettive richieste dell'utente, se esso risulta occupato lo stato della prenotazione tornerà su "Creazione" in cui verrà richiesto nuovamente di inserire una nuova data e ora o un nuovo campo. Se, invece, il Software rileva che il campo è libero lo stato della prenotazione diventa "Pagamento" in cui si richiede all'utente di effettuare il pagamento, se viene rifiutato il metodo di pagamento all'utente restano ancora due tentativi al termine dei quali la prenotazione va in "Cancellazione" e viene annullata. La stessa sorte spetta all'utente che dopo 30s non ha ancora effettuato nessun pagamento. Se invece il pagamento va a buon fine lo stato della prenotazione va in "Confermata", ora l'utente ha la possibilità di modificare la prenotazione e quindi si sposterà nello stato "InModifica", il quale se rileverà cambiamenti nella Prenotazione si sposterà in "InAttesaDiConferma". Qualora l'utente decida infine di non cambiare la prenotazione lo stato ritornerà su "Confermata". Se l'utente, una volta confermata la prenotazione, decidesse di cancellarla dovrebbe andare nello stato "InModifica" e comunicare la cancellazione che può avvenire fino a massimo ventiquattro ore prima dell'orario della prenotazione. All'orario di conclusione della prenotazione lo stato della prenotazione va in "Completata".        
<img width="465" alt="image" src="https://github.com/user-attachments/assets/b3870613-5a0c-4924-a2ed-7c7a2105db99" />
<img width="433" alt="image" src="https://github.com/user-attachments/assets/e2f1642e-e938-4335-b366-833d8de56f00" />      

diagrammi UML e descrizione testuale di essi.
* Diagramma di sequenza  
Nel diagramma di sequenza i partner di interazione (linee di vita) sono "_Giocatore_", "_Gestore_", "_Campo_", "_Centro_ _Sportivo_", "_System_", "_Database_".
Il primo evento è il Log in del "Gestore", effettuato tramite un _loop_ (che deve essere eseguito almeno una volta) dove si richiede lo username e la password. Nel caso di inserimento errato dei due dati, è possibile il loro reinserimento per un massimo di tre volte. Terminati i tentativi disponibili, comparirà un messaggio di errore (presente nel _break_ ). Se invece l'inserimento avviene correttamente, il log in viene correttamente effettuato. Successivamente, nel frammento _strict_ (in modo che gli eventi non possano essere interrotti), il gestore deve selezionare il " _Centro_ _Sportivo_ " da inserire e rendere quindi disponibile per le prenotazioni. Nella _neg_ si ricorda al gestore di non inserire all'interno del sistema un "_Centro_ _Sportivo_" già presente. Il gestore può poi inserire opzionalmente anche un "Campo" all'interno del frammento _opt_.
L'evento successivo è il log in del "Giocatore", che avviene nella stessa modalità del log in del gestore. Successivamente il giocatore può decidere se  prenotare un campo. A quel punto avviene una verifica per controllare se il campo sia libero. In caso contrario, verrà comunicato al giocatore che non è possibile la prenotazione. Se invece il campo è libero, al giocatore è concessa la possibilità di pagare direttamente online (_opt_). Il pagamento può essere rifiutato massimo 3 volte, al termine delle quali comparirà un messaggio di errore e dovrà riprovare. Se il pagamento è stato effettuato correttamente, il campo viene prenotato. Nel caso in cui rifiuti la possibilità di pagare online, potrà pagare direttamente in struttura.       
<img width="482" alt="image" src="https://github.com/user-attachments/assets/6d4e969a-1b0a-4cc8-89cd-927e63d08723" />       
<img width="483" alt="image" src="https://github.com/user-attachments/assets/9c3d0b11-7c19-4f48-863e-88b223aa83f4" />        
<img width="483" alt="image" src="https://github.com/user-attachments/assets/3efe5fe6-b34d-4636-927c-87f72a9c9d4a" />       
<img width="484" alt="image" src="https://github.com/user-attachments/assets/16e9a0bb-2357-403d-b76c-d7618d9abc09" />       

* Diagramma delle attività     
Il diagramma delle attività inizia con un nodo di parallelizzazione che divide il percorso in due sotto-percorsi. Analizzando il primo, porta all'attività "_Effettuare Registrazione_", seguita da un nodo decisionale che permette il "_Salvataggio dei dati nel Database_" in caso la risposta sia "_SI_", legato infine ad un nodo finale per terminare tutti i flussi dell'attività. Se al contrario la risposta è "_NO_", si raggiunge un nodo finale del flusso che termina il percorso d'esecuzione dell'attività. È inoltre presente un'eccezione che si attiva nel caso di "_Errore nel Salvataggio dei dati_" nel Database, che comporta la comparsa a schermo di un "_Messaggio di Errore_". Il secondo percorso del nodo di parallelizzazione giunge all'attività "_Effettuare Login_". Quest'ultima è seguita da un nodo decisionale: se la risposta è "_NO_" è presente un nodo finale del flusso che termina il percorso dell'attività. Se invece la risposta è "_SI_", si giunge all'attività "_Controllo Dati nel Database_" (ovvero controllare se i dati inseriti nel login corrispondono a quelli già memorizzati nel Database). Procedendo per questo percorso, nonché il principale del diagramma, si trova ancora un nodo decisionale: Se i dati inseriti (nel login) non sono corretti ("_Dati Non Corretti_"), il percorso termina con un nodo finale dell'attività. Altrimenti ("_Dati Corretti_") si passa all'attività "_Controllo Tipologia Utente_", ovvero il controllo che viene effettuato per comprendere se l'utente sia un giocatore o un gestore (grazie alle informazioni nel Database), in modo da poter aprire a schermo le corrette rispettive schermate. A questo punto è presente la seconda eccezione del diagramma, che si attiva nel caso in cui ci sia un "_Errore nel rintracciamento del tipo dell'utente_", e che comporta la comparsa a schermo di un messaggio di errore. Procedendo col percorso è presente un nodo di parallelizzazione per la distinzione tra le attività del gestore e del giocatore. Se l'utente è un gestore, si entra nella prima partizione ("_Gestore_") che comprende tutte le attività ed i nodi corrispondenti. A questo punto il gestore può effettuare 3 scelte (tramite dei nodi di parallelizzazione) che corrispondo a 3 attività: "_Inserire Centro Sportivo_", "_Modificare Centro Sportivo_", e "_Controllare Prenotazioni_". Se l'utente vuole inserire un nuovo centro sportivo in applicazione, può anche inserire uno o più campi sportivi (ovvero l'attività "_Inserire Campo (singolo)_" ). Se invece vuole modificare un centro sportivo, tramite un nodo di parallelizzazione ed un seguente nodo decisionale può anche "_Modificare (un) Campo_", in caso la risposta sia "_SI_". Altrimenti (alla risposta "_NO_") termina il flusso con un nodo finale. Con la stessa identica modalità, il gestore può anche scegliere di "_Eliminare un campo_". Infine, l'utente può effettuare l'ultima attività disponibile, ovvero quella di "_Controllare le Prenotazioni_". In conclusione sono presenti i corrispondenti nodi di sincronizzazione che permettono l'unione dei sotto-percorsi, terminando in un nodo finale dell'attività. Nel caso in cui l'utente sia invece un giocatore, si passa alla relativa partizione ("_Giocatore_") che comprende due attività iniziali: "_Inserire Prenotazione_" e "_Controllare Prenotazioni Effettuate_". Attraversando il primo percorso si giunge ad un nodo decisionale per l'effettuazione del pagamento. Se la risposta è "_NO_", termina il percorso. Se la risposta è "_SI_", si passa all'attività "_Mostra messaggio di conferma nel pagamento_". Infine sono presenti i corrispettivi nodi di sincronizzazione per l'unione dei sotto-percorsi, che culminano in un nodo finale dell'attività, che termina il percorso finale. Sono inoltre presenti due eccezioni: una sull'attività "_Inserire Prenotazione_", che si attiva se c'è stato un "_Errore nell'inserimento dei dati della prenotazione_", e che porta alla comparsa a schermo di un messaggio di errore. L'altra che fà rifermento all'attività "_Mostra messaggio di conferma del pagamento_", si attiva ad un "_Errore nel Pagamento_" e comporta l'annullamento della transazione e la comparsa di un messaggio di errore.   
* Diagramma di comunicazione:    
Il primo oggetto che compare nel diagramma è "_Utente_" che comunica con l'oggetto "_Interfaccia Iniziale_" scambiando il messaggio "_Registrazione()/Login()_" ). Il secondo messaggio (l'effettiva "_Registrazione()/Login()_" ) viene scambiato tra l'oggetto interfaccia iniziale e l'oggetto "_Database_". Quest'ultimo ritorna il messaggio "_CheckUtente()_" (per il controllo dei dati inseriti rispetto a quelli presenti nel Database). Se la funzione CheckUtente ha valore "Giocatore", l'interfaccia iniziale comunica con l'oggetto "Interfaccia Giocatore". Altrimenti se la funzione ha valore "_Gestore_", comunica con l'oggetto "_Interfaccia Gestore_". Analizzando a partire da quest'ultimo oggetto, svolge diverse comunicazioni: con l'oggetto Database per "_InserireCentro()_", "_InserireCampo()_"; con l'oggetto "_Interfaccia Modifica_" (del centro), che si "_ApreAlClick()_". Quest'ultimo comunica a sua volta con il Database per l'effettiva "_Modifica Centro()_", "_Modifica Campo()_", "_EliminaCentro()_", "_EliminaCampo()_". Oppure l'interfaccia del gestore può comunicare con l'oggetto "_Interfaccia Prenotazioni_", che si "_ApreAlClick()_", che a sua volta si mette in contatto con il Database per il "_ControlloPrenotazioni()_". Analizzando invece le operazioni relative all'interfaccia del Giocatore, può comunicare con: l'oggetto "_Interfaccia Prenotazioni_", che a sua volta dialoga con il Database per "_InserirePrenotazione()_" e "_MostraRiepilogo()_" (prenotazione). Oppure può comunicare con l'oggetto "_Interfaccia Controll Prenotazioni_" per "_VediPrenotazioni()_".        
<img width="580" alt="image" src="https://github.com/user-attachments/assets/f1fb2f61-4291-4dbd-8c34-bfb0b61dc10d" />       

* Diagramma delle componenti:      
Nel diagramma è presente un componente principale "_WebSite_", che svolge da contenitore per i restanti, affiancato da tre interfacce fornite e due richieste. Quelle fornite sono: "_Utente_" che generalizza "_Giocatore_" e "_Gestore_". È presente un connettore tra l'utente e la porta (del componente "_WebSite_"), in seguito dalla porta al componente della registrazione. Successivamente tramite dipendenza uso-utilizzo (<<_use_>>) viene legato al "_Database_" (in quanto la registrazione per essere effettuata richiede i servizi del Database), ovvero una delle due interfacce richieste (in quanto al Database vengono richieste informazioni affinché si svolgano le determinate funzioni). L'utente è inoltre collegato al componente "_Login_" (sempre tramite porte). Come per la registrazione, anche il login è legato al Database con dipendenza uso-utilizzo. Il componente Login è inoltre collegato tramite connettore a due ulteriori componenti: "`Interfaccia Gestore`" e "_Interfaccia Giocatore_". Il primo è a sua volta legato (sempre tramite connettore tra porte) a tre componenti, ovvero: "_Interfaccia Inserisci Centro_", "_Interfaccia Modifica Centro_", e "_Interfaccia Controlla Prenotazioni_". Queste tre sono infine collegate a "_Database_" tramite dipendenza uso-utilizzo (in quanto per portare a termine le proprie funzioni necessitano della modifica del Database). Passando invece all'interfaccia del giocatore, come la precedente, è collegata tramite connettore tra porte a tre componenti: "_Interfaccia Inserisci Prenotazione_", "_Interfaccia Vedi Prenotazioni_" e "_Interfaccia Pagamento_". Le prime due sono collegate all'interfaccia richiesta "_Database_" tramite dipendenza uso-utilizzo (<<_use_>>) per lo stesso motivo precedente. L'interfaccia per il pagamento è invece collegata tramite connettore all'interfaccia richiesta "_Pagamento_" (in quanto l'interfaccia di pagamento per svolgerlo effettivamente necessita delle funzionalità offerte dal "_Pagamento_", ad es. metodi di pagamento, ecc.).       
<img width="630" alt="image" src="https://github.com/user-attachments/assets/ed4aaacc-5bb1-4eef-9abf-818197965c5c" />        

    
   
### 3.3 Design pattern  
* Abstraction - Occurrence Pattern:     
Il team ha deciso di creare questa tipologia di pattern a causa della stretta relazione presente tra la classe "_Centro Sportivo_" e la classe "_Campo_". Un centro infatti può essere costituito da uno o più campi da gioco. Quindi i diversi campi appartenenti allo stesso centro sportivo hanno un'informazione comune (l'Id del centro stesso) e si differenziano per altrettante rilevanti, ovvero: il loro identificativo (diverso per ogni campo), la tipologia del campo, il costo per l'ora notturna e diurna, le misure (lunghezza e larghezza), e se è coperto o meno. Di conseguenza un abstraction - occurence pattern risultava la modalità migliore per rappresentare questa struttura, in modo che non si andassero a perdere o duplicare le informazioni relative ad ogni singolo campo. Di seguito la rappresentazione del pattern:      

<img width="450" alt="image" src="https://github.com/user-attachments/assets/cdbc25eb-be17-4d83-8bf0-544fc7c64ab2" />      

* Delegation Pattern:     
Il team ha deciso di creare un Delegation Pattern in quanto durante la creazione della classe "_Sessione_" risultava necessario l'utilizzo del metodo "_login()_". Quest'ultimo però era già presente all'interno della classe "_Login_", di conseguenza per evitare di sprecare tempo e risorse, il team ha deciso di riutilizzare il metodo. Di seguito il Delegation Pattern in questione:     

<img width="508" alt="image" src="https://github.com/user-attachments/assets/46e5f2e1-77f2-4edb-8534-b9679b213cfc" />    
       

### 3.4 Misurazioni e Analisi del codice
* Metodo di Halstead:     
Come esempio il team ha deciso di utilizzare una porzione di codice appartenente al componente "Login". In particolare permette la creazione del bottone di login (con le diverse specifiche), implementare l'azione associate al pulsante e mostrare un messaggio di successo o insucesso. Appartiene al metodo:      
<img width="350" alt="image" src="https://github.com/user-attachments/assets/487c0a9c-bacc-4608-ab0f-d3dadb4f04de" />         

Il codice è:         
<img width="625" alt="image" src="https://github.com/user-attachments/assets/95e291a2-a36b-427b-8ec4-62374c114673" />        

Conteggio del numero di operatori ed operandi:        
<img width="649" alt="image" src="https://github.com/user-attachments/assets/4e95e6de-1c5b-4149-8073-275c38e7bdaa" />        
Risultati:        
1) <img width="631" alt="image" src="https://github.com/user-attachments/assets/fd963106-440d-4edc-aea5-6f62be3b8c24" />      
2) <img width="641" alt="image" src="https://github.com/user-attachments/assets/15641aed-eedb-458a-a73a-3f51e9271ba7" />      

* Metodo di McCabe:      
Grafico del flusso di controllo relativo al codice precedente (sezione del componente Login):        
1) <img width="385" alt="Imm1" src="https://github.com/user-attachments/assets/dd39bbfa-26de-4490-b660-4b002bed07e4" />     
2) <img width="385" alt="Imm2" src="https://github.com/user-attachments/assets/71b44ea2-5053-4244-98aa-bd294360e056" />      
3) <img width="388" alt="Imm3" src="https://github.com/user-attachments/assets/cc735851-168a-4737-b890-fa1dbd5fcd12" />       

I numeri all'interno dei nodi non sono continui in quanto nel codice sono presenti delle righe vuote/commenti.     
La complessità ciclomatica è pari a: CV = e - n + p + 1 = 28 - 23 + 1 = 6.      

  

   
### 3.5 Spiegazione metodi   
Spiegazione dei metodi:
Metodi per GUI:
###  Classe **BackgroundPanel** 
*  Costruttore di BackgroundPanel:    
1. Come prima operazione, viene impostato il tema "_FlatLaf_", che permette di ottenere un'interfaccia semplice, chiara ed elegante. I temi utilizzati in questo progetto sono (_FlatLaf_) _Light_ e (_FlatLaf_) _Dark_.    
2. Per la gestione delle varie viste viene creato un `Card Layout`, attraverso il quale si possono mostrare i pannelli desiderati al momento opportuno.  
3. Vengono poi creati i pannelli per la gestione delle viste, in particolare: _homePanel, mainPanel, loginPanel, playerRegisterPanel, managerRegisterPanel_. Si aggiungono quindi i pannelli al `Card Layout`. La vista principale viene direttamente mostrata.    
4. Viene impostato il layout del pannello come `Border Layout`.         

***

*  Metodo createHomePanel:   
Metodo privato annidato con metodo paintComponent.     
1. Viene inizialmente disegnata l'immagine sfocata di sfondo che comparirà all'apertura dell'applicazione. 
2. Si procede col disegno della scritta "MATCHPOINT" in alto, centrata, con contorno nero; alla scritta viene applicato il font "_SanSerif_" applicato a grassetto, con dimensione 100 pixel. Vengono poi definite le misure, il colore del font e la bordatura nera della scritta. 
Viene resa l'ombra della scritta più visibile e sfumati leggermente i colori.    
4. Successivamente viene implementata la scritta lampeggiante "_Clicca ovunque per continuare_" (impostata in maiuscolo) che suggerisce all'utente di interagire con un qualsiasi punto del pannello per accedere all'applicazione. Il font è "Montserrat", applicato in grassetto, con colore nero.     
Si imposta quindi il timer di lampeggiamento della scritta a 800ms visibile e 200ms non visibile.     
5. Viene caricata l'immagine sfocata e impostata come sfondo della finestra.                       
6. Si aggiunge il _mouseListener_ per il click del mouse da parte dell'utente che permette il passaggio alla vista principale.        
   
***

* Metodo createMainPanel:     
Metodo privato annidato con metodo paintComponent:    
1. Viene quindi disegnata l'immagine di sfondo (nitida) e visualizzato il titolo del programma (avente le medesime caratteristiche della precedente vista).           
2. Si crea un pannello a griglia di tipo `GridBagLayout` per la gestione ottimale degli spazi.    
3. All'interno del metodo principale viene caricata l'immagine di sfondo.     
4. Si procede con l'implementazione dei 5 bottoni che determinano le azioni da eseguire nel programma. Viene inizialmente creato uno spazio vuoto, ottenuto grazie all'implementazione di un pannello invisibile (per distaccare il nome dell'applicazione dai pulsanti sottostanti).     
5.1: Andando in ordine, sulla prima riga del `GridBagLayout`, compaiono due bottoni, uno accanto all'altro: "_registerGiocatore_" e "_registerGestore_", che permettono la registrazione dei Giocatori e dei Gestori.      
5.2: Passando alla riga successiva, è presente il bottone di "_login_", che permette il login sia ai giocatori che ai gestori (riconosciuti in base alle loro credenziali collegate nel Database).     
5.3: Infine, nell'ultima riga, è presente il bottone "_Quit_", che permette all'utente di uscire dall'applicazione.       
Tutti i pulsanti sono implementati similmente (con variazioni di colore e dimensione); su tutti è implementato il cambio del colore al passaggio del cursore.     
	
***

*  Metodo showPanel:    
Metodo statico protetto.    
Permette di mostrare un pannello presente nel card layout dato il suo nome; è statico perché può essere invocato da classi esterne a BackgroundPanel.       

***

*   Metodo createFlatButton:    
Metodo statico pubblico.    
Permette un aggiornamento dei pulsanti per renderli compatibili con il tema "_FlatLaf_". È statico perché può essere invocato da classi esterne e BackgroundPanel.    
1. Vengono impostate le specifiche grafiche dei bottoni:     
1.1: Forma ad angoli arrotondati.  
1.2: Dimensione personalizzata.       
1.3: Colore di sfondo.     
1.4: Colore e font del testo.     
1.5:  Cambiamento di colore al passaggio del mouse.     

***

### Classe **HomePage**      
* Metodo main:    
Metodo pubblico statico annodato con metodo "run".    
Permette l'avvio dell'interfaccia utente.     

***

* Costruttore HomePage:    
Richiama metodo "initialize" per la generazione della vista principale.     

***

* Metodo initialize:    
Metodo pubblico.    
Permette il caricamento dell'icona e il centramento della finestra a schermo.    
1. Viene verificata e caricata l'icona dell'applicazione.    
2. Genera il BackgroundPanel.    

***

* Metodo createLoginPanel:    
Metodo privato.    
Permette la creazione del pannello di login.    

***

* Metodo createRegisterPanel:    
Metodo privato.     
1. Permette la creazione del pannello di registrazione. ????    

***    

### Classe **Register**     
* Metodo createRegisterPanel:     
Metodo protetto statico annidato con metodo paintComponent.    
Permette di generare un pannello per la registrazione dell'utente, con varie differenze se quest'ultimo ha il "ruolo" di Gestore o Giocatore.   
| Nel caso del Gestore: |                  
1. Viene impostato lo sfondo e il `GridBagLayout`. Viene aggiunto il titolo "_Registrazione Gestore_" con specifiche di font, dimensione, colore. Viene connessione il Database.        
2. Viene implementata una `map` per gestire e visualizzare le etichette ed i campi di input:           
2.1: Sulla colonna di sinistra vengono generate le etichette, in ordine dall'alto al basso: "_Nome_", "_Cognome_", "_DataNascita_", "_Email_", "_Username_", "_Password_", "_Certificazione_", "_Competenze_" (con font: "Montserrat", applicato in grassetto, con dimensione pari a 24 pixel).     
2.2: Sulla colonna di destra vengono generati i campi di input (`JComponent InputField`) che dovranno essere riempiti dal Gestore con le rispettive informazioni. In particolare il campo "_Password_" è un `JPasswordField`, mentre "_DataNascita_" è visualizzato come un calendario (all'interno del campo di testo compare: "_Seleziona da calendario_").           
| Nel caso del Giocatore: |   
1. Viene impostato lo sfondo e il `GridBagLayout`. Viene aggiunto il titolo "_Registrazione Giocatore_" con specifiche di font, dimensione, colore. Avviene una connessione con il Database.             
2. Viene implementata una mappa per gestire e visualizzare le etichette ed i campi di input:          
2.1: Sulla colonna di sinistra vengono generate le etichette, in ordine dall'alto al basso: "_Nome_", "_Cognome_", "_DataNascita_", "_Email_", "_Username_", "_Password_", "_NomeSquadra_" (con font: "Montserrat", applicato in grassetto, con dimensione pari a 24 pixel).    
2.2: Sulla colonna di destra vengono generati i campi di input (`JComponent InputField`) che dovranno essere riempiti dal Giocatore con le rispettive informazioni. In particolare "_Password_" è un `JPasswordField`, mentre "_DataNascita_" è visualizzato come un calendario (all'interno del campo di testo compare: "_Seleziona da calendario_").    
3. Successivamente, alla penultima riga del `GridBagLayout` viene aggiunto il pulsante "_Register_" (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font), che permette la lettura ed il salvataggio dei dati inseriti dall'utente all'interno del Database, consentendogli così di accedere alle funzionalità dell'applicazione. Per gli accessi futuri all'utente sarà chiaramente necessario effettuare solo il login. Inoltre:      
3.1: Vengono controllati i campi di input affinche non ce ne siano di vuoti (o erroneamente compilati). In caso di errore viene visualizzato il messaggio: "_Tutti i campi devono essere compilati!_".          
3.2: Viene controllato se lo "_Username_" appena inserito sia già presente nel Database, in caso affermativo viene visualizzato il messaggio: "_Lo username 'Username' è già in uso!_".        
4. Se la registrazion è andata a buon fine, comparirà a schermo il messaggio: "_Registrazione completata per il Gestore!_" oppure "_Registrazione completata per il Giocatore!_". Altrimenti verrà visualizzato: "_Errore durante la registrazione_".     
5. Infine, all'ultima riga viene aggiunto il bottone "_Back_", che permette all'utente di tornare alla schermata principale dell'applicazione (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

* Metodo createBackButton:     
Metodo protetto statico.        
Permette la creazione del bottone "_Back_" grazie a: createFlatButton. Vengono impostate specifiche di colore, dimensione, interazioni con il mouse.    
1. Una volta che l'utente ci interagisce, svuota i campi del login e apre la schermata principale dell'applicazione.    

***

* Metodo DateLabelFormatter:    
Metodo pubblico statico.      
1. Permette la formattazione dell'oggeto "_DataNascita_", dal formato: _yyyy-mm-dd_ (year-month-day) al formato: _dd-mm-yyyy_ (day-month-year).     

***

### Classe **Login**    
* Metodo createLoginPanel:    
Metodo protetto statico annidato con il metodo paintComponent.          
Questa metodo permette la generazione di un pannello di login per l'utente, dove quest'ultimo dovrà inserire username e password per accedere alle altre sezioni personali dell'applicazione.       
1. Viene impostato il `GridBagLayout` ed il titolo "_Login_" (con specifiche di font, dimensione e colore). Procedendo in ordine:      
2.1: Compaiono a schermo due etichette, dall'alto verso il basso: "_Username_", "_Password_".     
2.2: Vengono implementati i corrispettivi campi di testo da riempire con le informazioni dell'utente (`JTextFiled` per "_Username_" e `JPasswordField` per "_Password_").     
3. Alla penultima riga del `GridBagLayout` compare il pulsante "_Login_" (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font) che permette il login all'interno dell'applicazione. Una volta che l'utente interagisce con il bottone, vengono controllati i campi affinché non siano vuoti, e viene richiamato il metodo che, accedendo al Database, controlla la corrispondenza dei dati inseriti con quelli registrati precedentemente.     
4. Se il login è effettuato correttamente, apparirà a schermo: "_Login effettuato con successo!_" e verrà mostrato di conseguenza il corrispettivo pannello a secondo che il ruolo dell'utente sia Gestore o Giocatore (il ruolo dell'utente viene ottenuto tramite il database). Al contrario, apparirà il messaggio di errore: "_Username o Password errati!_" e l'utente potrà inserire nuovamente i dati.    
5. Infine, all'ultima riga è presente il bottone "_Back_", che permette all'utente di tornare alla schermata principale dell'applicazione (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

* Metodo CheckEmptyFields:     
Metodo privato statico.         
1. Ottiene i campi del login e controlla se sono vuoti. In caso affermativo mostra:    
1.1: "_Il campo 'Username' non può essere vuoto!_".     
1.2: "_Il campo 'Password' non può essere vuoto!_".     

***

* Metodo resetFields:     
Metodo pubblico statico.     
Permette di svuotare i campi di login e/o password (a meno che non siano già vuoti).     

***

* Metodo CreateBackButton:     
Metodo protetto statico.        
1. Permette la creazione del bottone "_Back_" grazie al metodo "createFlatButton". Vengono impostate specifiche di colore, dimensione, interazioni con il mouse.    
2. Una volta che l'utente ci interagisce, svuota i campi del login e apre la schermata principale dell'applicazione.     

***

* Costruttore Login:     
1. Esegue il login.            
 
***

* Metodo ValidateCredentials:     
Metodo privato statico.    
Permette l'accesso al Database controllando che i campi inseriti dall'utente all'interno del pannello di login corrispondano a quelli già presenti (nel Database). In particolare: 
1.1: Si connette al Database utilizzando l'url.    
1.2: Con una query cerca se esistono i dati inseriti dall'utente. Ritorna _true_ se esiste almeno un risultato. Ritorna _false _se le credenziali non sono valide o c'è stato un errore di connessione con il Database.    

***

    
###  Classe **CreateGestorePanel**      
* Costruttore di CreateGestorePanel:     
Permette la creazione di un pannello per l'interazione da parte del Gestore con l'applicazione.      
1. Per prima cosa viene caricata l'immagine di sfondo sul pannello e viene impostato il `GridBagLayout` con i relativi vincoli di spazio e margini.     
2. Successivamente vengono implementati i 4 pulsanti che determinano le azioni possibili da svolgere nel programma:        
2.1: Andando in ordine, sulla prima riga del `GridBagLayout`, compare il bottone "_Inserisci Centro_", che permette al Gestore di inserire un nuovo centro sportivo sull'applicazione (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font).     
2.2: Passando alla riga successiva, è presente il bottone "_Modifica Centro_", che permette la modifica e/o la cancellazione di un determinato centro sportivo già inserito nell'applicazione (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font).     
2.3: Procedendo alla prossima riga è presente il bottone "_Vedi Prenotazioni_", che permette al Gestore di monitorare le prenotazioni ai campi sportivi che ha precedentemente inserito (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font).       
2.4: Infine, l'ultimo bottone presente è il "_Back_", che permette al Gestore di tornare alla schermata precedente di login (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

* Metodo caricaIcona:    
Metodo privato.     
Permette il ridimensionamento ad icona dell'immagine il cui percorso è stato passato come parametro.     
1. Ridimensiona l'immagine e la ritorna.    

***

*Metodo paintComponent:     
Metodo protected (l'accesso ai dati può avvenire solo dalle classi all'interno dello stesso pacchetto e dalle sottoclassi presenti nel pacchetto stesso). 
1. Permette di disegnare l'immagine di sfondo.      

***

###  Classe **CreateGiocatorePanel**
* Costruttore CreateGiocatorePanel:    
Permette la creazione di un pannello per l'interazione del Giocatore con l'applicazione.     
1. Viene inizialmente caricata l'immagine di sfondo sul pannello e viene impostato il `GridBagLayout` con i relativi vincoli di spazio e margini.     
2. Successivamente vengono implementati 3 pulsanti, andando in ordine:     
2.1: Sulla prima riga del `GridBagLayout` è presente il pulsante "_Prenota_" che permette al Giocatore di prenotare uno o più campi tra quelli disponibili (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font).     
2.2: Successivamente si trova il pulsante "_Vedi Prenotazioni_", che consente al Giocatore di controllare e monitorare la sue prenotazioni ai campi sportivi (creato tramite metodo "createFlatButton", con specifiche di colore, dimensione, font).          
2.3: Infine, sull'ultima riga si trova il pulsante "_Back_" che permette al Giocatore di tornare alla schermata di login (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

*Metodo paintComponent:     
Metodo protected (l'accesso ai dati può avvenire solo dalle classi all'interno dello stesso pacchetto e dalle sottoclassi presenti nel pacchetto stesso).   
1. Permette di disegnare l'immagine di sfondo.      
  

***

### Classe **InserisciCentroPanel**:    
* Costruttore InserisciCentroPanel:    
Garantisce l'implementazione di un pannello per l'inserimento dei dati relativi di un centro sportivo e/o di un campo sportivo da parte del Gestore. 
1. Viene inizialmente caricata l'immagine di sfondo sul pannello e viene impostato il `GridBagLayout` con i relativi vincoli di spazio e margini. Viene poi caricato il titolo "_Inserisci Centro_" (con specifiche di font, dimensione, colore).    
2. Vengono caricati i dati del file CSV, ovvero le provincie ed i comuni, che vengono gestiti con una `map`.          
3. Successivamente il pannello si divide in due colonne:    
3.1: A sinistra sono presenti 3 etichette che indicano l'input che il Gestore dovrà inserire, dall'alto verso il basso: "_NomeCentro_", "_Provincia_", "_Comune_" (con specifiche di font, dimensione, colore).      
3.2: Sulla destra viene invece creato il rispettivo campo di testo (`JTextField`) per il nome del centro che verrà riempito dalle informazioni inserite dal gestore.     
3.3: Vengono creati due `JCombobox` (menù a tendina) per la selezione della provincia e di conseguenza dei comuni.     
4. Per salvare le informazioni inserite, cioè il centro sportivo nel suo insieme, il Gestore dovrà interagire con il pulsante "_Inserisci Centro_", situato alla penultima riga del `GridBagLayout`. All'interazione con quest'ultimo, verranno recuperati i dati inseriti dal Gestore e verranno inseriti nel Database. Inoltre è presente un controllo che verifica che tutti i campi siano stati compilati. In caso di inserimento corretto, apparirà a schermo: "_Centro inserito correttamente!_".     
5. Nel caso in cui il Gestore voglia inserire uno o più un campi sportivi, è presente il bottone "_Aggiungi Campo_". Una volta interagito con quest'ultimo, comparirà a schermo una finestra per l'aggiunta di un nuovo campo al centro sportivo in Database (ovvero l'aggiunta di tutte le informazioni relative ad un campo).            
6. I campi salvati verranno visualizzati all'interno di un'area sottostante al pulsante "_Aggiungi Campo_" (`JTextArea`+`JScrollPane`). Questo permettere la corretta visualizzazione dei campi (soprattutto se sono più di uno), lo scorrimento dei suoi contenuti tramite una barra di scorrimento e la loro eliminazione (specifiche varie del pannello di scorrimento e della barra di scorrimento sono poi definite).     
7. Infine, all'ultima riga del pannello, è presente il bottone "_Back_" che consente al Gestore di tornare alla schermata precedente (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

*Metodo paintComponent:     
Metodo protected (l'accesso ai dati può avvenire solo dalle classi all'interno dello stesso pacchetto e dalle sottoclassi presenti nel pacchetto stesso).   
1. Permette di disegnare l'immagine di sfondo.      
  

***

### Classe **ModificaCentroPanel**:     
* Costruttore ModificaCentroPanel:     
Permette al gestore di effettuare una sequenza di operazioni dopo aver selezionato un centro sportivo precedente inserito in applicazione, andando in ordine:     
1.1: Modificare i campi del centro sportivo.     
1.2: Aggiungere uno o più campi al centro sportivo.     
1.3: Eliminare il centro sportivo selezionato.     
1.4: Salvare le modifiche effettuato.     
1.5: Tornare alla schermata precedente.         
2. Viene caricata l'immagine di sfondo ed impostato il `GridBagLayout`. Avviene la lettura dei dati del file CSV (per le provincie ed i comuni).         
3. Viene inizializzato l'ID utente dalla sessione.      
4. Viene generato un nuovo pannello superiore con specifiche di colore e layout, contenente:      
4.1: un'etichetta "Seleziona Centro".     
4.2: Un `JComboBox` (menù a tendina), che permette al Gestore di selezionare il centro sportivo già inserito che vorrebbe successivamente modificare.      
5. Successivamente vengono visualizzati i dati relativi al centro sportivo selezionato:    
5.1: Vengono implementate 3 etichette (che corrispondono a quelle presenti nel pannello di inserimento del centro sportivo), in ordine: "_Nome_", "_Provincia_", "_Comune_".    
5.2: Viene impostato un campo di testo (`JTextField`) dove comparirà il "_Nome_" del centro sportivo.     
5.3: Vengono implementate due `JComboBox` dove verranno visualizzate la "_Provincia_" e il "_Comune_" del determinato centro sportivo selezionato.     
6. Vengono aggiunti 5 pulsanti al `GridBagLayout`, in ordine:     
6.1: Viene implementato il pulsante "_Modifica Campi_", che permette di modificare un campo sportivo appartenente al centro sportivo precedentemente selezionato.        
6.2: "_Aggiungi Campo_", per aggiungere un nuovo campo al centro sportivo precedentemente selezionato.         
6.3: "_Elimina Centro Selezionato_", per eliminare dal Database il centro selezionato.      
6.4: "_Salva Modifiche_", per salvare tutte le operazioni effettuate su questo pannello.     
6.5: "_Back_", per tornare alla schermata precedente (Pannello del Gestore).     

***

* Metodo CaricaCentriGestiti:    
Metodo privato.     
Permette il caricamento dei centri sportivi del determinato Gestore (ottenendoli dal Database).     
1. Controlla se l'utente è loggato.     
2.1: Se l'utente è loggato, ottiene i centri sportivi gestiti (precedentemente inseriti in applicazione) da quest'ultimo (e richiama il metodo per aggiornare i dati del centro).          
2.2: Se il gestore non è loggato e/o se non ha ancora inserito centri sportivi, viene mostrato un corrispettivo messaggio di errore.     

***

* Metodo AggiornaDettagliCentro:     
Metodo privato.    
Permette l'aggiornamento dei dati del centro sportivo selezionato dal gestore.    
1. Ottiene la seleziona effettuata nel menù a tendina.    
2. Mostra i dati del centro sportivo a schermo (con le funzioni: getNome(), getProvincia(), getComune() ).     

***

* Metodo modificaCampi:    
Metodo privato.  
1. Verifica se il centro ha dei campi già associati. In caso negativo, verrà visualizzato un messaggio: "_Nessun campo disponibile per il centro selezionato_".     
2. Altrimenti, verrà caricato il pannello per la modifica dei campi del centro sportivo selezionato.       

***

* Metodo eliminaCentro:     
Metodo privato.    
Permette l'eliminazione del centro sportivo selezionato dal Gestore.    
1. Ottiene il nome del centro sportivo dal menù a tendina, e chiede conferma all'utente se voglia procedere all'eliminazione del suddetto centro sportivo.     
2. In caso di risposta affermativa, elimina il centro (dal Database, e aggiorna quindi i `JComboBox`) e verrà visualizzato il messaggio "_Centro eliminato con successo_" (viene inoltre eseguito un controllo sulla selezione del centro nel `JComboBox`. Se l'utente non ha selezionato il centro e provasse a procedere con l'eliminazione, verrà visualizzato il messaggio di errore: "_Nessun centro selezionato_").       

***

* Metodo SalvaModifiche:     
Metodo privato.    
Permette il salvataggio delle modifiche effettuate su un determinato centro sportivo precedentemente selezionato, e/o il salvataggio dell'inserimento di un nuovo campo, modificando di conseguenza anche i dati all'interno del Database.     
1. Ottiene i nuovi dati inseriti dal Gestore.     
2. Memorizza le nuove informazioni nel Database, aggiungendo anche i nuovi campi (se inseriti).     
3. Infine:      
3.1: Se le modifiche saranno effettuate con successo, comparirà un messaggio di conferma: "_Modifiche salvate con successo!_" e/o "_Campo inserito con successo!_".         
3.2: Al contrario, verrà visualizzato a schermo: "_Errore nel salvataggio delle modifiche_".      

***

* Metodo caricaProvincieEComuni:     
Metodo privato.    
Permette il caricamento delle provincie e dei comuni all'interno dei due rispettivi `JComboBox`.    
1. Viene generata una `map` con delle stringhe ed una lista di stringhe. Viene letto il file dove sono presenti tutte le provincie e i comuni.        

***

* Metodo aggiornaComuni:     
Metodo privato.     
Permette il filtraggio e la visualizzazione dei comuni in base alla provincia del centro sportivo selezionato.    

***

### Classe **AggiungiCampoDialog**:      
* Costruttore AggiungiCampoDialog:     
Permette la creazione di una finestra per l'aggiunta di un campo (con tutte le relative informazioni) al centro sportivo selezionato precedentemente.     
1. Viene impostata la dimensione della finestra e viene impostato il `GridBagLayout`.      
2. Sulla colonna di sinistra sono presenti le diverse etichette, ordinatamente: "_Tipologia Campo_", "_Costo Ora Notturna_", "_Costo Ora Diurna_", "_Lunghezza_", "_Larghezza_".    
3. Sulla colonna di destra vengono implementati i relativi campi di testo che il gestore dovrà compilare. In particolare, per la "_Tipologia Campo_", viene implementata una `JComboBox` (menù a tendina) dal quale selezionare tra le diverse opzioni: "_CalcioA5_", "_CalcioA7_", "_CalcioA9_", "_CalcioA11_", "_Basket_", "_Tennis_", "_Padel_", "_Volley_", "_Golf_", "_Badminton_".    
4. Viene generato un pannello per l'opzione (campo) "_Coperto_"; in particolare:     
4.1: Viene generata l'etichetta: "_Coperto_".     
4.2: Viene implementato un `JToggleButton` (bottone a switch) con specifiche di dimensione, colore.     
5. Infine, sull'ultima riga del `GridBagLayout`, è presente il pulsante "_Salva_", che permette il salvataggio delle modifiche, e  di conseguenza l'aggiunta di un nuovo campo nel Database.   
6. È inoltre presente un bottone "_X_" nell'angolo in alto a destra per permettere al Gestore di uscire dalla finestra quando meglio preferisce.          

***

### Classe **ModificaCampoPanel**      
* Costruttore ModificaCampoPanel:     
Permette la modifica o l'eliminazione di un campo appartenente al centro sportivo selezionato nel pannello precedente.     
1. Viene caricata l'immagine di sfondo ed impostato il layout `GridBagLayout`.          
2. Viene generato un pannello superiore (con specifiche di dimensione e colore) contenente:     
2.1: Una etichetta "_Seleziona Campo:_".     
2.2: Una `JComboBox` (menù a tendina) dove vengono visualizzati i nomi dei campi relativi al centro sportivo selezionato precedentemente.    
3. Successivamente vengono visualizzati i dati del campo selezionato:           
3.1: Vengono implementate 5 etichette, in ordine: "_Tipologia_", "_Costo Ora Notturna_", "_Costo Ora Diurna_", "_Lunghezza_", "_Larghezza_".     
3.2: Vengono implementate 4 campi di testo (`JTextField`) dove vengono raffigurate le corrispondenti informazioni. Per "_Tipologia_", viene implementata invece un `JComboBox` con diverse possibilità di scelta, quali: "_CalcioA5_", "_CalcioA7_", "_CalcioA9_", "_CalcioA11_", "_Basket_", "_Tennis_", "_Padel_", "_Volley_", "_Golf_", "_Badminton_".     
4. Viene generato un pannello per l'opzione (campo) "_Coperto_"; in particolare:     
4.1: Viene generata l'etichetta: "_Coperto_".     
4.2: Viene implementato un `JToggleButton` (bottone a switch) con specifiche di dimensione, colore.        
5. Vengono poi generati 3 bottoni sulle ultime 3 righe del `GridBagLayout`, rispettivamente:     
5.1: "_Elimina Campo selezionato_", che permette l'eliminazione del campo selezionato nella `JComboBox`.    
5.2: "_Salva Modifiche_", che garantisce il salvataggio (nel Database) di tutte le modifiche effettuate nel pannello.     
5.3: "_Back_", che permette di tornare alla schermata precedente ("ModificaCentroPanel").     

***

* Metodo creaCampo:     
Metodo privato.     
Permette la creazione di un campo (utilizzando la classe OutlinedLabel per le specifiche grafiche).    

***

* Metodo caricaCampi:     
Metodo privato.     
Permette il caricamento dei campi relativi al centro sportivo selezionato.     
1. Recupera i campi associati dal Database (in base all'ID del centro sportivo che li contiene).     
2. Controlla se ci sono effettivamente dei campi associati. Altrimenti, viene visualizzato a schermo: "_Nessun campo trovato per il centro selezionato_".     

***

* Metodo aggiornaComboBox:     
Metodo privato.     
Permette l'effettiva aggiunta dei campi nel menù a tendina.    
1. Svuota la ComboBox.    
2. Aggiunge i campi alla `JComboBox`.     

***

* Metodo aggiornaDettagliCampo:    
Metodo privato.    
Permette l'effettivo aggiornamento dei dati relativi al campo (aggiorna anche lo switch per l'attributo "_Coperto_").     

***

* Metodo eliminaCampo:     
Metodo privato.     
Permette l'eliminazione del campo selezionato nel menù a tendina (dal Database, e quindi anche dallo stesso menù a tendina). Se l'eliminazione è andata a buon fine, comparirà a schermo: "_Campo eliminato correttamente!_", altrimenti: "_Errore nell'eliminazione del campo_".      

***

* Metodo salvaModificheCampo:     
Metodo privato.    
Permette il salvataggio (nel Database) delle modifiche eseguite ai dati relativi del campo selezionato. In caso di esecuzione positiva, apparirà a schermo: "_Modifiche salvate con successo_", altrimenti: "_Errore nel salvataggio delle modifiche_".     

***

### Classe **VediPrenotazioniGestorePanel** 
Classe nidificata con classe ModernScrollBarUI.         
* Costruttore VediPrenotazioniGestorePanel:    
Permette al Gestore di controllare le prenotazioni effettuate ai campi inseriti in applicazione.    
1. Viene caricata l'immagine di sfondo ed impostato il `GridBagLayout`.    
2. Viene generato un pannello superiore contenente:     
2.1: 2 etichette, ordinatamente: "_Seleziona Centro Sportivo:_" e "_Seleziona Campo:_", con specifiche di font e dimensione (precedute da due immagini esplicative ridotte ad icone).     
2.2: 2 menù a tendina (`JComboBox`) per la selezione del centro sportivo e/o del campo, affinché il Gestore possa controllare le prenotazioni relative.    
3. Successivamente viene implementata un'area per la visualizzazione delle prenotazioni (`JTextArea` + `JScollPane`), intitolata: "_Prenotazioni giorno per giorno_". Sono poi definite la specifiche di dimensione, colore, sfondo per quest'area del pannello.     
4. Infine, sull'ultima riga del `GridBagLayout` è presente il bottone "_Back_", che permette al Gestore di tornare alla schermata precedente (e vengono di conseguenza svuotate le selezioni svolte).      

***

* Metodo loadScaledIcon:    
Metodo privato.    
Permette il corretto caricamento e formattazione delle immagini ad icone poste prima dei due menù a tendina.       

* Classe annidata "ModernScrollBarUI":     
Permette la personalizzazione della sbarra di scorrimento presente nel `JScrollPane` (per la visualizzazione delle prenotazioni).    

***

* Metodo caricaCentriSportivi:     
Metodo privato.     
Permette il caricamento all'interno del `JComboBox` dei centri sportivi precedentemente inseriti in applicazione dal Gestore (ottenendoli dal Database grazie all'ID del gestore).

***

* Metodo aggiornaCampi:    
Metodo privato.    
Permette il caricamento all'interno del `JComboBox` dei campi precedentemente inseriti in applicazione dal Gestore.     
1. Ottiene la selezione del centro sportivo effettuata (oltre all'ID del centro dal Database).     
2. Recupera i campi relativi al centro sportivo.    
3. Richiama il metodo per aggiornare le prenotazioni per il campo selezionato.     

***

*  Metodo aggiornaPrenotazioni:    
Metodo privato.    
Permette la corretta visualizzazione delle prenotazioni all'interno del `JScrollPane`.    
1. Vengono recuperate la selezioni (centro sportivo e campo) effettuate dal Gestore nei menù a tendina.    
2. Vengono recuperate dal Database le prenotazioni relative al campo (grazie all'ID del centro e alla selezione del campo).    
3. Se non sono presenti prenotazioni, apparirà a schermo: "_Nessuna prenotazione per questo campo_".    
4. Altrimenti, verranno visualizzate le diverse prenotazioni, ognuno rappresentata con un proprio pannello separato dalle altre:    
4.1: Viene indicata la data di prenotazione (giorno in cui si presenta il giocatore al campo) preceduta dall'etichetta: "_Prenotazione per il giorno:_". Sono ordinate in ordine decrescente, a partire dalla più recente.    
4.2: Vengono visualizzati i dati della prenotazione, in ordine: "_Orario_", "_Durata_", "_Costo_".    
4.3: Vengono inserite linee divisorie (con specifiche di dimensione e colore) e spaziature per questioni estetiche.     
4.3: (Se sono presenti più prenotazioni per lo stesso giorno, vengono visualizzate nello stesso pannello).    
5. Infine, sull'ultima riga del `GridBagLayout` è presente il bottone "_Back_", che permette al gestore di tornare alla schermata precedente (e vengono di conseguenza svuotate le selezioni svolte).     

***

* Metodo creaCardPrenotazione:     
Metodo privato.     
Permette la creazione di un pannello per la rappresentazione delle prenotazioni all'interno del pannello a scorrimento.     
1. Vengono recuperati i dati dal Database della/delle prenotazioni relative al campo selezionato.     
2. Viene generato il pannello (con specifiche di sfondo, dimensione, linee separatrici) e viene impostato il `CardLayout`.     
3. Vengono inseriti nel pannello i dati della prenotazione ("_Orario_", "_Durata_", "_Costo_").     

***

* Metodo RaggruppaPrenotazioniPerGiorno:     
Metodo privato.    
Permette il raggruppamento delle prenotazioni giorno per giorno (definendo una `map` di: _Stringhe_, _Lista di prenotazioni_).     

***

* Metodo paintComponent:      
Metodo protetto.     
Permette l'effettivo disegno dello sfondo e del pannello di scorrimento.      
  
***

### Classe **InserisciPrenotazionePanel**     
* Costruttore InserisciPrenotazionePanel:    
Permette la generazione di un pannello dedicato al Giocatore, dove quest'ultimo è in grado di effettuare una (o più) prenotazioni ad uno (o più) campi sportivi.     
1. Viene caricata l'immagine di sfondo e viene impostato il `GridBagLayout`.    
2. Viene inserito il titolo: "_Inserisci Prenotazione_".     
3. Vengono implementati due bottoni, in ordine:    
3.1: sulla seconda riga del `GridBagLayout`, compare il bottone "_Seleziona Centro_", che permette al Giocatore di selezionare il centro sportivo sul quale effettuare la prenotazione.    
3.2: sulla terza riga, compare il pulsante "_Seleziona Campo_", che permette la selezione di un campo tra quelli appartenenti al centro sportivo precedentemente selezionato.    
4. Successivamente sono implementate 3 etichette, ordinatamente: "_Data:_", "_Ora Inizio:_", "_Ora Fine:_".
5. Per inserire i dati della prenotazione vengono generati:    
5.1: un `date picker` per l'attributo "_Data_".    
5.2: due `spinner` per gli attributi "_Ora Inizio_" ed "_Ora Fine_".    
6. Successivamente, alla penultima riga del `GridBagLayout`, si trova il bottone "_Riepilogo_", che consente al Giocatore di visualizzare un riassunto della prenotazione. Questo gli permette di controllare le informazioni inserite e se necessario modificarle.    
7. Infine, all'ultima riga, è presente il pulsante "_Back_", che permette al giocatore di tornare alla schermata precedente.     

***

* Metodo ApriSelezioneCentroDialog:     
Metodo privato.    
Permette l'apertura della finestra per la selezione dei centri sportivi sui quali effettuare la prenotazione.     
1. Vengono lette le provincie ed i comuni dal file collegato ed inserite all'interno del menù a tendina.     
2. Viene aperta la finestra.    

***

* Metodo ApriSelezioneCampoDialog:   
Metodo privato.    
Permette l'apertura della finestra per la selezione del campo sul quale effettuare la prenotazione (appaiono i campi appartenenti al centro sportivo selezionato inizialmente).    
1. Viene recuperato il centro sportivo dalla selezione precedente (se non è stato selezionato alcun centro, compare a schermo il messaggio di errore: "_Seleziona prima un centro._").    
2. Vengono recuperati i campi appartenenti al centro sportivo selezionato dal Database (se non è presente alcun campo per il centro sportivo selezionato, appare a schermo il messaggio: "_Nessun campo disponibile per il centro selezionato_.").   
3. Viene aperta la finestra.     

***

* Metodo mostraRiepilogo:     
Metodo privato.     
Permette l'apertura della finestra di riepilogo dei dati della prenotazione.    
1. Vengono ottenuti i valori inseriti negli `spinner` e la "_Data_" dal calendario.   
2. Ottiene l'ID del Giocatore e l'ID del centro sportivo.     
3. Calcola il costo della prenotazione (con un metodo apposito).       
1. Vengono visualizzati a schermo i dati della prenotazione appena inseriti, ordinatamente: "_Centro:_", "_Campo:_", "_Data:_".           

***

* Metodo CreateCustomTimeSpinner:     
Metodo privato.      
Permette la generazione dei due `spinner` per la scelta dell'orario di inizio e di fine della prenotazione del campo.      

***

* Metodo paintComponent:      
Metodo protetto.     
Permette l'effettivo disegno dello sfondo.          

***

### Classe **VediPrenotazioniGiocatorePanel**     
* Costruttore VediPrenotazioniGiocatorePanel:     
Permette la creazione di un pannello a scorrimento per la visualizzazione delle prenotazioni effettuate dal giocatore.    
1. Viene caricato lo sfondo e configurato il layout.     
2. Viene generato un pannello a scorrimento con specifiche di dimensione, sfondo, bordi, e riguardanti la barra a scorrimento. 
3. Viene implementato il pulsante "_Back_" per tornare alla schermata precedente.     

***

* Metodo aggiornaPrenotazioni:     
Permette la visualizzazione delle prenotazioni all'interno del pannello a scorrimento, ognuna in un singolo pannello.      
1. Viene creato il titolo e ripulita l'area della visualizzazioni delle prenotazioni.     
2. Vengono recuperate le prenotazioni tramite Database.     
3. Viene creato il pannello contenitore per le prenotazioni (con specifiche di dimensione, Box Layout, bordi, ecc.).
4. Viene impostato l'header per il titolo ed il giorno della prenotazioni.    
5. Vengono ordinate le prenotazioni in ordine cronologico (tenendo conto sia del giorno che dell'ora della prenotazione).     

***

* Metodo creaCardPrenotazione:     
Permette la scrittura dei dati relativi alla prenotazione all'interno dei singoli pannelli.     
1. Viene impostato lo sfondo in base allo stato della prenotazione: grigio per le prenotazioni passate,  giallo per quelle a cui manca meno di 24 ore, blu chiaro per le restanti.    
2.1: Viene visualizzato a sinistra del pannello l'orario di prenotazione (affiancato da un'icona di un orologio).     
2.2: A destra vengono invece visualizzate le etichette per: "_Durata della prenotazione_", "_Tipologia campo_", "_Costo totale_", e "_Località_" (comune + provincia), tutte affiancate dalle rispettive icone.    
2.3: Infine, sempre sulla sinistra, è presente l'icona di un cestino che all'interazione con il mouse (e dopo aver confermato la scelta che appare in una finestra apposita), elimina la prenotazione corrispondente. Sono specificate dimensioni, posizione per l'icona.           
2.4: Inoltre le due sezioni del pannello contenitore sono separate da una barra sottile (con specifiche di dimensione, posizione, colore, spessore).    

*** 

* Metodo mouseClicked:     
Controlla se la prenotazione sia già passata oppure se mancano 24 ore. Permette l'interazione con l'icona del cestino per la cancellazione della prenotazione e richiama la classe CustomMessageWithChoice per la conferma.     
1. Verifica se la prenotazione sia già passata oppure manchino meno di 24 ore. Mostra una finestra rossa di errore nel tentativo di eliminazione di una prenotazione già passata.      
2. Mostra una finestra di messaggio nel caso di successo nell'eliminazione della prenotazione, eliminandola definitivamente anche dal Database.     

***

* Metodo RaggruppaPrenotazioniPerGiorno:      
Permette il raggruppamento della prenotazioni giorno per giorno ponendole all'interno di una lista. 
1. Viene implementata una mappa che associa ogni giorno alle prenotazioni corrispondenti.    
2. Ordina le prenotazioni giorno per giorno in ordine decrescente.            

***

* Metodo creaLineaSeparatrice:      
Crea una linea separatrice sottile (per dividere le due sezioni nei pannelli contenitori) ed una più spessa per la divisione delle prenotazioni giorno per giorno.      

***

* Metodo mostraDettagliPrenotazione:     
Permette di mostrare una finestra di dialogo con i dettagli di una prenotazione.       

***

### Classe **SelezionaDialog**      
* Costruttore SelezionaDialog:     
Permette l'implementazione di una finestra tramite la quale il Giocatore può visualizzare e selezionare il centro sportivo a partire dalla provincia.     
1. Viene impostato il titolo della finestra e le dimensioni. Viene implementato il bottone "_X_" in alto a destra per l'uscita dalla finestra.          
2. Vengono lette le provincie dal file CSV.     
3. Viene creato un pannello contenente un `JComboBox`, nel quale vengono caricate le provincie (e viene impostata una provincia iniziale per evitare che il menù a tendina sia vuoto).     
4. Viene generato un pannello intermedio (trasparente) contenente un `JScrollPane` (con specifiche di dimensione e bordi) per la visualizzazione dei centri sportivi relativi alla provincia selezionata. In particolare, viene generato un singolo pannello per ogni centro sportivo.      
5. Viene generato un pannello inferiore dove è presente il pulsante "_Chiudi_" (con specifiche di font, dimensione, colore, passaggio del mouse), che permette al Giocatore di uscire dalla finestra.      

***

* Metodo aggiornaCentriPanel:      
Metodo privato.      
Permette l'implementazione di un panello per ogni singolo centro sportivo selezionabile (all'interno del pannello a scorrimento).     
1. Vengono definite della specifiche di dimensione del pannello per ogni centro sportivo (variabile in larghezza, fisse in altezza), margini, allineamenti.      
2. Viene visualizzato, in ordine:       
2.1: il nome del campo (e la località tra parentesi).     
2.2: viene creato un bottone (con colore verde, tondo) con un'etichetta "_V_". L'interazione conferma la scelta e torna alla schermata precedente.     

***

### Classe **SelezionaCampoDialog**     
* Costruttore SelezionaCampoDialog:     
Permette l'implementazione di una finestra per la selezione del campo (appaiono solo i campi appartenenti al centro sportivo inizialmente selezionato).    
1. Viene impostato il titolo della finestra e le dimensioni. Viene implementato il bottone "_X_" in alto a destra per l'uscita dalla finestra.     
2. Viene generato un pannello superiore contenente un `JScollPane` per la lista dei campi.     
3. Viene generato un pannello per ogni campo contenente:     
3.1: Prima di tutto il nome del campo (tra parentesi tonde: dimensione x dimensione).    
3.2: Accanto viene creato un bottone (con colore verde, tondo) con un'etichetta "_V_". L'interazione conferma la scelta e torna alla schermata precedente.      
4. Viene generato un pannello inferiore contenente un bottone "_Chiudi_", per chiudere la finestra.     

***

### Classe **DettagliPrenotazioneDialog**      
* Costruttore DettagliPrenotazioneDialog     
Permette la crezione di una finestra di dialogo per la visualizzazione dei dati di una prenotazione.      
1. Viene impostata la dimensione della finestra, impostato il layout e titolo.      
2. Vengono implementate 6 etichette, in ordine: "_Centro Sportivo_", "_Campo_", "_Data_", "_OraInizio_", "_OraFine_", e "_Costo_".     
3. Vengono generati:         
3.1: tre campi di testo per il centro sportivo, il campo ed il costo.     
3.2: un calendario per la visualizzazione e scelta della data.     
3.3: due Spinner per la scelta dell'ora di inizio e di fine della prenotazione.     
4. Successivamente è presente il pulsante "_Salva_", che permette il salvataggio delle eventuali modifiche.     
5. Infine si trova il bottone "_Chiudi_", che permette al giocatore di tornare alla schermata precedente.      

***

* Metodo salvaDettagliPrenotazione:      
Permette il salvataggio dei nuovi dati della prenotazione nel Database.     
1. Recupera i nuovi dati inseriti dall'utente.     
2. Crea una prenotazione in riferimento ai dati appena inseriti (ricalcolando il costo).     
3. Verifica la disponibilità della nuova prenotazione mostrando un corrispondente messaggio di successo o insuccesso.      

***

* Metodo createCustomTimeSpinner:     
Permette la creazione di un _JSpinner_ personalizzato per la selezione di orari (gli orari disponibili sono generati con incrementi di 30 minuti a click sullo spinner).     

***

* Metodo calcolaCosto:      
Permette il calcolo del costo di una prenotazione in base agli orari e ai costi del campo (oltre alla variazione tra tariffa notturna e diurna).    
1. Viene recuperato il campo di cui è necessario valutare il costo della prenotazione.    
2. Viene calcolata la durata della prenotazione, controllando se l'orario appartenga alla fascia diurna o notturna.     

***

### Classe **GestorePagamenti**      
* Metodo mostraSchermataPagamento:     
Permette la visualizzazione di una schermata apposita per il pagamento (fittizio).     
1. Viene creata la finestra con specifiche di dimensione, layout, sfondo, margini.     
2. Mostra a schermo il messaggio: "_Il pagamento è di: _", oppure, in caso di modifiche alla prenotazione, mostra a schermo: "_La differenza dovuta è di: _".      
3. Viene avviato il timer per il timeout dalla finestra.     

***

* Metodo mouseClicked:      
Permette al giocatore di effettuare il pagamento fittizio interagendo con la finestra di dialogo.        
1. Per effettuare il pagamento il giocatore deve premere sulla finestra.     
2. Il timer viene fermato.     
3. In caso di successo, verrà mostrato a schermo il rispettivo messaggio.     

***

* Metodo mostraSchermataConferma:      
Permette la visualizzazione a schermo di un messaggio di conferma (o non di successo).     
1. Cambia il colore (dello sfondo) del pannello a seconda dell'esito del pagamento (verde-riuscito, rosso-non riuscito).     
2. Aggiorna il messaggio che verrà mostrato a schermo.     
3. Avvia un timer che dopo 3 secondi chiude la finestra di dialogo.      

***

* Metodo gestisciPagamentoModificato:     
Permette la gestione del pagamento nel caso di una prenotazione modificata.     
1. Ottiene il nuovo costo e lo compara con il vecchio:     
1.1: se il nuovo è maggiore, calcola la differenza (che verrà mostrata a schermo e dovrà essere coperta).    
1.2: se il nuovo è minore, calcola il rimborso dovuto al cliente (mostrandolo a schermo).      

***

* Metodo mostraSchermataRimborso:      
Permette la creazione di una finestra per il rimborso di un certo importo.     
1. Viene generata una finestra con specifiche di dimensione, layout, sfondo, bordi.     
2. Visualizza il messaggio per il rimborso.     
3. Varia il colore del background a verde in caso di successo di rimborso al giocatore.     
4. inizializza un timer che dopo 3 secondi chiude la finestra.     

***
   
### Classe **CustomMessage**     
* Metodo show:    
Metodo pubblico statico.     
Permette l'implementazione di una finestra di messaggio che compare dopo aver eseguito con successo o meno diverse azioni, quali: registrazione, login, ecc.     
1. Vengono impostate specifiche per la finestra, come: dimensione della finestra, colore di sfondo della finestra (verde per successo, rosso per fallimento), finestra sempre in primo piano (sempre visibile sul resto delle finestre), logo (corrispondente al logo dell'applicazione).         
2. Il messaggio varia a seconda del metodo da cui viene richiamata. Ad esempio, nel caso di effettuazione corretta del login, apparirà a schermo: "_Login effettuato con successo!_".     
3. Viene poi generato un pannello trasparente (per adattarsi al colore dello sfondo) sui cui è centrato un bottone "_OK_", che una volta premuto permette di proseguire nell'utilizzo dell'applicazione (sono definite poi varie specifiche per il pulsante).     

***    


### Classe **CustomMessageWithChoice**:     
* Metodo Show:     
Metodo pubblico statico.    
Permette la creazione di una finestra di messaggio con opzioni di scelta (Si/No). In caso di successo (scelta Si), lo sfondo cambia colore diventando verde, in caso di insuccesso (scelta No) diventa rosso.     
1. Vengono impostate le dimensioni di della finestra, il colore dello sfondo, il titolo, il layout, ecc.    
2. Il testo del messaggio viene passato come parametro in modo che la funzione possa essere facilmente riutilizzata.     
3. Vengono implementati all'interno di un pannello i pulsanti per la scelta Si/No , con specifiche di dimensione, colore, ecc.     

***

### Classe **OutlinedLabel**     
* Costruttore OutlinedLabel:    
Metodo per impostare le specifiche di colore alle scritte (soprattutto titoli), accettando come parametri: il testo, il colore.    
1. Viene impostato come font: "Montserrat", in grassetto, con dimensione: 20.    
2.1: Se il colore passato è bianco: allora il colore interno è bianco, il colore del bordo è nero.     
2.2: Se il colore passato è nero: allora il colore interno è nero, il colore del bordo è bianco.    
3. (non funziona con altri colori).     

***

* Metodo paintComponent:    
Metodo protetto.     
Permette di disegnare il bordo del testo 
1. Si ottiene il font.     
2. Si calcolano le coordinate del testo e viene disegnato il bordo spostandosi di 1 pixel in tutte le direzioni.    
3. Viene disegnato il testo principale (con il colore indicato).     

***
### 3.6 Spiegazione GUI   
In questo paragrafo si approfondirà nel dettaglio le caratteristiche dell'interfaccia grafica con le relative giustificazioni.   
- **Logo**   
Il colore predominante del progetto è verde acqua, che risulta essere presente nel logo, nello sfondo e nei bottoni utilizzati nell'interfaccia grafica ed esso lega tutte le varie componenti GUI.
In primis il team ha scelto il logo del progetto che ha come dettaglio più evidente proprio un'icona che ricorda molto quella utilizzata dalla celebre Software Google Maps, ciò è stato scelto dal team di sviluppo proprio perché una funzionalità fondamentale di "MatchPoint" è proprio quella di proporre i campi nella zona in cui l'utente si trova per facilitare la ricerca ed evitare di dover fargli cercare manualmente il campo d'interesse. Dietro questo elemento vi è un globo che rappresenta il fatto che il software, nonostante in una prima fase di rilascio il team si è focalizzato principalmente sull'implementazione in Italia, mira a coprire tutta la Terra. Inoltre sono presenti delle palline che richiamano una buona parte degli sport praticati, come ad esempio la pallina di tennis al centro dell'elemento che ricorda quello di Google Maps. Ovviamente, come anticipato in precedenza, il colore predominante del logo è il verde acqua.
- **Sfondo**   
Una volta scelto il logo bisogna presentare una vera e propria schermata interattiva, ciò è stato possibile utilizzando SWING, sfruttando molto anche JFrame, JTextFIeld, JLabel e tutto ciò che ne consegue. In particolare il team ha scelto un'immagine  che riprendesse il colore principale del progetto con però uno sfondo che comprende uno sport che non è stato ancora preso in considerazione dal logo, ma predominante quando si parla di prenotazioni di campi, ovvero il calcio; infatti è presente una porta che richiama tale sport. Non si ha voluto mettere troppi elementi che avrebbero appesantito troppo lo sfondo e avrebbero reso l'interfaccia meno comprensibile e più incasinata. Sia il logo che questa immagine sono state fatte generare da un IA che ha disegnato ciò che il team ha specificatamente chiesto, in modo tale da avere un'immagine originale.      
Il team ha inoltre deciso che all'avvio dell'applicazione, l'immagine di sfondo si presentasse come sfocata ed una volta premuto un qualsiasi input, l'utente sarebbe giunto alla schermata principale. Questa decisione è stata presa principalmente per rendere di maggiore impatto "l'entrata" nella schermata di Home, aggiungendo un elemento curioso e spassoso che possa stimolare l'utente all'apertura dell'applicazione. 
L'utente è inoltre aiutato nell'orientazione tramite l'aggiunta della scritta "CLICCA OVUNQUE PER CONTINUARE!". Quest'ultima conferisce anche maggiore potenza all'elemento faceto che caratterizza tutta l'applicazione. Oltretutto, per il team risultava fondamentale che le caratteristiche grafiche di questa scritta non contrastassero, né superassero, quelle del titolo principale. Per questo motivo il font scelto è il MonsSerrat, con colore nero (applicato in grassetto) con dimensione pari a 24 e con un allineamento centrale nella porzione inferiore dello schermo. Inoltre la scritta lampeggia, secondo un blinkTimer deciso con accuratezza ed in seguito a diverse prove. Questa scelta, che può ricordare vagamente le schermate iniziali di videogiochi retrò, contribuisce all'insieme con eleganza e vitalità.      
- **Titolo**  
Dopo aver scelto lo sfondo dell'applicazione, il team è andato alla ricerca delle migliori caratteristiche e specifiche tecniche per il titolo da posizionare sulla schermata principale, in modo che potesse risultare appariscente ed in armonia sia con lo sfondo che con gli altri elementi presenti. Dopo molteplici tentativi, il font deciso è piuttosto classico: il _SansSerif_, applicato in grassetto. È stato ovviamente centrato in alto ed impostato con dimensione pari a 100 pixel. Il colore utilizzato, un azzurro tendente al verde acqua, risulta adeguarsi in maniera ottimale agli elementi circostanti. La caratteristica che migliora di molto lo stile moderno del titolo è sicuramente la sfumatura applicata (caratterizzata da un colore nero opaco che aiuta la dissoluzione con lo sfondo.  
- **Bottoni**     
Successivamente alla scelta del titolo, il team si è concentrato sulla grafica da applicare ai bottoni per il login e per la registrazione. Dopo svariati tentativi, il team ha ottenuto una serie di specifiche grafiche che si trovavano in sintonia sia con lo sfondo che con gli altri elementi dei diversi pannelli. Per questa motivazione, si è deciso di creare una classe apposita per lo stile dei pulsanti, in modo che potesse essere utilizzata (richiamata) per la maggior parte dei bottoni implementati in applicazione. Innanzitutto, si è passati da una forma rettangolare ad una con gli angoli arrotondati, ciò ha reso il tutto più grazioso e di bell'aspetto. Sono state poi impostate delle misure precise per la dimensione dei pulsanti (raramente variano all'interno dell'applicazione). Seguentemente si è passati all'impostazione del colore di sfondo, il team ha optato per un verde-acqua, molto simile a quello del titolo e con diversi richiami ai colori principali dello sfondo. Il passo successivo sono state le specifiche grafiche delle scritte all'interno. Il font utilizzato è: _Arial_, applicato in grassetto, con dimensione pari a 22 pixel. Il colore della scritta è un bianco-verde pallido, in questo modo il testo risulta leggibile facilmente e chiaramente. Infine, per rendere le schermate più dinamiche ed interattive, la squadra ha preso la decisione di cambiare il colore di sfondo del bottone al passaggio del mouse (effetto _hover_); si passa infatti ad un verde-acqua più scuro. Per terminare, al passaggio del mouse, viene inoltre rimosso il rendering del bordo del pulsante (che generalmente compare al click).
- **Schermata di Login**     
La schermata di login è una delle più importanti in quanto risulta essere tra le prime navigate dal cliente (e per più volte). Nel complesso, il team ha deliberato che la schermata di login venisse generata seguendo queste parole chiave: chiarezza, semplicità, eleganza, efficienza ma soprattutto classicità. La squadra ha concluso che non sarebbe servito a nulla appesantire il pannello con chissà quanti elementi. Solitamente infatti le interfacce di login, anche in altre applicazioni, risultano piuttosto scarne ma funzionali. Inizialmente il team ha inserito il titolo: "_Login_", creato con font: "_Montserrat_", applicato in grassetto, con dimensione pari a 30 pixel. Il colore bianco per il testo e nero per il contorno gli permettono di risaltare maggiormente sullo schermo. Le due etichette sottostanti: "_Username_", "_Password_", hanno entrambe font: "_Montserrat_", con dimensione pari a 24 pixel. Contrariamente al titolo del pannello, il colore utilizzato per il testo è nero con contorno bianco. Ciò è stato eseguito dalla squadra per creare contrasti di colore all'interno della schermata. Inoltre, per i campi di testo compilabili (posti a fianco delle due etichette), è stato applicato il font: "_Arial_", con dimensione pari a 18 pixel. Successivamente viene implementato il pulsante "_Login_", che permette l'accesso alle altre porzioni dell'applicazione nel caso siano corretti i dati. Creato con metodo "createFlatButton", rispetta tutte le specifiche grafiche elencate nella sezione "Bottoni". Infine, si trova il bottone "_Back_", per il ritorno alla schermata di home, anch'esso realizzato tramite l'apposito metodo. L'unica variazione importante è il colore, che si presenta con un grigio scuro (invece di un verde-acqua).     
- **Schermata Register**     
Il pannello di registrazione è fondamentale in quanto è la prima schermata che si presenta all'occhio dell'utente. Per il team quindi risultava essenziale creare al meglio questo pannello. Innanzitutto si è deciso di differenziare la schermata di registrazione in base al ruolo dell'utente, ovvero Giocatore o Gestore, in quanto alcune informazioni da inserire in questa fase risultavano diverse tra i due.    
_**| Per quanto riguarda il Giocatore: |**_    
il team ha deciso di inserire prima di tutto il titolo: "_Registrazione Giocatore_", utilizzando specifiche grafiche identiche al titolo della schermata di "_login_", ovvero: font: "_Montserrat_", applicato in grassetto, con dimensione pari a 30 pixel. Colore bianco per il testo e nero per il contorno. Ciò è stato fatto affinché si iniziasse a creare automaticamente un'estetica permanente e continua nell'applicazione. Successivamente il team è passato ad elencare quali fossero le informazioni (personali e non) sostanziali per la registrazione di un Giocatore. Descrivendole nell'ordine in cui appaiono anche nel pannello: "_Nome_", "_Cognome_", "_DataNascita_", "_Email_", "_Username_", "_Password_" e "_NomeSquadra_". Sono state quindi implementate le relative etichette, con font: "_Montserrat_", dimensione pari a 24 pixel, colore nero per il testo e bianco per il contorno (per creare contrasti di colore all'interno della schermata). Accanto alle etichette sono stati implementati i relativi campi di testo (con font: "_Arial_" e dimensione pari a 18 pixel). Ovviamente per l'inserimento della data di nascita, un campo di testo non risultava particolarmente adatto. Dopo diverse dispute, la squadra ha deciso di inserire un calendario funzionante attraverso il quale il Giocatore possa comodamente selezionare la data direttamente (data in formato: _dd-mm-yy_, ovvero giorno-mese-anno). Successivamente compare il pulsante " _Register_", che permette l'effettivo salvataggio dei dati inseriti nel Database. Creato con metodo "createFlatButton", rispetta tutte le specifiche grafiche elencate nella sezione "Bottoni". Infine, si trova il bottone "_Back_", per il ritorno alla schermata di home, anch'esso realizzato tramite l'apposito metodo. L'unica variazione importante è il colore, che si presenta con un grigio scuro (invece di un verde-acqua).    
_**| Per quanto riguarda il Gestore: |**_     
il team ha deciso di inserire prima di tutto il titolo: "_Registrazione Gestore_", utilizzando specifiche grafiche identiche al titolo della schermata di "_login_", ovvero: font: "_Montserrat_", applicato in grassetto, con dimensione pari a 30 pixel. Colore bianco per il testo e nero per il contorno. Ciò è stato fatto affinché si iniziasse a creare automaticamente un'estetica permanente e continua nell'applicazione. Successivamente il team è passato ad elencare quali fossero le informazioni (personali e non) sostanziali per la registrazione di un Gestore. Descrivendole nell'ordine in cui appaiono anche nel pannello: "_Nome_", "_Cognome_", "_DataNascita_", "_Email_", "_Username_", "_Password_", "_Certificazione_" e "_Competenze_". Sono state quindi implementate le relative etichette, con font: "_Montserrat_", dimensione pari a 24 pixel, colore nero per il testo e bianco per il contorno (per creare contrasti di colore all'interno della schermata). Accanto alle etichette sono stati implementati i relativi campi di testo (con font: "_Arial_" e dimensione pari a 18 pixel). Per l'inserimento della data di nascita, così come nella schermata di registrazione del Giocatore, è stato implementato un calendario funzionante attraverso il quale il Gestore possa comodamente selezionare la data direttamente (data in formato: _dd-mm-yy_, ovvero giorno-mese-anno). Successivamente compare il pulsante " _Register_", che permette l'effettivo salvataggio dei dati inseriti nel Database. Creato con metodo "createFlatButton", rispetta tutte le specifiche grafiche elencate nella sezione "Bottoni". Infine, si trova il bottone "_Back_", per il ritorno alla schermata di home, anch'esso realizzato tramite l'apposito metodo. L'unica variazione importante è il colore, che si presenta con un grigio scuro (invece di un verde-acqua).     
Da questo punto in poi, il team ha preso la decisione necessaria di dividere l'applicazione in due porzioni: una dedicata al Giocatore ed una al Gestore, in quanto i due avrebbero avuto interazioni con l'applicazioni ben differenti.    

_**| Schermate relative al Giocatore: |**_    
- **Schermata iniziale per il Giocatore**     
Dopo il login, il Giocatore accede alla propria area personale, e si trova di fronte un pannello dove vengono mostrate le operazioni possibili. Come all'interno dei diagrammi UML, il Giocatore è in grado di: inserire una prenotazione, visualizzare le proprie prenotazioni. Vengono quindi implementati i due pulsanti, rispettivamente: "Inserisci Prenotazione" e "Vedi Prenotazione", entrambi realizzati con il metodo "createFlatButton" (avendo in questo modo tutte le specifiche grafiche elencate nella sezione "Bottoni"). In particolare viene aumentata la loro dimensione e la spazitura tra i due. Questo per riempire al meglio la schermata e per evidenziare le operazioni svolgibili. Infine, si trova il bottone "_Back_", per il ritorno alla schermata di login, anch'esso realizzato tramite l'apposito metodo. L'unica variazione importante è il colore, che si presenta con un grigio scuro (invece di un verde-acqua).     
- **Schermata Inserisci Prenotazione**      
Questa schermata permette al Giocatore di effettuare una prenotazione ad un determinato campo sportivo. Il team ha quindi implementato un pannello funzionante per inserire tutti i dati relativi ad una possibile prenotazione (utilizzando gli attributi inseriti nei diagrammi UML). Come di consueto, si è "disegnato" il titolo "_Inserisci Prenotazione_", con font: "_Arial_", applicato in grassetto, dimensione 28 pixel, allineato al centro. Il colore del testo è bianco. A rigor di logica, il Giocatore dovrebbe essere in grado di selezionare prima di tutto il centro sportivo, e successivamente il singolo campo sui cui effettuare la prenotazione, aggiungendo il relativo orario (di inizio e di fine) e la data. La squadra ha quindi implementato due pulsanti: "_Seleziona Centro_" (sportivo) e "_Seleziona Campo_", che all'interazione aprono due finestre apposite (spiegate in seguito). Di seguito, sono stati generati i campi inseribili, andando in ordine: "Data", "Orario Inizio", "Orario Fine". In particolare, la data è comodamente selezionabile da un calendario (come accadeva per le schermate di registrazione), mentre gli orari possono essere inseriti e modificati facilmente con uno "_spinner_" (ogni interazione con le frecce rispettivamente aumenta e diminuisce di mezzora l'orario). La squadra ha poi deciso di creare un modo per permettere la visualizzazione di un "riassunto" della prenotazione, in modo che il Gicatore possa controllare e confermare i dati inseriti oppure pensare alla loro modifica (interagendo con il pulsante "_Chiudi_", con specifiche grafiche simili a quelle dei bottoni "_Back_"). Per questo motivo è stato inserito il bottone "_Riepilogo_", che visualizza in ordine il centro, campo, data, orario complessivo, e il costo per la prenotazione. Infine, si trova il bottone "_Back_", per il ritorno alla schermata principale per il Giocatore, anch'esso realizzato tramite l'apposito metodo. L'unica variazione importante è il colore, che si presenta con un grigio scuro (invece di un verde-acqua).    
- **Seleziona Centro (Dialog) e Seleziona Campo (Dialog)**     
Sono le finestre che si aprono per la selezione del centro sportivo e del campo sui quali effettuare una prenotazione. In particolare, il primo mostra innanzitutto un menù a tendina contenente tutte le provincie. Alla selezione di una, vengono mostrati i nomi dei relativi centri sportivi inseriti in applicazione da uno o più Gestori. Per aggiungere più diversificazione, l'effettiva seleziona avviene tramite un bottone "V" posto accanto al nome del centro. Una volta scelto il centro sportivo, il Giocatore deve selezionare il campo. All'apertura dell'apposita finestra, vengono visualizzati i campi (inseriti in applicazione), in particolare appare la tipologia del campo e la sua dimensione (esempio: tennis (24 x 10). La selezione avviene nello stesso medesimo modo che per i centri (bottone "V").    
- **Schermata per la visualizzazione delle prenotazioni**      


_**| Schermate relative al Gestore: |**_      
- **Schermata iniziale per il Gestore**     
Dopo il login, il Gestore accede alla propria area personale, e si trova di fronte un pannello dove vengono mostrate le operazioni possibili. Come all'interno dei diagrammi UML, il Gestore è in grado di: inserire un centro sportivo (e/o un campo), modificare e/o eliminare il centro (e/o un campo), e controllare le prenotazioni. Vengono quindi implementati i tre pulsanti, rispettivamente: "_Inserisci Centro_" e "_Modifica centro_", e "_Vedi Prenotazioni_", realizzati con il metodo "createFlatButton" (avendo in questo modo tutte le specifiche grafiche elencate nella sezione "Bottoni"). In particolare viene aumentata la loro dimensione e la spaziatura tra i tre. Questo per riempire al meglio la schermata e per evidenziare le operazioni svolgibili. Infine, si trova il bottone "_Back_", per il ritorno alla schermata di login, anch'esso realizzato tramite l'apposito metodo. L'unica variazione importante è il colore, che si presenta con un grigio scuro (invece di un verde-acqua). 
- **Schermata Inserisci Centro**      
Questa schermata permette l'inserimento di un centro sportivo, con i relativi campi, all'interno dell'applicazione, rendendoli così disponibili a possibili prenotazioni da parte di Giocatori. Come di consueto, si è "disegnato" il titolo "_Inserisci Centro_", con font: "_Montserrat_", applicato in grassetto, dimensione 30 pixel. Il colore del testo è bianco, il colore del contorno è nero. A rigor di logica, il Gestore dovrebbe essere in grado di inserire i dati relativi ad un centro sportivo, aggiungendo successivamente i singoli campi (con i relativi dati). Come dai diagrammi UML, gli attributi relativi ad un centro sono: "_Nome del Centro_", "_Provincia_", "_Comune_". Il team ha quindi implementato le relative etichette, con font: "_Montserrat_", applicato in grassetto, con dimensione pari a 24 pixel. Il colore del testo è nero e il contorno è bianco. Per il nome compare un semplice campo di testo compilabile (font: "_Arial_", dimensione 18 pixel). Invece la selezione della provincia e di conseguenza del comune avviene attraverso due menù a tendina (i comuni vengono correttamente filtrati in base alla provincia scelta). Per l'inserimento dei relativi campi, sia perché le operazioni svolgibili risultavano numerose, sia per non appesantire la schermata ulteriormente, il team ha deciso di crearne una apposita, apribile all'interazione con il bottone "Aggiungi Campo", realizzato con il metodo "createFlatButton" (avendo in questo modo tutte le specifiche grafiche elencate nella sezione "Bottoni"). I campi aggiunti con successo verranno visualizzati in un pannello a scorrimento (con specifiche di dimensione e sfondo bianco), che ne facilita la visualizzazione e la possibile eliminazione. Infine sono presenti, ordinatamente: il bottone "Inserisci Centro", per confermare effettivamente le operazione svolte ed il bottone "_Back_", per il ritorno alla schermata principale, realizzati entrambi tramite l'apposito metodo. L'unica variazione importante è il colore del secondo, che si presenta con un grigio scuro (invece di un verde-acqua).       
- **Schermata Aggiungi Campo (Dialog)**      
Questa è la finestra che si apre all'interazione con il pulsante "_Aggiungi Campo_", permette l'aggiunta ed il salvataggio dei dati relativi ad un campo appartenente al centro sportivo precedentemente selezionato. Come dai diagrammi UML, gli attributi relativi ad un campo sono, andando in ordine: "_Tipologia Campo_", "_Costo Ora Notturna_", "_Costo Ora Notturna_", "_Lunghezza_" e "_Larghezza_". Vengono quindi implementate le rispettive etichette, con font: "Montserrat", applicato in grassetto, con dimensione pari a 18 pixel. Colore nero per il testo e bianco per il contorno. Per la tipologia del campo viene generato un menù a tendina attraverso il quale il Gestore può selezionare tra diversi campi già predisposti. I restanti attributi vengono inseriti in semplici caselle di testo compilabili (font: "_Arial_", dimensione 18 pixel). Successivamente si trova l'attributo (campo) "_Coperto_", con la relativa etichetta (font "_Arial_", applicato in grassetto, dimensione 18 pixel). Per particolarizzare la schermata maggiormente il team ha deciso di inserire uno "_switch_" per decidere se il campo sia coperto o meno. Quest'ultimo al click del mouse, passa da un colore grigio a verde (e si sposta dinamicamente). Infine all'ultima riga, è presente il bottone "_Salva_" (realizzato con il metodo "createFlatButton", rispettando così tutte le specifiche grafiche elencate nella sezione "Bottoni"), che permette il salvataggio dei dati, aggiungendo così un nuovo campo al centro sportivo selezionato precedentemente. Il Gestore può facilmente uscire dalla finestra e tornare alla precedente attraverso il pulsante "_X_", posto nell'angolo in alto a destra (come di consueto in una qualsiasi finestra).      
- **Schermata Modifica Centro**  
Permette la modifica dei dati relativi ad un determinato centro sportivo, l'aggiunta e/o la modifica dei campi appartenenti al centro, e l'eliminazione del centro sportivo selezionato. Come prima operazione, il Gestore deve essere in grado in selezionare il centro sportivo da modificare. Prima di tutto viene generato un pannello con sfondo verde-acqua contenente: l'etichetta "_Seleziona Centro_" (con font: "_Montserrat_", applicato in grassetto, con dimensione pari a 24 pixel. Colore bianco per il testo e nero per il contorno.) che funziona anche come titolo, ed accanto un menù a tendina per la scelta del centro sportivo tra quelli precedentemente inseriti in applicazione da parte del determinato Gestore. Procedendo in ordine, compaiono gli attributi relativi ad un centro sportivo (ottenuti dai diagrammi UML), ovvero: "_Nome_", "_Provincia_", "_Comune_". Vengono quindi generate la corrispettive etichette (font: "_Montserrat_", applicato in grassetto, dimensione 24 pixel. Colore nero per il testo e bianco per il contorno). Per il nome è sufficiente un semplice campo di testo, mentre per le provincie ed i comuni sono stati inseriti due menù a tendina per semplificare la scelta, evitando così possibili errori di inserimento o scrittura (i comuni vengono filtrati in base alla provincia selezionata). In seguito sono presenti 2 pulsanti, dall'alto verso il basso: "_Aggiungi Campo_" e "_Modifica Campo_", entrambi generati con il metodo "createFlatButton", rispettando così tutte le specifiche grafiche elencate nella sezione "Bottoni" (viene modificata la dimensione standard dei bottoni). Viene poi creato un pannello a scorrimento per la visualizzazione dei nuovi campi inseriti (con specifiche di dimensione e della barra di scorrimento). Quest'ultimo permette la divisione tra i 2 bottoni e i restanti 3, ovvero: "_Elimina Centro Selezionato_", "_Salva Modifiche_", ed "_Back_" (tutti generati con il metodo "createFlatButton", con modifiche di dimensione rispetto alle standard). In particolare, il primo dei 3, viene creato con un forte colore rosso, in modo tale da evidenziarlo maggiormente, differenziandolo così facilmente dagli altri (in quanto è uno dei pochi pulsanti di eliminazione presenti in applicazione). Infine, come di consueto, il pulsante per il ritorno alla schermata principale del Gestore, si presenta con un grigio scuro (invece di un verde-acqua).     
- **Schermata Modifica Campo**     
Questa schermata si apre all'interazione con il pulsante "Modifica Campo", e permette la modifica e/o l'eliminazione di un campo precedentemente inserito in applicazione. Per prima cosa, similmente al pannello per la modifica del centro, ci deve essere la possibilità di selezione del campo da modificare. Prima di tutto viene generato un pannello con sfondo verde-acqua contenente: l'etichetta "_Seleziona Campo_" (con font: "_Montserrat_", applicato in grassetto, con dimensione pari a 24 pixel. Colore bianco per il testo e nero per il contorno.), che funziona anche come titolo, ed accanto un menù a tendina per la scelta del campo sportivo tra quelli relativi al centro sportivo precedentemente selezionato. Procedendo in ordine, compaiono gli attributi relativi ad un campo (ottenuti dai diagrammi UML), ovvero: "_Tipologia_", "_Costo Ora Notturna_", "_Costo Ora Diurna_", "_Lunghezza_" e "_Larghezza_". Vengono quindi generate la corrispettive etichette (font: "_Montserrat_", applicato in grassetto, dimensione 24 pixel. Colore nero per il testo e bianco per il contorno). Vengono creati i relativi campi di testo, tranne che per la tipologia del campo, che risulta selezionabile attraverso un menù a tendina (nel quale compare la tipologia del campo e la sua dimensione. Esempio: "_padel (30 x 20)_"). Successivamente, come per l'inserimento di un nuovo campo, il team ha implementato un bottone "_switch_" per la scelta (campo) "_Coperto_", che al click del mouse, passa da un colore grigio a verde (e si sposta dinamicamente). Di seguito si trovano 3 pulsanti, rispettivamente: "_Elimina Campo Selezionato_", "_Salva Modifiche_" e "_Back_" (tutti generati con il metodo "createFlatButton", con modifiche di dimensione rispetto alle standard). In particolare, il primo dei 3, viene creato con un forte colore rosso, in modo tale da evidenziarlo maggiormente, differenziandolo così facilmente dagli altri (in quanto è uno dei pochi pulsanti di eliminazione presenti in applicazione). Infine, come di consueto, il pulsante per il ritorno alla schermata di modifica del centro sportivo, si presenta con un grigio scuro (invece di un verde-acqua).      
- **Schermata Vedi Prenotazioni**    
Permette la visione ad un determinato Gestore della/delle prenotazioni effettuate da uno o più giocatori su uno o più campi sportivi precedentemente inseriti in applicazione. A rigor di logica, il Gestore dovrebbe essere in grado di selezionare il centro sportivo e di conseguenza il campo per controllare le eventuali prenotazioni effettuate. Per questo motivo, vengono generate due etichette, in ordine dall'alto verso il basso: "_Seleziona Centro Sportivo:_" e "_Seleziona Campo:_" (con font: "_Arial_", applicato in grassetto, dimensione 16 pixel, colore nero per il testo). Per rendere più variegata e affabile la schermata sono state generate due icone raffiguranti astrattamente un centro sportivo e un campo, che sono state poste prima delle relative etichette. Il team infatti ha cercato delle immagini online, ridimensionandole attraverso un metodo inserito nel codice, per adattarle correttamente alla schermata (definendo quindi dimensioni, sfondo trasparente, ecc.). Successivamente sono stati correttamente implementati i due corrispettivi menù a tendina (nei quali selezionare direttamente i centri sportivi ed i campi aggiunti in applicazione dal determinato Gestore). Di seguito, il team ha deciso di creare un pannello a scorrimento per facilitare la visione ed il controllo delle prenotazioni (soprattutto se sono molte per lo stesso giorno). Sono state poi specificate le sue dimensioni (900 x 400 pixel), il colore (grigio chiaro) semi-trasparente, i bordi (grigio scuro), oltre alle specifiche per la barra di scorrimento (velocità di scorrimento, grandezza, colore). Compare inoltre un titolo riferito a questo pannello (posto sul bordo in alto): "_Prenotazioni Giorno per Giorno:_". Ogni prenotazione raffigurata all'interno del pannello è racchiusa a sua volta in un altro pannello avente: forma rettangolare, altezza fissa, lunghezza leggermente inferiore a quella del pannello a scorrimento, colore dello sfondo variante se la prenotazione sia già passata o meno. La prima cosa che appare è chiaramente la "_Data_", preceduta dall'etichetta "_Prenotazione per il giorno:_", entrambe con colore verde-acqua, font "_Arial_", dimensione 20 pixel (le prenotazioni sono infatti ordinate dalla più recente alla più lontana). Successivamente viene "disegnata" una sottile linea separatrice (colore verde-acqua), che divide la data dai restanti attributi. Per ogni prenotazione infatti, all'interno di un ulteriore pannello rettangolare (con specifiche di dimensione, colore per lo sfondo bianco e verde acqua per i bordi), compaiono i restanti attributi (ottenuti dai diagrammi UML), ovvero: "_Orario_" (di inizio e di fine), "_Durata_" (in ore) e "_Costo_" (calcolato attraverso un metodo apposito). Vengono quindi implementate le relative etichette (poste tutte sulla stessa linea), ciascuna preceduta da delle piccole icone raffiguranti rispettivamente: una sveglia, un orologio stilizzato, ed una banconota (inserite direttamente nel testo dell'etichetta). Per rendere più chiara e comprensibile la schermata, quando sono presenti più di una prenotazione per lo stesso giorno, vengono divise da una linea separatrice spessa (con colore verde-acqua, e dimensione fissa). Infine, compare il pulsante "_Back_" per il ritorno alla schermata principale del Gestore, si presenta con un grigio scuro (invece di un verde-acqua).    
- **Schermata Custom Message**      
Questa finestra di dialogo appare dopo aver completato con successo (o meno) certe operazioni specifiche, che spesso sono fondamentali per l'applicazione, ad esempio: login, registrazione, inserimento di un nuovo centro sportivo, inserimento di una prenotazione, ecc. 
Viene generata la finestra con specifiche di dimensione, centrata sullo schermo, in primo piano (sempre visibile sopra le altre finestre). Lo sfondo è verde se l'operazione è avvenuta con successo, al contrario apparirà come rosso. Al centro viene generato il testo a seconda della singola operazione (tramite un metodo apposito), con font: "_Arial_", applicato in grassetto, dimensione 20 pixel, colore per il testo bianco. Infine per uscire dalla finestra si può interagire con il bottone "_X_" posto nell'angolo in alto a destra oppure con il pulsante "_OK_" situato sotto la scritta (generato con il metodo "createFlatButton").    



## 4.	Testing  
dopo che abbiamo chiesto alla prof silvia bonfanti abbiamo deciso solo di testare le classi "testabili" quindi non la GUI. se apri la parte di test ci sono tutte le bellissime classi di test per ogni classe (che sarebbero da commentare) vabene.      
Descrizione dei casi di test:       
Sono stati implementati i casi di test all'interno del programma. In particolare all'interno del pacchetto dei test sui componenti sono presenti:     
### Test sul componente **Campo**
Gli attributi della classe Campo sono: "_tipologia_", "_costoOraNotturna_", "_costoOraNotturna_", "_lunghezza_", "_larghezza_" e "_coperto_".   
1. @Before: viene inizializzato il database in-memory.      
2. @After: viene chiuso il database in-memory.      
* Test relativo al costruttore base      
Il primo test è relativo al costruttore base della classe (senza id del campo e Id del centro sportivo a cui appartiene).     
1. Vengono impostati dei valori agli attributi del campo.     
2. Viene creato un oggetto campo con i valori inseriti.     
3. Viene controllato per ogni attributo del campo che il valore attesto corrisponda a quello ottenuto utilizzando i metodi assert: "_assertEquals_" e "_assertTrue_" (solo per l'attributo "_Coperto_" in quanto è di tipo booleano).      

***

* Test relativo al costruttore base + id del campo:      
Il secondo test è relativo al costruttore della classe base + id del campo:     
1. Vengono impostati dei valori agli attributi del campo (anche l'id).     
2. Viene creato un oggetto campo con i valori inseriti.     
3. Viene controllato per ogni attributo del campo che il valore attesto corrisponda a quello ottenuto utilizzando i metodi assert: "_assertEquals_" e "_assertTrue_" (solo per l'attributo "_Coperto_" in quanto è di tipo booleano).      

***

* Test relativo al costruttore base + id del campo + ID centro sportivo:      
Il terzo test è relativo al costruttore della classe base + id del campo + ID del centro sportivo:     
1. Vengono impostati dei valori agli attributi del campo (anche l'id e l'ID del centro).     
2. Viene creato un oggetto campo con i valori inseriti.     
3. Viene controllato per ogni attributo del campo che il valore attesto corrisponda a quello ottenuto utilizzando i metodi assert: "_assertEquals_" e "_assertTrue_" (solo per l'attributo "_Coperto_" in quanto è di tipo booleano).     

***

### Test sul componente **Centro Sportivo**     
Gli attributi della classe Centro Sportivo sono: "_ID_", "_Nome_", "_Provincia_", e "_Comune_".      
* Test relativo al costruttore della classe:        
1. Vengono impostati dei valori agli attributi del centro.     
2. Viene creato un oggetto centro sportivo con i valori inseriti.     
3. Viene controllato per ogni attributo del centro che il valore attesto corrisponda a quello ottenuto utilizzando il metodo assert: "_assertEquals_".    

***

* Test relativo al metodo getID/setID:     
1. Viene creato un centro sportivo assegnando valori specifici agli attributi.     
2. Viene impostato un nuovo valore per l'attributo ID.     
3. Si controlla che l'ID atteso del centro sia uguale al valore ottenuto con metodo getID() tramite "_assertEquals_".     

***

* Test relativo al metodo getNome/setNome:      
1. Viene creato un centro sportivo assegnando valori specifici agli attributi.     
2. Viene impostato un nuovo nome per il centro.     
3. Si controlla che il nome del centro atteso sia uguale al valore ottenuto con metodo getNome() tramite "_assertEquals_".      

***

* Test relativo al metodo geProvincia/setProvincia:            
1. Viene creato un centro sportivo assegnando valori specifici agli attributi.     
2. Viene impostato una nuova provincia per il centro.     
3. Si controlla che la provincia del centro attesa sia uguale al valore ottenuto con metodo getProvincia() tramite "_assertEquals_".     

***

* Test relativo al metodo getComune/setComune:      
1. Viene creato un centro sportivo assegnando valori specifici agli attributi.     
2. Viene impostato un nuovo comune per il centro.     
3. Si controlla che il comune del centro attesa sia uguale al valore ottenuto con metodo getComune() tramite "_assertEquals_".      

***

### Test sul componente **Prenotazione**     
Gli attributi della classe Centro Sportivo sono: "_ID_", "_Data_", "_oraInizio_", "_oraFine_", "_utenteID_" e "_campoID_".      
* Test relativo al costruttore della classe (senza attributo ID):       
1. Vengono impostati valori agli attributi della classe.     
2. Viene creato un nuovo oggetto Prenotazione.     
3. Viene controllato per ogni attributo della prenotazione che il valore attesto corrisponda a quello ottenuto utilizzando il metodo assert: "_assertEquals_".     

***

* Test relativo al costruttore della classe (con attributo ID): 
1. Vengono impostati valori agli attributi della classe.     
2. Viene creato un nuovo oggetto Prenotazione.     
3. Viene controllato per ogni attributo della prenotazione che il valore attesto corrisponda a quello ottenuto utilizzando il metodo assert: "_assertEquals_".       

***

* Test relativo al metodo getDurata:      
1. Vengono creati gli orari di inizio e fine.     
2. Viene creato un oggetto Prenotazione con i dati inseriti.    
3. Viene calcola la durata della prenotazione con il metodo getDurata().     
4. Viene generata una nuova durata (2 ore e 30 minuti) che viene confrontata con quella ottenuta tramite metodo utilizzando il metodo assert: "_assertEquals_".       
5. Viene verificato il formato della durata in ore e minuti confrontando il valore ottenuto tramite metodo getDurataInFormatoOreMinuti() e quella impostata ("02:30") utilizzando il metodo assert: "_assertEquals_".       

***

* Test relativo al metodo getDurata (se non è valida):    
Viene lanciata un'eccezione _IllegalArgumentException_ se la data non è valida.     
1. Vengono creati gli orari di inizio e fine.     
2. Viene creato un oggetto Prenotazione con i dati inseriti.     
3. Viene richiamato il metodo getDurata() e deve essere lanciata l'eccezione _IllegalArgumentException_.     

***

* Test relativo al metodo DurataInFormatoOreMinuti:    
1. Vengono creati gli orari di inizio e fine.     
2. Viene creato un oggetto Prenotazione con i dati inseriti.     
3. Viene lanciato il metodo DurataInFormatoOreMinuti() confrontando il valore ottenuto con quello impostato ("02:45") utilizzando il metodo assert: "_assertEquals_".       

***

* Test relativo al metodo ToString:     
1. Vengono impostati valori agli attributi della classe.     
2. Viene creato un nuovo oggetto Prenotazione con i dati inseriti.    
3. Viene creata una stringa con valori degli attributi identici a quelli della prenotazione appena creata.     
4. Viene controllato che la stringa attesa sia uguale a quella ottenuta con il metodo ToString() con metodo assert: "_assertEquals_".      

***

### Test sul componente **Sessione** del Database:      
Gli attributi della classe Centro Sportivo sono: "_id_", "_username_", e "_tipologia_".      
1. @Before: viene resettato lo stato della sessione prima di ogni test (con il metodo logout() ).    
* Test relativo al metodo login in caso di successo:     
1. Vengono creati dei valori validi per gli attributi.     
2. Si prova il login con i dati inseriti.    
3. Viene verificato con un "_try_" per ogni attributo che il loro valore atteso sia uguale a quello ottenuto con il metodo login() utilizzando metodi assert: "_assertEquals_" e "_assertTrue_".     
4. Nella "_catch_" viene lanciato un fail con messaggio.     

***

* Test relativo al metodo logout:     
1. Vengono creati dei valori validi per gli attributi.     
2.1: Si prova il login con i dati inseriti.     
2.2: Si verifica che l'utente sia loggato tramite metodo assert: "_assertTrue_" che analizza il metodo isUtenteLoggato().        
3.1: Viene effettuato il logout con l'apposito metodo.    
3.2: Si verifica che l'utente sia loggato tramite metodo assert: "_assertFalse_" che analizza il metodo isUtenteLoggato().    
4. Nella "_catch_" viene lanciato un fail con messaggio.     

* Test relativo al metodo getUsername:     
1. Si verifica che lo username inizialmente sia nullo tramite metodo assert: "_assertNull_".     
2. Si prova il login con un nome impostato.    
3. Viene verificato che il nome atteso sia uguale a quello ottenuto con metodo getUsername() tramite metodo assert: "_assertEquals_".     
4. Nella "_catch_" viene lanciato un fail con messaggio.     

***

* Test relativo al metodo getTipologia:     
1. Si verifica che la tipologia di utente inizialmente sia nullo tramite metodo assert: "_assertNull_".     
2. Si prova il login con la tipologia di utente impostata.     
3. Viene verificato che la tipologia atteso sia uguale a quella ottenuta con metodo getTipologia() tramite metodo assert: "_assertEquals_".     
4. Nella "_catch_" viene lanciato un fail con messaggio.     

***

* Test relativo al metodo logout (nel caso in cui non c'è stato il login):     
1. Viene effettuato il logout tramite apposito metodo senza aver effettuato precedentemente il login.     
2. Si verifica che la sessione sia vuota tramite metodi assert: "_assertNull_" e "_assertFalse_" per gli attributi booleani.     

***

### Componente **InMemoryDatabaseUtil**:     
Permette di configurare un database in memoria e creare le tabelle necessarie (non è un test vero e proprio ma permette l'esecuzione di alcuni test).      
* Metodo setUp:     
1. Avviene la connessione con il Database.     
2. Vengono create le apposite tabelle.    

***

* Metodo addSampleData:     
Permette l'aggiunta di dati di esempio alle tabelle appena generate.     
1. Vengono inseriti dei dati di esempio sia nella tabella del Giocatore che del Gestore.     

***

* Metodo getConnection:    
Ottiene la connessione al Database in memoria.     

***

* Metodo clearData:     
Permette di cancellare tutti i dati dalle tabelle.     

***

* Metodo tearDown:     
Permette di chiudere la connessione con il database.      

***

Casi di test relativi agli individui:      
### Test sul componente **Gestore**:     
Gli attributi della classe Campo sono: "_nome_", "_cognome_", "_dataNascita_", "_email_", "_username_", "_password_", "_certificazioni_" e "_competenze_".    
1. @Before: viene inizializzato il database in-memory.      
2. @After: viene chiuso il database in-memory.      
* Test relativo al metodo registrazione (nel caso di successo):      
1. Vengono impostati dei valori agli attributi.     
2. Viene generato un username unico utilizzando UUID.     
3. Viene creato "_risultato_", di tipo intero, che è uguale ad 1 se la registrazione è andata a buon fine (-3 se non ha avuto successo).     
4. Viene confrontato il risultato ottenuto tramite metodo registrazione() e quello atteso (cioè 1) tramite metodo assert: "_assertEquals_".      

***

* Test relativo al metodo registrazione (nel caso di username già in uso):         
1. Vengono impostati dei valori agli attributi.     
2. Il valore dello username è impostato uguale ad uno già in uso all'interno del Database.      
3. Viene creato "_risultato_", di tipo intero, che è uguale a -3 se la registrazione non ha avuto successo.      
4. Viene confrontato il risultato ottenuto tramite metodo registrazione() e quello atteso (cioè -3) tramite metodo assert: "_assertEquals_".      

***

* Test relativo al metodo registrazione (nel caso di email già in uso):     
1. Vengono impostati dei valori agli attributi.     
2. Il valore della email è impostato uguale ad uno già in uso all'interno del Database.      
3. Viene creato "_risultato_", di tipo intero, che è uguale a -3 se la registrazione non ha avuto successo.      
4. Viene confrontato il risultato ottenuto tramite metodo registrazione() e quello atteso (cioè -3) tramite metodo assert: "_assertEquals_".      

***

### Test sul componente **Giocatore**:      
Gli attributi della classe Campo sono: "_nome_", "_cognome_", "_dataNascita_", "_email_", "_username_", "_password_", e "_nomeSquadra_".     
1. @Before: viene inizializzato il database in-memory.      
2. @After: viene chiuso il database in-memory.   
* Test relativo al metodo registrazione (nel caso di successo):  
1. Vengono impostati dei valori agli attributi.     
2. Viene generato un username unico utilizzando UUID.     
3. Viene creato "_risultato_", di tipo intero, che è uguale ad 1 se la registrazione è andata a buon fine (-3 se non ha avuto successo).     
4. Viene confrontato il risultato ottenuto tramite metodo registrazione() e quello atteso (cioè 1) tramite metodo assert: "_assertEquals_".      

***

* Test relativo al metodo registrazione (nel caso di username già in uso):         
1. Vengono impostati dei valori agli attributi.     
2. Il valore dello username è impostato uguale ad uno già in uso all'interno del Database.      
3. Viene creato "_risultato_", di tipo intero, che è uguale a -3 se la registrazione non ha avuto successo.      
4. Viene confrontato il risultato ottenuto tramite metodo registrazione() e quello atteso (cioè -3) tramite metodo assert: "_assertEquals_".     

***

* Test relativo al metodo registrazione (nel caso di email già in uso):     
1. Vengono impostati dei valori agli attributi.     
2. Il valore della email è impostato uguale ad uno già in uso all'interno del Database.      
3. Viene creato "_risultato_", di tipo intero, che è uguale a -4 se la registrazione non ha avuto successo.      
4. Viene confrontato il risultato ottenuto tramite metodo registrazione() e quello atteso (cioè -4) tramite metodo assert: "_assertEquals_".

***

## 5.	Manutenzione
Descrizione delle operazioni di refactoring:      
### Extract Local Variables:     
Il team ha applicato questo tipo di refactoring soprattutto per terminologie e frasi molto utilizzate e ripetute all'interno del programma. Estraendole e rendendole così delle variabili locali risulta più facile la loro gestione e la loro eventuale modifica. Di seguito la lista delle diverse estrazioni:     
1. "_Errore nel caricamento dell'immagine: GUI/immagini/sfondohome.png_" :      
presente nella maggior parte delle classi come avvisare di un errore nel caricamento dell'immagine di sfondo, è stata estratta come stringa "_ImageNotFound_".     
2. "_Immagine sfocata non trovata!_" :      
presente in alcune classi per avvisare un errore nel caricamento dell'immagine di sfondo sfocata, è stata estratta come stringa "_BlurryNotFound_".     
3. "_Errore nel caricamento dell'icona:_ " :    
presente in molteplici classi per indicare la mancata visualizzazione dell'icona dell'applicazione, è stata estratta come stringa "_IconNotFound_".     
4. "_Clicca ovunque per continuare!_" :     
utilizzata più volte all'inizio dell'applicazione, è stata estratta come stringa "_ClickToContinue_".      
5. "_Errore_" :     
una delle più presenti, utilizzata in quasi tutte le situazioni di errore, è stata estratta come "_er_".     
6. "_Successo_" :    
presente come conferma di un'operazione avvenuta con successo, è stata estratta come "_S_".     
7. "_Compila tutti i campi!_" :     
utilizzata per comunicare all'utente della necessità della compilazione completa di tutti i campi (per esempio in fase di registrazione, nell'inserimento dei dati di un centro, campo, prenotazione, ecc.), è stata estratta come stringa "_CompAll_".     
8. "_Prenotazione modificata con successo!_" :    
utilizzata per confermare il successo dell'operazione di modifica di una prenotazione (già effettuata), è stata estratta come stringa "_SuccessP_".     
9. "_Login effettuato con successo!_" : 
presente per confermare la buona riuscita dell'operazione di login, è stata estratta come stringa "_SuccessL_".      
10. "_Modifiche salvate con successo_" :     
presente nel caso di riuscita nel salvataggio delle modifiche effettuate dall'utente (ad esempio modifiche di un campo, centro, prenotazione, ecc.), è stata estratta come stringa "_SuccessMod_".       
11. "_Errore di connessione al Database_" :     
presente per comunicare all'utente di un errore di connessione con il Database, necessario per quasi tutte le funzioni dell'applicazione, è stata estratta come stringa "_DBerror_".     
12. "_Errore nel salvataggio delle modifiche_" :    
presente ogni qual volta l'utente debba confermare delle modifiche attraverso l'apposito bottone ed è stato riscontrato un errore, è stata estratta come stringa "_Moderror_".     
13. "_Errore nel salvataggio dei dati_" :  
utilizzata quando è avvenuto un errore nel salvataggio dei dati inseriti/compilati dall'utente, è stata estratta a "_Saveerror_".     
14. "_Inserire carta per continuare_" :    
utilizzata per comunicare all'utente di inserire i dati della propria carta per procedere con il pagamento (tutto fittizio), è stata estratta come stringa "_InsertCard_".     

***

### Extract Constant:     
Il team ha applicato questo tipo di refactoring alle costanti numeriche più ricorrenti del programma. La loro estrazione a variabile locale aiuta la loro gestione ed eventuale modifica. Non sono numerose come le precedenti in quanto spesso per questione estetiche/funzionalità ci sono molte variazioni numeriche in quelle che potrebbero essere delle costanti. Di seguito la lista delle estrazioni:     
1. "_18_":  
grandezza del font delle scritte all'interno della maggior parte dei bottoni, è stata estratta come variabile intera "_ButtonFontDim_".    
2. "_14_":    
grandezza del font della scritta "OK" all'interno dei bottoni presenti nella maggiora parte delle finestra di dialogo, è stata estratta come variabile intera "_ButtonDFontDim_".    
3. "_20_":     
grandezza del font delle scritte di diverse etichette, è stata estratta come variabile intera "_LabelFontDim_".     

***

### Extract Methods:      
Il team ha applicato questo tipo di refactoring per rendere il programma più ordinato e di più facile interpretazione. In particolare sono stati estratti diversi metodi riguardanti la creazione di pulsanti, metodi di controllo, creazione e posizionamento di etichette. Di seguito la suddivisione dei metodi estratti per ogni classe analizzata:     
* Background Panel:     
1. è stato estratto un metodo denominato "_cliccaPerContinuare_" dalle istruzioni per la creazione della scritta "_Clicca per continuare_", contenente in particolare dimensione, posizione, font, colore, ecc. di quest'ultima.     
2. il secondo metodo estratto è "_timerBlink_" che raggruppa le istruzione relative al timer che regola il lampeggiamento della scritta precedente.    

***

* Home Page:    
1. è stato estratto un metodo denominato "_controlloCampiCompilati_" raggruppante le istruzione che permettono di effettuare un controllo sui campi che devono essere riempiti dall'utente.      

***

* Login:     
1. è stato estratto un metodo denominato "_posizionamentoCmponenti_" contenente le istruzioni che permettono la creazione e posizionamento del titolo, l'etichette ed il campo di testo per il nome dell'utente e per la password, e l'aggiunta del pulsante di login e il pulsante back (con specifiche di dimensione, posizione).      

***

* Create Gestore Panel:     
1. è stato estratto un metodo denominato "_buttonInserisciCentro_" che raggruppa le istruzioni relative alla creazione e aggiunta del pulsante per l'inserimento del centro (con specifiche di dimensione, colore, font, posizione).     
2. analogamente è stato estratto il metodo "_buttonModificaCentro_", contenente le istruzioni relative alla creazione e aggiunta del pulsante per la modifica del centro (con specifiche di dimensione, colore, font, posizione).    
3. con la stessa modalità è stato estratto il metodo "_buttonVediPrenotazioni_", contenente le istruzioni relative alla creazione e aggiunta del pulsante per la visione delle prenotazioni effettuate dai diversi giocatori (con specifiche di dimensione, colore, font, posizione).     
4. Infine è stato estratto il metodo "_buttonBack_" riguardante il bottone back per il ritorno alla schermata precedente (con specifiche di dimensione, colore, font, posizione).     

***

* Create Giocatore Panel:     
Come per la schermata principale del gestore, sono stati creati metodi che raggruppano istruzioni per la creazione ed inserimento di bottoni:    
1. è stato estratto un metodo denominato "_buttonInserisciPrenotazione_" che raggruppa le istruzioni relative alla creazione e aggiunta del pulsante per l'inserimento di una prenotazione nel sistema (con specifiche di dimensione, colore, font, posizione).     
2. analogamente è stato estratto il metodo "_buttonVediPrenotazioni_", contenente le istruzioni relative alla creazione e aggiunta del pulsante per la visualizzazione delle prenotazioni effettuati ai diversi campi (con specifiche di dimensione, colore, font, posizione).     

***

* Inserisci Prenotazione Panel:    
I metodi estratti riguardanti dei bottono sono:     
1. "_buttonSelezionaCentro_" che permette all'utente la selezione del centro sportivo sul quale effettuare una prenotazione.      
2. "_buttonSelezionaCampo_" che permette all'utente la selezione del campo sul quale effettuare una prenotazione.      
3. "_buttonRiepilogo_" che raggruppa il codice relativo al pulsante che permette all'utente di visualizzare un riepilogo della prenotazione con tutti i dati appena inseriti (che poi deve confermare o procedere con la modifica dei dati).       
4. infine è presente un metodo estratto denominato "_addDatePicker_" che permette la creazione ed aggiunta del date picker per la selezione della data da parte dell'utente.     

***

* Modifica Campo Panel:     
1. è stato estratto un metodo "_buttonSwitchCoperto_" che contiene le istruzioni relative alla creazione ed aggiunta di un pulsante a scelta (Si/No) per decidere se prenotare un campo coperto o meno (compreso di specifiche di dimensione, sfondo trasperente, posizione).     
2. infine il metodo "_buttonBack_" per l'implementazione del bottone che permette al gestore di tornare alla schermata precedente.     

***

* Modifica Centro Panel:     
1. è stato estratto un metodo "_buttonSalvaModifiche_" che contiene il codice per il salvataggio delle modifiche effettuate dal gestore sul centro sportivo/campo (compreso di specifiche di dimensione, sfondo, colore, font, posizione).     
2. infine il metodo "_buttonBack_" per l'implementazione del bottone che permette al gestore di tornare alla schermata precedente.     

***

* Seleziona Campo Dialog:     
1. è stato estratto un metodo denominato "_buttonV_" contenente le istruzioni relative all'implementazione di un pulsante di conferma (compreso di specifiche di dimensione, sfondo, colore, font, posizione), utilizzato ad esempio nella visualizzazione delle prenotazioni.     

***

* Vedi Prenotazioni Gestore Panel:     
1. è stato estratto prima di tutto un metodo "_comboBoxCentri_" che raggruppa le istruzioni per la creazione di un menù a tendina che agevola la scelta del centro sportivo del quale il giocatore voglia visualizzarne le prenotazioni (compreso di specifiche di dimensione, font, posizione).     
2. analogamente è è stato estratto prima di tutto un metodo "_comboBoxCampi_" che raggruppa le istruzioni per la creazione di un menù a tendina per la scelta del campo d(compreso di specifiche di dimensione, font, posizione).     
3. infine è stato estratto un metodo denominato "_creazioneEtichette_" contenente il codice per la creazione ed aggiunta delle etichette riguardanti la durata della prenotazione, l'ora di inizio e di fine, ed il costo.     

***

* Vedi Prenotazioni Giocatore Panel:     
1. come di consueto è stato estratto il metodo "_buttonBack_" per il ritorno alla schermata precedente.     
2. successivamente è stato estratto un metodo "_creazioneHeader_" contenente le istruzioni per la creazione e riempimento dell'header di ogni pannello delle prenotazioni (compare ad esempio il giorno della prenotazione) con specifiche di dimensione, sfondo, bordi, font, ecc.     
3. di seguito sono presente 6 metodi estratti relativi alle restanti informazioni contenute nei pannelli delle prenotazioni:     
3.1: "_posizioneOrario_" raggruppa il codice relativo alla visualizzazione dell'orario di prenotazione (compreso di font, dimensione, posizione).    
3.2: "_posizioneLocalità_" raggruppa il codice relativo alla visualizzazione della località di prenotazione (compreso di font, dimensione, posizione).   
3.3: "_posizioneDurata_" raggruppa le istruzioni relative alla visualizzazione della durata della prenotazione (compreso di font, dimensione, posizione).    
3.4: "_posizioneTipologiaCampo_" raggruppa il codice relativo alla visualizzazione della tipologia del campo su cui è stata effettuata la prenotazione (compreso di font, dimensione, posizione).     
3.5: "_posizioneCosto_" raggruppa il codice relativo alla visualizzazione del costo per il campo (in base alla durata della prenotazione ed altre caratteristiche) su cui è stata effettuata la prenotazione (compreso di font, dimensione, posizione).     
3.6: "_barraVerticale_" che raggruppa le istruzioni all'implementazione di una barra verticale per la suddivisione dei dati precedenti all'interno del pannello singolo.     

***

* Dettagli Prenotazione Dialog:     
1. il primo metodo estratto è denominato "_buttonSalva_" che permette il salvataggio di eventuali modifiche effettuate su una prenotazione da parte di un giocatore (con specifiche di dimensione, posizione, colore, sfondo, font).    
2. il secondo metodo estratto è "_buttonBack_" per il ritorno alla schermata precedente.      

***

* Gestore Pagamenti:     
1. è stato estratto un metodo denominato "_timerTimeoutStart_" contenente le istruzioni relative alla gestione di un timer per il timeout in caso di pagamento fallito durante la prenotazione di un campo (in particolare avvia il timer solo una volta e dopo 3 secondi mostra una schermata di fallimento).     
2. analogamente è stato estratto un metodo "_timer3Seconds_" per la gestione di un timer che dopo 3 secondi chiude la finestra relativa al rimborso dell'utente.      

***

* Custom Message:    
1. viene estratto un metodo denominato "_buttonOK_" che raggruppa il codice relativo alla creazione ed aggiunta del bottone ok per la chiusura della finestra (con specifiche di dimensione, sfondo, posizione, font).     

***









    