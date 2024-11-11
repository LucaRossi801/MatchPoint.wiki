# MatchPoint
DOCUMENTAZIONE V. 1.0
## 1. Gestione del progetto
In questo capitolo vengono discussi i temi riguardanti la gestione del progetto, la divisione del lavoro negli sprint, e l'organizzazione del personale.  
Per la gestione del progetto si è adottato un approccio di tipo SCRUM per il quale vengono definiti diversi Sprint organizzati come segue:
### 1.1	Stesura del Project Plan (V.1.0)
02/11/2024-09/11/2024  
In questo Sprint la stesura del Project Plan è stata divisa in 3 parti e ognuna è stata assegnata a un componente del team differente, infine si collabora tutti al controllo finale per correggere eventuali refusi e rivedere degli aspetti alla luce di nuove idee.  Inoltre questo approccio permette almeno un doppio, se non triplo, controllo che garantisce un'alta qualità della documentazione.  Lo Sprint backlog era la creazione della prima versione del Project Plan presente anche in formato PDF, in modo tale che nella cartella "Documentazione" e poi "Versioni del Project Plan" si trovino tutte le versioni create.
### 1.2	Ingegneria dei requisiti e diagrammi UML
09/11/2024-16/11/2024  
In questo Sprint il team si è focalizzato principalmente sulla creazione di diagrammi UML, in particolare il diagramma delle classi, da cui poi si è sviluppata la parte lato codice, seguendo la Model Drive Architecture (MDA) secondo cui prima di effettuare qualsiasi modifica al codice, bisognerà modificare il modello. Abbiamo creato un diagramma delle classi UML utilizzando Papyrus su Eclipse per generare una prima bozza di codice Java da cui poi siamo partiti per sviluppare il codice completo. Ci siamo divisi le classi equamente, poi a turno abbiamo controllato il lavoro altrui per verificare la qualità di esso. Oltre al diagramma delle classi si sono sviluppati altri diagrammi:
- diagramma dei casi d'uso
- diagramma della macchina a stati su
- diagramma di sequenza su  
(La spiegazione dettagliata di essi verrà fornita nel capitolo 3.1).
Inoltre si sono spesi tempo ed energie nella stesura del file di testo "Documentazione", in particolare sono stati sviluppati i capitoli 1 ("Gestione del progetto") e 2 ("Requisiti") con i rispettivi sotto-capitoli.
### 1.3	Da continuare
17/11/2024 -   
    
   
È stato creato un diagramma delle classi UML utilizzando Papyrus su Eclipse per generare una prima bozza di codice Java da cui poi si è sviluppato il codice completo.  
L'organizzazione delle persone è stata effettuata seguendo il modello del team Agile, esso gestisce autonomamente il proprio lavoro durante lo Sprint, un ciclo di lavoro che dura solitamente tra 1 e 4 settimane, con l'obiettivo di raggiungere i risultati stabiliti nello Sprint Backlog. Il team ha ovviamente seguito sempre quelli che sono i principi cardine dell'Agile:
-	Individui e interazioni sopra processi e tools: molta importanza alle persone e a come la loro comunicazione si organizza, come un team è organizzato.  
-	Software funzionante sopra documentazione integrale.  
-	Collaborazione con il cliente sopra negoziazione del contratto: comunicazione tra colleghi, senza necessariamente formalizzare tutto.  
-	Rispondere ai cambiamenti sopra seguire un piano: rispondere al cambiamento seguendo un piano adatto.  


## 2.	Requisiti
In questo capitolo vengono introdotti i requisiti del progetto suddivisi in categorie
### 2.1 Requisiti funzionali   
Spiegazione funzioni utilizzate
### 2.2 Requisiti GUI   
Spiegazione interfaccia grafica e diagramma macchina stati GUI
### 2.3 Qualità che hanno guidato il progetto   
Lista di qualità che hanno guidato il progetto
## 3.	Design
Nel terzo capitolo viene illustrato il design del progetto: partendo dai diagrammi UML, passando per le misurazioni fino ai pattern di design; in questo modo sarà possibile spiegare ogni dettaglio di "MatchPoint"  
### 3.1 Descrizione design   
* Diagramma dei casi d'uso: 
Nel diagramma dei casi d’uso ci sono due tipologie di utenti: giocatori e gestori; tutti gli utenti possono effettuare la registrazione ed il login, mentre la prenotazione può essere effettuata (previo login) solo dai giocatori. I gestori, quando inseriscono un centro sportivo possono anche inserire un campo da gioco (sempre previo login). Visto che il sistema di pagamento non è integrato nel software (i giocatori pagano direttamente al centro sportivo in contanti o tramite pagamento elettronico) non è previsto un caso d’uso di pagamento.
L’annullamento di una prenotazione può avvenire entro massimo 24 ore dall’ora prenotata.  
* Diagramma macchina a stati sul funzionamento della prenotazione:  
Il primo stato effettivo dopo l'inizio è "Inizializzazione" in cui attende un'evento di prenotazione, una volta avviata l'evento fa spostare lo stato da "inizializzazione" a "creazione" che attende l'inserimento di tutte le informazioni necessarie, quali nome del campo, data e ora.
diagrammi UML e descrizione testuale di essi.
### 3.2 Misurazioni   
calcolo di complessità (es. McCabe e H.)
### 3.3 Design pattern
## 4.	Testing
## 5.	Manutenzione
