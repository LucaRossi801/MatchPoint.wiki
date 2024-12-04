# MatchPoint
DOCUMENTAZIONE V. 1.0
## 1. Gestione del progetto
In questo capitolo vengono discussi i temi riguardanti la gestione del progetto, la divisione del lavoro negli sprint, e l'organizzazione del personale.  
Per la gestione del progetto si è adottato un approccio di tipo SCRUM per il quale vengono definiti diversi Sprint organizzati come segue:
### 1.1	Stesura del Project Plan (V.1.0)
02/11/2024 - 09/11/2024  
In questo Sprint la stesura del Project Plan è stata divisa in 3 parti e ognuna è stata assegnata a un componente del team differente, infine si collabora tutti al controllo finale per correggere eventuali refusi e rivedere degli aspetti alla luce di nuove idee.  Inoltre questo approccio permette almeno un doppio, se non triplo, controllo che garantisce un'alta qualità della documentazione.  Lo Sprint backlog era la creazione della prima versione del Project Plan presente anche in formato PDF, in modo tale che nella cartella "Documentazione" e poi "Versioni del Project Plan" si trovino tutte le versioni create.
### 1.2	Stesura dei requisiti e diagrammi UML
09/11/2024 - 16/11/2024  
In questo Sprint il team si è focalizzato principalmente sulla creazione di diagrammi UML, in particolare il diagramma delle classi, da cui poi si è sviluppata la parte lato codice, seguendo la Model Drive Architecture (MDA) secondo cui, prima di effettuare qualsiasi modifica al codice, bisognerà modificare il modello. Abbiamo creato un diagramma delle classi UML utilizzando Papyrus su Eclipse per generare una prima bozza di codice Java da cui poi siamo partiti per sviluppare il codice completo. Ci siamo divisi le classi equamente, poi a turno abbiamo controllato il lavoro altrui per verificare la qualità di esso. Oltre al diagramma delle classi si sono sviluppati altri diagrammi:
- diagramma dei casi d'uso
- diagramma della macchina a stati sullo stato di prenotazione
- diagramma di sequenza su login e register   

(La spiegazione dettagliata di essi verrà fornita nel capitolo 3.1).   
  
Inoltre si sono spesi tempo ed energie, prima della fase di programmazione, nella stesura del file di testo "Documentazione", in particolare sono stati sviluppati i capitoli 1 ("Gestione del progetto") e 2 ("Requisiti") con i rispettivi sotto-capitoli. In più, come appena ribadito, il capitolo 3.1 è già in fase di scrittura dato che man mano che vengono creati i diagrammi essi vengono dettagliatamente documentati nel suddetto capitolo.
### 1.3 Bozza GUI e implementazione DB   
17/11/2024 - 24/11/2024   
In questo Sprint si sono dedicate molte energie per il perfezionamento dei primi due capitoli della documentazione, inoltre il team si è focalizzato molto sulla creazione di una prima bozza di interfaccia grafica: dopo aver scelto accuratamente il logo e lo sfondo dell'interfaccia è stata implementata una schermata di esso sfocata con la scritta "Clicca ovunque per continuare", una volta cliccato con il mouse la sfocatura scompare e al suo posto si presentano tre bottoni uno per il login e due per i due casi di registrazione (Gestore e Giocatore). In questa fase ci si è fermati fino all'inserimento dei dati nella fase di register e login con conseguente controllo della correttezza di essi. Per fare ciò il team di sviluppo ha deciso di utilizzare DB Browser for SQLite che ha permesso di avere un DataBase su cui affidarsi per le uniche operazioni implementate finora, ovvero login e register (maggiori dettagli sull'interfaccia grafica verranno forniti nel capitolo 2.2 ("Requisiti GUI").

### 1.4 Implementazione GUI   
25/11/2024 - 05/12/2024   
In questo sprint più lungo degli altri si ha lavorato moltissimo sull'interfaccia grafica e ovviamente sull'aggiunta, ove necessario, di metodi utili per il lato grafico. Il team non si è limitato a fare un'interfaccia basilare, ma ha investito molte energie per renderla quantomeno gradevole alla vista oltre a essere ovviamente funzionale. Sono state implementate tutte le funzionalità del software, ciononostante manca ancora un'ultima fase di verifica e l'inserimento di ulteriori vincoli per evitare lo svilupparsi di errori anomali.   
    
   
È stato creato un diagramma delle classi UML utilizzando Papyrus su Eclipse per generare una prima bozza di codice Java da cui poi si è sviluppato il codice completo.  
L'organizzazione delle persone è stata effettuata seguendo il modello del team Agile, esso gestisce autonomamente il proprio lavoro durante lo Sprint, un ciclo di lavoro che dura solitamente tra 1 e 4 settimane, con l'obiettivo di raggiungere i risultati stabiliti nello Sprint Backlog. Il team ha ovviamente seguito sempre quelli che sono i principi cardine dell'Agile:
-	Individui e interazioni sopra processi e tools: molta importanza alle persone e a come la loro comunicazione si organizza, come un team è organizzato.  
-	Software funzionante sopra documentazione integrale.  
-	Collaborazione con il cliente sopra negoziazione del contratto: comunicazione tra colleghi, senza necessariamente formalizzare tutto.  
-	Rispondere ai cambiamenti sopra seguire un piano: rispondere al cambiamento seguendo un piano adatto.  




## 2.	Requisiti
In questo capitolo vengono introdotti i requisiti del progetto suddivisi in categorie
### 2.1 Requisiti funzionali   
Spiegazione dei metodi utilizzati:
Metodi per GUI:
###  Classe **BackgroundPanel** 
*  Costruttore di BackgroundPanel:    
1. Come prima operazione, viene impostato il tema "_FlatLaf_", una delle cross platform open source _Look and Feel_ per Java Swing. Permette di ottenere un'interfaccia semplice, chiara ed elegante. I temi utilizzati in questo progetto sono (_FlatLaf_) _Light_ e (_FlatLaf_) _Dark_.    
2. Per la gestione delle varie viste viene creato un "Card Layout", attraverso il quale si possono mostrare i pannelli desiderati al momento opportuno.  
3. Vengono poi creati i pannelli per la gestione delle viste, in particolare: _homePanel, mainPanel, loginPanel, playerRegisterPanel, managerRegisterPanel_ ...... . Si aggiungono quindi i pannelli al "_Card Layout_" attraverso istruzioni del tipo: La vista principale viene direttamente mostrata.    
4. Viene impostato il layout della finestra:    
***
*  Metodo createHomePanel:   
Metodo privato.     
1. Viene inizialmente disegnata l'immagine sfocata che comparirà all'apertura dell'applicazione attraverso il comando     
2. Si procede col disegno della scritta "MATCHPOINT" in alto, centrata, con contorno nero; alla scritta viene applicato il font SanSerif grassetto a dimensione 100, vengono poi definite le misure, il colore del font e la bordatura nera della scritta.  
Sono state anche delle linee di codice per rendere l'ombra della scritta più visibile e per sfumare leggermente i colori.   
4. Successivamente viene implementata la scritta lampeggiante "Clicca ovunque per continuare" (impostata in maiuscolo) che chiede all'utente di eseguire l'azione riportata per accedere all'applicazione. Il font è "Montserrat", il colore è nero in grassetto:    
Si imposta quindi il timer di lampeggiamento della scritta a 800ms visibile e 200ms non visibile.

5. Viene caricata l'immagine sfocata e impostata come sfondo della finestra.                       
6. Si aggiunge il _mouseListener_ per il click del mouse da parte dell'utente, l'azione associata al listener è:     
  per mostrare la schermata principale dell'applicazione.                
   
***

* Metodo createMainPanel:     
Metodo privato e annidato con metodo paintComponent:   
1.   Si crea un pannello a griglia di tipo `GridBagLayout` per la gestione ottimale degli spazi. 
2.   Viene quindi disegnata l'immagine di sfondo (nitida) e visualizzata la scritta con il nome del programma (avente le medesime caratteristiche della precedente vista);    
             
3. All'interno del metodo principale viene caricata l'immagine di sfondo e viene impostato il GridBagLayout con alcuni vincoli di spazio e margini.
4. Si procede con l'implementazione dei 5 bottoni che determinano le azioni da eseguire nel programma. Viene inizialmente creato uno spazio vuoto, ottenuto grazie all'implementazione di un pannello invisibile (per distaccare il nome dell'applicazione dai pulsanti sottostanti).    
5.1: Andando in ordine, sulla prima riga del GridBagLayout, compaiono due bottoni, uno accanto all'altro: "_registerGiocatore_" e "_registerGestore_", che permettono la registrazione dei Giocatori e dei Gestori.
5.2: Passando alla riga successiva, è presente il bottone di "_login_", che permette il login sia ai giocatori che ai gestori (riconosciuti in base alle loro credenziali collegate nel Database).
5.3: Infine, nell'ultima riga, è presente il bottone "_Quit_", che permette all'utente di uscire dall'applicazione.  
Tutti i pulsanti sono implementati similmente tranne che per l'azione da eseguire al click e in alcuni il colore e la dimensione; su tutti è implementato il cambio del colore al passaggio del cursore. I pulsanti vengono creati ed aggiunti con questa tipologia di codice:  `
	
***

*  Metodo showPanel:    
Metodo statico protetto.    
1. Questo metodo statico permette di mostrare un pannello presente nel card layout dato il suo nome, è statico perchè può essere invocato da classi esterne a BackgroundPanel

***

*   Metodo createFlatButton:    
Metodo statico pubblico.    
1. Il metodo in questione comporta un aggiornamento dei pulsanti per renderli compatibili con il tema "_FlatLaf_". è statico perchè può essere invocato da classi esterne e BackgroundPanel. 
2. Viene anche aggiunto il _listener_ per i bottoni.      

***

### Classe **HomePage**      
* Metodo main:    
Metodo pubblico statico annodato con metodo run.    
Permette l'avvio dell'interfaccia utente.     

***

* Costruttore HomePage:    
Richiama metodo initialize.     

***

* Metodo initialize:    
Metodo pubblico.    
1. Verifica e carica l'icona dell'applicazione.    
2. Genera il BackgroundPanel.    

***

* Metodo createLoginPanel:    
Metodo privato.    
1. Permette la creazione del pannello di login.    

***

* Metodo createRegisterPanel:    
Metodo privato.     
1. Permette la creazione del pannello di registrazione. ????    

***    

### Classe **Register**     
* Metodo createRegisterPanel:     
Metodo protetto statico annidato a metodo paintComponent.    
Permette di generare un pannello per la registrazione dell'utente, con delle differenze se quest'ultimo ha il ruolo di "Gestore" o "Giocatore".   
Nel caso del gestore:             
1. Viene impostato lo sfondo e il GridBagLayout. Viene aggiunto il titolo "Registrazione Gestore" con specifiche di font, dimensione, colore. Avviene una connessione con il Database (tramite URL:  ``` String url = "jdbc:sqlite:src/main/java/dataBase/matchpointDB.db"; ``` ).        
2. Viene implementata una mappa per gestire e visualizzare le etichette ed i campi di input (```  Map<String, JComponent> fields = new HashMap<>(); ```  ):      
2.1: Sulla colonna di destra vengono generate le etichette, in ordine dall'alto al basso: "_Nome_", "_Cognome_", "_DataNascita_", "_Email_", "_Username_", "_Password_", "_Certificazione_", "_Competenze_".     
2.2: Sulla colonna di sinistra vengono generati i campi di input (JComponent InputField) che dovranno essere riempiti dal gestore con le rispettive informazioni. In particolare "_Password_" è un JPasswordField, mentre "_DataNascita_" è visualizzato come un calendario (preceduto da: "_Seleziona da calendario_"), realizzato con le seguenti istruzioni:     
Se invece l'utente a volersi registrare è un giocatore:     
1. Viene impostato lo sfondo e il GridBagLayout. Viene aggiunto il titolo "Registrazione Giocatore" con specifiche di font, dimensione, colore. Avviene una connessione con il Database (tramite URL:  ``` String url = "jdbc:sqlite:src/main/java/dataBase/matchpointDB.db"; ``` ).             
2. Viene implementata una mappa per gestire e visualizzare le etichette ed i campi di input (```  Map<String, JComponent> fields = new HashMap<>(); ```  ):     
2.1: Sulla colonna di destra vengono generate le etichette, in ordine dall'alto al basso: "_Nome_", "_Cognome_", "_DataNascita_", "_Email_", "_Username_", "_Password_", "_NomeSquadra_".    
2.2: Sulla colonna di sinistra vengono generati i campi di input (JComponent InputField) che dovranno essere riempiti dal gestore con le rispettive informazioni. In particolare "_Password_" è un JPasswordField, mentre "_DataNascita_" è visualizzato come un calendario (preceduto da: "Seleziona da calendario", stesse istruzioni utilizzate per il gestore).    
3. Successivamente, alla penultima riga del GridBagLayout è presente il pulsante "_Register_" (creato tramite metodo createFlatButton, con specifiche di colore, dimensione, font), che permette la lettura ed il salvataggio dei dati inseriti dall'utente all'interno del Database, consentendogli così di accedere alle funzionalità dell'applicazione. Per gli accessi futuri all'utente sarà chiaramente necessario effettuare solo il login. Inoltre:      
3.1: Vengono controllati i campi di input affinche non ce ne siano di vuoti (o erroneamente compilati). In caso di errore viene visualizzato il messaggio: "_Tutti i campi devono essere compilati!_" (restituisce _false_).          
3.2: Viene controllato se lo "_Username_" appena inserito sia già presente nel Database, in caso affermativo viene visualizzato il messaggio: "_Lo username 'Username' è già in uso!_" (restituisce _false_). Di seguito le relative istruzioni:     

4. Se la registrazion è andata a buon fine, comparirà a schermo il messaggio: "_Registrazione completata per il Gestore!_" oppure "_Registrazione completata per il Giocatore!_" (restituisce _true_). Altrimenti verrà visualizzato: "_Errore durante la registrazione_" (restituisce _false_).     
5. Infine, all'ultima riga è presente il bottone "_Back_", che permette all'utente di tornare alla schermata principale dell'applicazione (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

* Metodo createBackButton:     
Metodo protetto statico.        
1. Permette la creazione del bottone "_Back_" grazie a: createFlatButton. Vengono impostate specifiche di colore, dimensione, interazioni con il mouse.    
2. Una volta che l'utente ci interagisce, svuota i campi del login e apre la schermata principale dell'applicazione.    

***

* Metodo DateLabelFormatter:    
Metodo pubblico statico che estende JFormattedTextField.AbstractFormatter.     
1. Permette la formattazione dell'oggeto "_DataNascita_", dal formato: _yyyy-mm-dd_ (year-month-day) generato come stringa e poi convertito come oggetto Date, al formato: _dd-mm-yyyy_ (day-month-year).     

***

### Classe **Login**    
* Metodo createLoginPanel:    
Metodo protetto statico annidato con il metodo paintComponent.          
Questa metodo permette la generazione di un pannello di login per l'utente, dove quest'ultimo dovrà inserire username e password per accedere alle altre sezioni personali dell'applicazione.       
1. Viene impostato il GridBagLayout ed il titolo "_Login_" (con specifiche di font, dimensione e colore). Procedendo in ordine:      
2.1: Compaiono a schermo due etichette, dall'alto verso il basso: "_Username_", "_Password_".     
2.2: Vengono implementati i corrispettivi campi di testo da riempire con le informazioni dell'utente (JTextFiled per "_Username_" e JPasswordField per "_Password_").     
3. Alla penultima riga del GridBagLayout compare il pulsante "_Login_" che permette il login all'interno dell'applicazione. Una volta che l'utente interagisce con il bottone, vengono controllati i campi affinchè non siano vuoti, e viene richiamato il metodo ValidateCredentials che, accedendo al Database, controlla la corrispondenza dei dati inseriti con quelli registrati precedentemente.     
4. Se il login è effettuato correttamente, apparirà a schermo: "_Login effettuato con successo!_" e verrà mostrato di conseguenza il corrispettivo pannello a secondo che il ruolo dell'utente sia "_Gestore_" o "_Giocatore_" (il ruolo dell'utente viene ottenuto tramite il database). Al contrario, apparirà il messaggio di errore: "_Username o Password errati!_" e l'utente potrà inserire nuovamente i dati.    

5. Infine, all'ultima riga è presente il bottone "_Back_", che permette all'utente di tornare alla schermata principale dell'applicazione (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

* Metodo CheckEmptyFields:     
Metodo privato statico.         
1. Ottiene i campi del login e controlla se sono vuoti. In caso affermativo restituisce _false _e mostra:    
1.1: "_Il campo 'Username' non può essere vuoto!_".     
1.2: "_Il campo 'Password' non può essere vuoto!_".     
2. Altrimenti restituisce _true_.     

***

* Metodo resetFields:     
Metodo pubblico statico.     
1. Permette di svuotare i campi di login e/o password (a meno che non siano già vuoti).     

***

* Metodo CreateBackButton:     
Metodo protetto statico.        
1. Permette la creazione del bottone "_Back_" grazie a: createFlatButton. Vengono impostate specifiche di colore, dimensione, interazioni con il mouse.    
2. Una volta che l'utente ci interagisce, svuota i campi del login e apre la schermata principale dell'applicazione.     

***

* Costruttore Login:     
1. Esegue il login (e aggiorna ModificaCentroPanel):       
      

***

* Metodo ValidateCredentials:     
Metodo privato statico.    
1. Permette l'accesso al Database controllando che i campi inseriti dall'utente all'interno del pannello di login corrispondano a quelli già presenti (nel Database). In particolare: 
1.1: Si connette al Database utilizzando l'url.    
1.2: Con una query cerca se esistono i dati inseriti dall'utente. Ritorna _true_ se esiste almeno un risultato. Ritorna _false _se le credenziali non sono valide o c'è stato un errore di connessione con il Database.    

***

    
###  Classe **CreateGestorePanel**      
* Costruttore di CreateGestorePanel:     
1. Permette la creazione di un pannello per l'interazione da parte del gestore con l'appicazione.      
2. Per prima cosa viene caricata l'immagine di sfondo sul pannello e viene impostato il GridBagLayout con i relativi vincoli di spazio e margini.     
3. Successivamente vengono implementati i 4 pulsanti che determinano le azioni possibili da svolgere nel programma.        
3.1: Andando in ordine, sulla prima riga del GridBagLayout, compare il bottone "_Inserisci Centro_", che permette al gestore di inserire un nuovo centro sportivo sull'applicazione (viene inoltre aggiunta l'icona del pulsante con diverse specifiche).     
3.2: Passando alla riga successiva, è presente il bottone "_Modifica Centro_", che permette la modifica e/o la cancellazione di un determinato centro sportivo già inserito nell'applicazione (viene aggiunta l'icona del pulsante con diverse specifiche).     
3.3: Procedendo alla prossima riga è presente il bottone "_Vedi Prenotazioni_", che permette al gestore di monitorare le prenotazioni ai centri sportivi che ha precedentemente inserito (viene aggiunta l'icona del pulsante con diverse specifiche).       
3.4: Infine, l'ultimo bottone presente è il "_Back_", che permette al gestore di tornare alla schermata precedente di login (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***
* Metodo caricaIcona:    
Metodo privato.     
1. Metodo privato che permette il ridimensionamento ad icona dell'immagine il cui percorso è stato passato come parametro.
2. Ritorna la nuova immagine ridimensionata.    

***

*Metodo paintComponent:     
1. Metodo protected (l'accesso ai dati può avvenire solo dalle classi all'interno dello stesso pacchetto e dalle sottoclassi presenti nel pacchetto stesso), che permette il disegnamento dell'immagine??

***

###  Classe **CreateGiocatorePanel**
* Costruttore CreateGiocatorePanel:    
1. Permette la creazione di un pannello per l'interazione del giocatore con l'applicazione.     
2. Viene inizialmente caricata l'immagine di sfondo sul pannello e viene impostato il GridBagLayout con i relativi vincoli di spazio e margini.     
3. Successivamente vengono implementati 3 pulsanti, andando in ordine:     
3.1: Sulla prima riga del GridBagLayout è presente il pulsante "_Prenota_" che permette al giocatore di prenotare uno o più campi tra quelli disponibili (viene inoltre aggiunta l'icona del pulsante con diverse specifiche).     
3.2: Successivamente si trova il pulsante "_Vedi Prenotazioni_", che consente al giocatore di controllare e monitorare la sue prenotazioni ai campi sportivi (viene inoltre aggiunta l'icona del pulsante con diverse specifiche).          
3.3: Infine, sull'ultima riga si trova il pulsante "_Back_" che permette al giocatore di tornare alla schermata di login (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

*Metodo paintComponent:     
1. Metodo protected (l'accesso ai dati può avvenire solo dalle classi all'interno dello stesso pacchetto e dalle sottoclassi presenti nel pacchetto stesso), che permette il disegnamento dell'immagine??     

***

### Classe **InserisciCentroPanel**:    
* Costruttore InserisciCentroPanel:    
1. Garantisce l'implementazione di un pannello per l'inserimento dei dati relativi ad un centro sportivo e/o di un campo sportivo da parte del gestore. 
2. Viene inizialmente caricata l'immagine di sfondo sul pannello e viene impostato il GridBagLayout con i relativi vincoli di spazio e margini. Viene poi caricato il titolo ("_Inserisci Centro_").    
3. Successivamente il pannello si divide in due colonne:    
3.1: A sinistra sono presenti 3 etichette che indicano l'input che il gestore dovrà inserire, dall'alto verso il basso: "_NomeCentro_", "_Provincia_", "_Comune_".      
3.2: Sulla destra vengono invece creati i rispettivi campi di testo (JTextField) che verranno riempiti dalle informazioni inserite dal gestore.     
4. Per salvare le informazioni inserite, e di conseguenza il centro sportivo nel suo insieme, il gestore dovrà premere il pulsante "_Inserisci Centro_", situato alla penultima riga del GridBagLayout. All'interazione con quest'ultimo, verranno recuperati i dati inseriti dal gestore e verranno inseriti nel Database. Inoltre è presente un controllo che verifica che tutti i campi siano stati compilati:       
 In caso di inserimento corretto, apparirà a schermo: "Centro inserito correttamente!".    
5. Nel caso in cui il gestore voglia inserire uno o più un campi sportivi, è presente il bottone "_Inserisci Campo_". Una volta interagito con quest'ultimo, comparirà a schermo una finestra dove:     
5.1: Sulla sinistra sono presenti 5 etichette, dall'alto verso il basso: "_Tipologia Campo_", "_CostoOraNotturna_", "_CostoOraDiurna_", "_Lunghezza_", "_Larghezza_".           
5.2: Sulla destra i rispettivi campi di testo nei quali il gestore dovrà digitare le informazioni del campo sportivo che vorrà aggiungere al Database, tranne nel caso di "_Tipologia Campo_". Questo campo è infatti implementato come un menù a tendina dove il gestore può selezionare tra diverse opzioni, quali: "_calcioA5_", "_calcioA7_", "_calcioA9_", "_calcioA11_", "_basket_", "_tennis_", "_padel_", "_volley_", "_golf_" e "_badminton_".     
5.3: Al dì sotto è inoltre presente un tasto d'opzione (sì/no) con cui il gestore può interagire per confermare se il campo sia "_Coperto_" o meno.     
5.4: Infine il gestore può salvare il campo interagendo con il pulsante "_Salva_", situato all'ultima riga.      
5.5: Nel caso in cui il gestore voglia uscire dalla finestra, è possibile premere il pulsante di uscita "_X_" situato nell'angolo in alto a destra.    
6. I campi salvati verranno visualizzati all'interno di un'area sottostante al pulsante "_Aggiungi Campo_" (Jscrollpane con all'interno un pannello chiamato "riepilogoPanel"). Questo permettere la corretta visualizzazione dei campi (soprattutto se sono più di uno), lo scorrimento dei suoi contenuti tramite una barra di scorrimento e la loro eliminazione (specifiche varie dello scroll pane e della barra di scorrimento sono poi definite).     
7. Infine, all'ultima riga del pannello intitolato "_Inserisci Centro_", è presente il bottone "_Back_" che consente al gestore di tornare alla schermata precedente (vengono poi implementate delle specifiche riguardanti colore, dimensioni, ed interazioni con il bottone).     

***

* Metodo paintComponent:     
1. Metodo protected (l'accesso ai dati può avvenire solo dalle classi all'interno dello stesso pacchetto e dalle sottoclassi presenti nel pacchetto stesso), che permette il disegnamento dell'immagine??     

***

### Classe **ModificaCentroPanel**:     
* Costruttore ModificaCentroPanel:     
1. Permette al gestore di effettuare una sequenza di operazioni dopo aver selezionato un centro sportivo precedente inserito in applicazione, andando in ordine:     
1.1: Modificare i campi del centro sportivo.     
1.2: Aggiungere uno o più campi al centro sportivo.     
1.3: Eliminare il centro sportivo selezionato.     
1.4: Salvare le modifiche effettuato.     
1.5: Tornare alla schermata precedente.             
2. Viene inizializzato l'ID utente dalla sessione.
3. Viene generato un nuovo pannello superiore (denominato "selezionePanel") con specifiche di colore e layout, contenente:      
3.1: un'etichetta "Seleziona Centro".     
3.2: Un JComboBox ("CentriComboBox"), ovvero un menù a tendina che permette al gestore di selezionare il centro sportivo già inserito che vorrebbe successivamente modificare.      
4. Successivamente si imposta il GridBagLayout per visualizzare i dati relativi al centro sportivo selezionato:    
4.1: Vengono implementate 3 etichette (che corrispondono a quelle presenti nel pannello di inserimento del centro sportivo), in ordine: "_Nome_", "_Provincia_", "_Comune_".    
4.2: Viene impostato un campo di testo dove comparirà il "_Nome_" del centro sportivo.     
4.3: Vengono implementate due ComboBox dove verranno visualizzate la "_Provincia_" e il "_Comune_" del determinato centro sportivo selezionato.     
5. Vengono aggiunti 5 pulsanti al GridBagLayout, in ordine:     
5.1: Viene implementato il pulsante "_Modifica Campi_", che permette di modificare un campo sportivo appartenente al centro sportivo precedentemente selezionato.        
5.2: "_Aggiungi Campo_", per aggiungere un nuovo campo al centro sportivo precedentemente selezionato.         
5.3: "_Elimina Centro Selezionato_", per eliminare dal Database il centro selezionato.      
5.4: "_Salva Modifiche_", per salvare tutte le operazioni effettuate su questo pannello.     
5.5: "_Back_", per tornare alla schermata precedente (Pannello del gestore).     

***

* Metodo CaricaCentriGestiti:    
Metodo privato.     
1. Controlla se l'utente è loggato.     
2.1: Se l'utente è loggato, ottiene i centri sportivi gestiti da quest'ultimo (e richiama il metodo per aggiornare i dati del centro).          
2.2: Se il gestore non è loggato e/o se non ha ancora inserito centri sportivi, viene mostrato un corrispettivo messaggio di errore.     

***

* Metodo AggiornaDettagliCentro:     
Metodo privato.    
1. Permette l'aggiornamento dei dati del centro sportivo selezionato dal gestore.    

***


* Metodo modificaCampi:    
Metodo privato.  
1. Verifica se il centro ha dei campi già associati. In caso negativo, verrà visualizzato un messaggio: "Nessun campo disponibile per il centro selezionato".     
2. Altrimenti, verrà caricato il pannello per la modifica dei campi del centro sportivo selezionato.       

***

* Metodo eliminaCentro:     
Metodo privato.    
1. Permette l'eliminazione del centro sportivo selezionato dal gestore.    
2. Ottiene il nome del centro sportivo dalla ComboBox, e chiede conferma all'utente se voglia procedere all'eliminazione del suddetto centro sportivo.     
3. In caso di risposta affermativa, elimina il centro (dal Database e quindi anche dall'applicazione) e verrà visualizzato il messaggio "Centro eliminato con successo" (viene inoltre eseguito un controllo sulla selezione del centro nella ComboBox. Se l'utente non avrà selezionato il centro e procederà con l'eliminazione, verrà visualizzato il messaggio di errore: "Nessun centro selezionato").      
4. Altrimenti l'utente rimarrà sul pannello.     

***

* Metodo SalvaModifiche:     
Metodo privato.    
1. Permette il salvataggio delle modifiche effettuate su un determinato centro sportivo precedentemente selezionato, e/o il salvataggio dell'inserimento di un nuovo campo, modificando di conseguenza anche i dati all'interno del Database.     
1.1: Se le modifiche saranno effettuate con successo, comparirà un messaggio di conferma: "_Modifiche salvate con successo!_" e/o "_Campo inserito con successo!_".         
1.2: Al contrario, verrà visualizzato a schermo: "_Errore nel salvataggio delle modifiche_".      

***

* Metodo caricaProvincieEComuni:     
Metodo privato.    
1. Questo metodo permette il caricamento delle "Provincie" e dei "Comuni" all'interno dei due rispettivi ComboBox.    
2. Viene generata una mappa con delle stringhe ed una lista di stringhe. Viene letto un file dove sono presenti tutte le provincie e i comuni.    
3. Vengono visualizzate le provincie ed i comuni nei ComboBox.     

***

* Metodo aggiornaComuni:     
Metodo privato.     
1. Permette il filtraggio e la visualizzazione dei comuni in base alla provincia del centro sportivo selezionato.    

***

### Classe **AggiungiCampoDialog**:      
* Costruttore AggiungiCampoDialog:     
Permette la creazione di una finestra per l'aggiunta di un campo (con tutte le relative informazioni) al centro sportivo selezionato precedentemente.     
1. Viene impostato il GridBagLayout.      
2. Sulla colonna di sinistra sono presenti le diverse etichette: "_Tipologia Campo_", "_Costo Ora Notturna_", "_Costo Ora Diurna_", "_Lunghezza_", "_Larghezza_".    
3. Sulla colonna di destra vengono implementati i relativi campi di testo che il gestore dovrà compilare. In particolare, per la "_Tipologia Campo_", viene implementata una ComboBox dalla quale selezionare tra le diverse opzioni: "_CalcioA5_", "_CalcioA7_", "_CalcioA9_", "_CalcioA11_", "_Basket_", "_Tennis_", "_Padel_", "_Volley_", "_Golf_", "_Badminton_".    
4. Viene generato uno switch per l'opzione (campo) "_Coperto_" (preceduto dalla relativa etichetta).    
5. Infine, sull'ultima riga del GridBagLayout, è presente il pulsante "_Salva_", che permette il salvataggio delle modifiche, e  di conseguenza l'aggiunta di un nuovo campo nel Database.   
6. È inoltre presente un bottone "_X_" nell'angolo in alto a destra per permettere al gestore di uscire dalla finestra quando meglio preferisce.          

***

### Classe **OutlinedLabel**     
* Costruttore OutlinedLabel:    
Metodo per impostare le specifiche di colore alle scritte (sopratutto titoli).    
1. Viene impostato come font: "Montserrat", in grassetto, con dimensione: 20.    
2. Il colore sia del testo che del contorno viene impostato in base al parametro passato in questo metodo (che è anch'esso un colore).    

***

* Metodo paintComponent:    
Metodo protetto.     
1. Metodo utilizzato per disegnare il testo e il bordo.    

***

### Classe **ModificaCampoPanel**      
* Costruttore ModificaCampoPanel:     
Permette la modifica o l'eliminazione di un campo appartenente al centro sportivo selezionato nel pannello precedente.     
1. Viene caricata l'immagine di sfondo ed impostato il layout GridBagLayout.          
2. Viene generato un pannello superiore (con specifiche di dimensione e colore) contenente:     
2.1: Una etichetta "_Seleziona Campo:_".     
2.2: Una ComboBox dove vengono visualizzati i nomi dei campi relativi al centro sportivo selezionato precedentemente.    
3. Successivamente vengono visualizzati i dati del campo selezionato:           
3.1: Vengono implementate 5 etichette, in ordine: "_Tipologia_", "_Costo Ora Notturna_", "_Costo Ora Diurna_", "_Lunghezza_", "_Larghezza_".     
3.2: Vengono implementate 4 campi di testo dove vengono raffigurate le corrispondenti informazioni. Per "_Tipologia_", viene implementata invece una ComboBox con diverse possibilità di scelta, quali: "_CalcioA5_", "_CalcioA7_", "_CalcioA9_", "_CalcioA11_", "_Basket_", "_Tennis_", "_Padel_", "_Volley_", "_Golf_", "_Badminton_".     
3.3: Viene generato uno switch per l'opzione (campo) coperto (preceduta dalla relativa etichetta "_Coperto_").     
4. Vengono poi generati 3 bottoni sulle ultime 3 righe del GridBagLayout, rispettivamente:     
4.1: "_Elimina Campo selezionato_", che permette l'eliminazione del campo selezionato nella ComboBox.    
4.2: "_Salva Modifiche_", che garantisce il salvataggio (nel Database) di tutte le modifiche effettuate nel pannello.     
4.3: "_Back_", che permette di tornare alla schermata precedente (SelezionaCentroPanel).     

***

* Metodo creaCampo:     
Metodo privato.     
Permette la creazione di un campo (utilizzando la classe OutlinedLabel per le specifiche grafiche).    

***

* Metodo caricaCampi:     
Metodo privato.     
Permette il caricamento dei campi relativi al centro sportivo selezionato.     
1. Recupera i campi associati dal Database.     
2. Controlla se ci sono effettivamente dei campi associati. Altrimenti, viene visualizzato a schermo: "_Nessun campo trovato per il centro selezionato_".     

***

* Metodo aggiornaComboBox:     
Metodo privato.     
Permette l'effettiva aggiunta dei campi nel menù a tendina.    
1. Svuota la ComboBox.    
2. Aggiunge i campi alla ComboBox.     

***

* Metodo aggiornaDettagliCampo:    
Metodo privato.    
Permette l'effettivo aggiornamento dei dati relativi al campo (aggiorna anche lo switch per l'attributo "_Coperto_").     

***

* Metodo eliminaCampo:     
Metodo privato.     
Permette l'eliminazione del campo selezionato nella ComboBox (dal Database  di conseguenza dall'applicazione). Se l'eliminazione è andata a buon fine, comparirà a schermo: "_Campo eliminato correttamente!_", altrimenti: "__Errore nell'eliminazione del campo__".      

***

* Metodo salvaModificheCampo:     
Metodo privato.    
Permette l'aggiornamento delle modifiche eseguite ai dati relativi al campo selezionato e il loro salvataggio nel Database. In caso di esecuzione positiva, apparirà a schermo: "_Modifiche salvate con successo_", altrimenti: "_Errore nel salvataggio delle modifiche_".     

***

### Classe **VediPrenotazioniGestorePanel** 
Classe nidificata con classe "ModernScrollBarUI".         
* Costruttore VediPrenotazioniGestorePanel:    
Permette al gestore di controllare le prenotazioni effettuate ai campi inseriti in applicazione.    
1. Viene caricata l'immagine di sfondo ed impostato il GridBagLayout.    
2. Viene generato un pannello superiore contenente:     
2.1: 2 etichette, ordinatamente: "_Seleziona Centro Sportivo:_" e "_Seleziona Campo:_" (precedute da due immagini esplicative).     
2.2: 2 menù a tendina (ComboBox) per la selezione del centro sportivo e/o del campo, affinché il gestore possa controllare le prenotazioni relative.    
3. Successivamente viene implementata un'area per la visualizzazione delle prenotazioni (JTextArea + JScollPane), intitolata: "_Prenotazioni giorno per giorno_". Sono definite la specifiche di dimensione, colore, sfondo per quest'area del pannello.    
4. Infine, sull'ultima riga del GridBagLayout è presente il bottone "_Back_", che permette al gestore di tornare alla schermata precedente (e vengono di conseguenza svuotate le selezioni svolte).     

***

* Metodo loadScaledIcon:    
Metodo privato.    
Permette il corretto caricamento e formattazione delle immagini (icone) poste prima delle due ComboBox.       

* Classe annidata "ModernScrollBarUI":     
Permette la personalizzazione della sbarra di scorrimento presente nel JScrollPane (per la visualizzazione delle prenotazioni).    

***

* Metodo caricaCentriSportivi:     
Metodo privato.     
Permette il caricamento all'interno della ComboBox dei centri sportivi precedentemente inseriti in applicazione dal gestore (ottenendoli dal Database grazia all'ID del gestore).     

***

* Metodo aggiornaCampi:    
Metodo privato.    
Permette il caricamento all'interno della ComboBox dei campi precedentemente inseriti in applicazione dal gestore (ottenendoli dal Database grazie all'ID del gestore).    

***

*  Metodo aggiornaPrenotazioni:    
Metodo privato.    
Permette la corretta visualizzazione delle prenotazioni all'interno dello JScrollPane.    
1. Vengono recuperate la selezioni (centro sportivo e campo) effettuate dal gestore nei menù a tendina.    
2. Vengono recuperate dal Database le prenotazioni relative al campo (grazie all'ID del centro e alla selezione del campo).    
3. Se non sono presenti prenotazioni, apparirà a schermo: "_Nessuna prenotazione per questo campo_".    
4. Altrimenti, verranno visualizzate le diverse prenotazioni, ognuno rappresentata con un proprio pannello separato dalle altre:    
4.1: Viene indicata la data di prenotazione (giorno in cui si presenta il giocatore al campo) preceduta dall'etichetta: "_Prenotazione per il giorno:_". Sono ordinate in ordine decrescente, a partire dalla più recente.    
4.2: Vengono visualizzati i dati della prenotazione, in ordine: "_Orario_", "_Durata_", "_Costo_".    
4.3: (Se sono presenti più prenotazioni per lo stesso giorno, vengono visualizzate nello stesso pannello).    
5. Infine, sull'ultima riga del GridBagLayout è presente il bottone "_Back_", che permette al gestore di tornare alla schermata precedente (e vengono di conseguenza svuotate le selezioni svolte).     

***

* Metodo creaCardPrenotazione:     
Metodo privato.     
Permette la creazione di un pannello per la rappresentazione delle prenotazioni all'interno del pannello a scorrimento.     
1. Vengono recuperati i dati dal Database della/delle prenotazioni relative al campo selezionato.     
2. Viene generato il pannello (con specifiche di sfondo, dimensione, linee separatrici) e viene impostato il CardLayout.     
3. Vengono inseriti nel pannello i dati della prenotazione ("_Orario_", "_Durata_", "_Costo_").     

***

* Metodo RaggruppaPrenotazioniPerGiorno:     
Metodo privato.    
Permette il raggruppamento delle prenotazioni giorno per giorno (definendo una mappa di: _Stringhe_, _Lista di prenotazioni_).     

***

* Metodo paintComponent:      
Metodo protetto.     
Permette l'effettivo disegno dello sfondo e del pannello di scorrimento.      
  
***

### Classe **InserisciPrenotazionePanel**     
* Costruttore InserisciPrenotazionePanel:    
Permette la generazione di un pannello dedicato al giocatore, dove quest'ultimo è in grado di effettuare una (o più) prenotazioni ad uno (o più) campi sportivi.     
1. Viene caricata l'immagine di sfondo e viene impostato il GridBagLayout.    
2. Viene inserito il titolo: "Inserisci Prenotazione".     
3. Vengono implementati due bottoni, in ordine:    
3.1: sulla seconda riga del GridBagLayout, compare il bottone "_Seleziona Centro_", che permette al giocatore di selezionare il centro sportivo sul quale effettuare la prenotazione.    
3.2: sulla terza riga, compare il pulsante "_Seleziona Campo_", che permette la selezione di un campo tra quelli appartenenti al centro sportivo precedentemente selezionato.    
4. Successivamente sono implementate 3 etichette, ordinatamente: "_Data:_", "_Ora Inizio:_", "_Ora Fine:_".
5. Per inserire i dati della prenotazione vengono generati:    
5.1: un date picker per l'attributo "_Data_".    
5.2: due spinner per gli attributi "_Ora Inizio_" ed "_Ora Fine_".    
6. Successivamente, alla penultima riga del GridBagLayout, si trova il bottone "_Riepilogo_", che consente al giocatore di visualizzare un riassunto della prenotazione. Questo gli permette di controllare le informazioni inserite e se necessario modificarle.    
7. Infine, all'ultima riga, è presente il pulsante "_Back_", che permette al giocatore di tornare alla schermata precedente.     

***

* Metodo ApriSelezioneCentroDialog:     
Metodo privato.    
Permette l'apertura della finestra per la selezione dei centri sportivi sui quali effettuare la prenotazione.     
1. Vengono caricate le provincie ed i comuni ed inserite all'interno del menù a tendina.     
2. Per ogni provincia selezionata, vengono visualizzati i centri sportivi memorizzati in applicazione.   

***

* Metodo ApriSelezioneCampoDialog:   
Metodo privato.    
Permette l'apertura della finestra per la selezione del campo sul quale effettuare la prenotazione (appaiono i campi appartenenti al centro sportivo selezionato inizialmente).    
1. Viene recuperato l'ID del centro sportivo dal Database.    
2. Vengono recuperati i campi appartenenti al centro sportivo dal Database.   
3. Visualizza il campo/i selezionabili.    
4. Il giocatore può uscire dalla finestra dopo la selezione con il pulsante "_Chiudi_", o con il pulsante "_X_" in alto a destra.    

***

* Metodo mostraRiepilogo:     
Metodo privato.     
Permette l'apertura della finestra di riepilogo dei dati della prenotazione.      
1. Visualizza i dati della prenotazione appena inseriti, ordinatamente: "_Centro:_", "_Campo:_", "_Data:_".      
2. Il giocatore può uscire dalla finestra premendo il bottone "_OK_".      

***

* Metodo CreateCustomSpinner:     
Metodo privato.      
Permette la generazione dei due spinner per la scelta dell'orario di inizio e di fine della prenotazione del campo.      

***

### Classe **SelezionaDialog**      
* Costruttore SelezionaDialog:     
Permette l'implementazione di una finestra tramite la quale il giocatore può selezionare il centro sportivo a partire dalla provincia.     
1. Viene impostato il titolo della finestra e le dimensioni. Viene implementato il bottone "_X_" in alto a destra per l'uscita dalla finestra.          
2. Vengono lette le provincie dal file CSV.     
3. Vengono caricate le provincie in un ComboBox (e viene impostata la provincia iniziale per evitare che il ComboBox sia vuoto).     
4. Viene generato un pannello intermedio contenente un JScrollPane per la visualizzazione dei centri sportivi.    
5. Viene generato un pannello inferiore dove è presente il pulsante "_Chiudi_", che permette al giocatore di uscire dalla finestra.      

***

* Metodo aggiornaCentriPanel:      
Metodo privato.      
Permette l'implementazione di un panello per ogni singolo centro sportivo selezionabile (all'interno dello pannello a scorrimento).     
1. Vengono definite della specifiche di dimensione del pannello (variabile in larghezza, fisse in altezza), margini, allineamenti.     
2. Compare il nome del campo e viene creato un bottone "_V_" per ogni singolo pannello (del centro sportivo) selezionabile, l'interazione conferma la scelta e torna alla schermata precedente.      

***

### Classe **SelezionaCampoDialog**     
* Costruttore SelezionaCampoDialog:     
Permette l'implementazione di una finestra per la selezione del campo (appaiono solo i campi appartenenti al centro sportivo inizialmente selezionato).    
1. Viene impostato il titolo della finestra e le dimensioni. Viene implementato il bottone "_X_" in alto a destra per l'uscita dalla finestra.     
2. Viene generato un pannello superiore contenente un JScollPane per la lista dei campi.     
3. Viene generato un pannello per ogni campo (con un'etichetta: "_NomeCampo (dimensione x dimensione)_") e viene creato un bottone "_V_" per ogni singolo pannello (del campo) selezionabile, l'interazione conferma la scelta e torna alla schermata precedente.      
4. Viene generato un pannello inferiore contenente un bottone "_Chiudi_", per chiudere la finestra.     

***

### Classe **CustomMessage**     
* Metodo show:    
Metodo pubblico statico.     
Permette l'implementazione di una finestra di messaggio che compare dopo aver eseguito correttamente e con successo diverse azioni, quali: registrazione, login, ecc.      
1. Vengono impostate specifiche per la finestra, come: dimensione della finestra, colore di sfondo della finestra (verde per successo, rosso per fallimento), finestra sempre in primo piano (sempre visibile sul resto delle finestre), logo (corrispondente al logo dell'applicazione).         
2. Il messaggio varia a seconda del metodo da cui viene richiamata. Ad esempio, nel caso di effettuazione corretta del login, apparirà a schermo: "_Login effettuato con successo!_".     
      
3. Viene poi generato un pannello trasparente (per adattarsi al colore dello sfondo) sui cui è centrato un bottone "_OK_", che una volta premuto permette di proseguire nell'utilizzo dell'applicazione (sono definite poi varie specifiche per il pulsante).     

***


### 2.2 Requisiti GUI
Spiegazione interfaccia grafica e diagramma macchina stati GUI   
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
- **Bottoni**:     
Successivamente alla scelta del titolo, il team si è concentrato sulla grafica da applicare ai bottoni per il login e per la registrazione. Dopo svariati tentativi, il team ha ottenuto una serie di specifiche grafiche che si trovavano in sintonia sia con lo sfondo che con gli altri elementi dei diversi pannelli. Per questa motivazione, si è deciso di creare una classe apposita per lo stile dei pulsanti, in modo che potesse essere utilizzata (richiamata) per la maggior parte dei bottoni implementati in applicazione. Innanzitutto, si è passati da una forma rettangolare ad una con gli angoli arrotondati, ciò ha reso il tutto più grazioso e di bell'aspetto. Sono state poi impostate delle misure precise per la dimensione dei pulsanti (raramente variano all'interno dell'applicazione). Seguentemente si è passati all'impostazione del colore di sfondo, il team ha optato per un verde-acqua, molto simile a quello del titolo e con diversi richiami ai colori principali dello sfondo. Il passo successivo sono state le specifiche grafiche delle scritte all'interno. Il font utilizzato è: _Arial_, applicato in grassetto, con dimensione pari a 22 pixel. Il colore della scritta è un bianco-verde pallido, in questo modo il testo risulta leggibile facilmente e chiaramente. Infine, per rendere le schermate più dinamiche ed interattive, la squadra ha preso la decisione di cambiare il colore di sfondo del bottone al passaggio del mouse (effetto _hover_); si passa infatti ad un verde-acqua più scuro. Per terminare, al passaggio del mouse, viene inoltre rimosso il rendering del bordo del pulsante (che generalmente compare al click).

- **schermata login**   
- **schermata register**   
schermata register giocatore e gestore   
### 2.3 Qualità che hanno guidato il progetto   
Lista di qualità che hanno guidato il progetto
## 3.	Design
Nel terzo capitolo viene illustrato il design del progetto: partendo dai diagrammi UML, passando per le misurazioni fino ai pattern di design; in questo modo sarà possibile spiegare ogni dettaglio di "MatchPoint"  
### 3.1 Descrizione design   
* Diagramma dei casi d'uso    
Nel diagramma dei casi d’uso ci sono due tipologie di utenti: giocatori e gestori; tutti gli utenti possono effettuare la registrazione ed il login, mentre la prenotazione può essere effettuata (previo login) solo dai giocatori. I gestori, quando inseriscono un centro sportivo possono anche inserire un campo da gioco (sempre previo login). Visto che il sistema di pagamento non è integrato nel software (i giocatori pagano direttamente al centro sportivo in contanti o tramite pagamento elettronico) non è previsto un caso d’uso di pagamento.
L’annullamento di una prenotazione può avvenire entro massimo 24 ore dall’ora prenotata.  
* Diagramma macchina a stati sul funzionamento della prenotazione  
Il primo stato effettivo dopo l'inizio è "Inizializzazione" in cui attende un'evento di prenotazione, una volta avviata l'evento cambia lo stato da "inizializzazione" a "creazione" che chiede l'inserimento di tutte le informazioni necessarie, quali nome del campo, data e ora. Se l'utente avrà inserito tutte le informazioni richieste la prenotazione andrà a "InAttesaDiConferma" in cui il software controlla la disponibilità del campo alle rispettive richieste dell'utente, se esso risulta occupato lo stato della prenotazione tornerà su "Creazione" in cui verrà richiesto nuovamente di inserire una nuova data e ora o un nuovo campo. Se, invece, il Software rileva che il campo è libero lo stato della prenotazione diventa "Pagamento" in cui si richiede all'utente di effettuare il pagamento, se viene rifiutato il metodo di pagamento all'utente restano ancora due tentativi al termine dei quali la prenotazione va in "Cancellazione" e viene annullata. La stessa sorte spetta all'utente che dopo 30s non ha ancora effettuato nessun pagamento. Se invece il pagamento va a buon fine lo stato della prenotazione va in "Confermata", ora l'utente ha la possibilità di modificare la prenotazione e quindi si sposterà nello stato "InModifica", il quale se rileverà cambiamenti nella Prenotazione si sposterà in "InAttesaDiConferma". Qualora l'utente decida infine di non cambiare la prenotazione lo stato ritornerà su "Confermata". Se l'utente, una volta confermata la prenotazione, decidesse di cancellarla dovrebbe andare nello stato "InModifica" e comunicare la cancellazione che può avvenire fino a massimo ventiquattro ore prima dell'orario della prenotazione. All'orario di conclusione della prenotazione lo stato della prenotazione va in "Completata".
diagrammi UML e descrizione testuale di essi.
* Diagramma di sequenza  
Nel diagramma di sequenza i partner di interazione (linee di vita) sono "_Giocatore_", "_Gestore_", "_Campo_", "_Centro_ _Sportivo_", "_System_", "_Database_".
Il primo evento è il Log in del "Gestore", effettuato tramite un _loop_ (che deve essere eseguito almeno una volta) dove si richiede lo username e la password. Nel caso di inserimento errato dei due dati, è possibile il loro reinserimento per un massimo di tre volte. Terminati i tentativi disponibili, comparirà un messaggio di errore (presente nel _break_ ). Se invece l'inserimento avviene correttamente, il log in viene correttamente effettuato. Successivamente, nel frammento _strict_ (in modo che gli eventi non possano essere interrotti), il gestore deve selezionare il " _Centro_ _Sportivo_ " da inserire e rendere quindi disponibile per le prenotazioni. Nella _neg_ si ricorda al gestore di non inserire all'interno del sistema un "_Centro_ _Sportivo_" già presente. Il gestore può poi inserire opzionalmente anche un "Campo" all'interno del frammento _opt_.
L'evento successivo è il log in del "Giocatore", che avviene nella stessa modalità del log in del gestore. Successivamente il giocatore può decidere se  prenotare un campo. A quel punto avviene una verifica per controllare se il campo sia libero. In caso contrario, verrà comunicato al giocatore che non è possibile la prenotazione. Se invece il campo è libero, al giocatore è concessa la possibilità di pagare direttamente online (_opt_). Il pagamento può essere rifiutato massimo 3 volte, al termine delle quali comparirà un messaggio di errore e dovrà riprovare. Se il pagamento è stato effettuato correttamente, il campo viene prenotato. Nel caso in cui rifiuti la possibilità di pagare online, potrà pagare direttamente in struttura.

### 3.2 Misurazioni   
calcolo di complessità (es. McCabe e H.)
### 3.3 Design pattern
## 4.	Testing
## 5.	Manutenzione
