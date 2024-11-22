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
### 1.3	Bozza GUI e implementazione DB
17/11/2024 - 24/11/2024    
In questo Sprint si sono dedicate molte energie per il perfezionamento dei primi due capitoli della documentazione, inoltre il team si è focalizzato molto sulla creazione di una prima bozza di interfaccia grafica: dopo aver scelto accuratamente il logo e lo sfondo dell'interfaccia è stata implementata una schermata di esso sfocata con la scritta "Clicca ovunque per continuare", una volta cliccato con il mouse la sfocatura scompare e al suo posto si presentano tre bottoni uno per il login e due per i due casi di registrazione (Gestore e Giocatore). In questa fase ci si è fermati fino all'inserimento dei dati nella fase di register e login con conseguente controllo della correttezza di essi. Per fare ciò il team di sviluppo ha deciso di utilizzare DB Browser for SQLite che ha permesso di avere un DataBase su cui affidarsi per le uniche operazioni implementate finora, ovvero login e register (maggiori dettagli sull'interfaccia grafica verranno forniti nel capitolo 2.2 ("Requisiti GUI").
    
   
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
Funzione per GUI:
###  **BackgroundPanel** 
*  Metodo BackgroundPanel:    
1. Come prima operazione, viene impostato il tema "_FlatLaf_", una delle cross platform open source _Look and Feel_ per Java Swing. Permette di ottenere un'interfaccia semplice, chiara ed elegante. I temi utilizzati nel nostro caso sono (_FlatLaf_) _Light_ e (_FlatLaf_) _Dark_.    
2. Successivamente si imposta la scritta visibile, con un intervallo di battito di 800 ms.   
3. Vengono poi creati diversi pannelli per la gestione delle viste, in particolare: _homePanel, mainPanel, loginPanel, playerRegisterPanel, managerRegisterPanel_. Si aggiungono i pannelli al "_Card Layout_" attraverso istruzioni del tipo:   
```  _cardPanel.add(NomePannello, "Nome")_ ``` .    Viene impostata la "HomePage" come vista principale:    
```  _cardLayout.show(cardPanel, "home"_ ``` .    
4. Viene impostato il layout del pannello principale:    
```  _setLayout(new BorderLayout()); add(cardPanel, BorderLayout.CENTER);_  ```      
e la sua dimensione iniziale:     
```  _setPreferredSize(new Dimension(800, 600));_ ```    


***

*  Metodo (Jpanel) createHomePanel:   
1. Viene inizialmente disegnata l'immagine sfocata che comparirà all'apertura dell'applicazione attraverso l'istruzione:    
``` 
_if (backgroundImage != null) {    
					g.drawImage(backgroundImage, 0, 0, getWidth(), getHeight(), this);   
				} else {    
					System.out.println("Immagine sfocata non trovata!");    
				}_     
```     
2. Si procede col disegno della scritta "MATCHPOINT" in alto, centrata, con contorno nero e stile moderno:    
```     
_Graphics2D g2d = (Graphics2D) g;    _
_g2d.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);_
```      
3. Si imposta il font "SansSerif", in grassetto, con dimensione pari a "100":    
```     
_Font modernFont = new Font("SansSerif", Font.BOLD, 100);     
g2d.setFont(modernFont);    
String matchPointText = "MATCHPOINT";     
				FontMetrics metrics = g2d.getFontMetrics(modernFont);     
				int x = (getWidth() - metrics.stringWidth(matchPointText)) / 2;     
				int y = 150;_
```       
Abbiamo inserito anche delle espressioni per rendere l'ombra della scritta più visibile e per il colore e sfumatura della stessa.   
4. Successivamente viene implementata la scritta "Clicca ovunque per continuare" (impostata in maiuscolo) che suggerisce all'utente di premere qualsiasi input sulla tastiera per procedere alla prossima schermata dell'applicazione. Il font è "Montserrat", il colore è nero (in grassetto):    
```     
 _if (isVisible) {    
					g.setColor(Color.BLACK);    
					g.setFont(new Font("Montserrat", Font.BOLD, 24));    
					String text = "Clicca ovunque per continuare!".toUpperCase();    
					FontMetrics metricsText = g.getFontMetrics();    
					int xText = (getWidth() - metricsText.stringWidth(text)) / 2;    
					int yText = (int) (getHeight() * 0.75);    
					g.drawString(text, xText, yText);   
				}_
```           
Si imposta il timer di lampeggiamento della scritta:    
```     
_blinkTimer = new Timer(blinkInterval, e -> {    
			isVisible = !isVisible;    
			blinkInterval = isVisible ? 300 : 800;    
			blinkTimer.setDelay(blinkInterval);    
			repaint();   
blinkTimer.start();_
```       
5. Viene caricata l'immagine sfocata a schermo:    
```     
_URL blurredImageUrl = getClass().getResource(blurredImagePath);    
		if (blurredImageUrl != null) {    
			this.backgroundImage = new ImageIcon(blurredImageUrl).getImage();    
		} else {    
			System.out.println("Errore nel caricamento dell'immagine : " + blurredImagePath);    
		}_
```                    
6. Si aggiunge il _mouseListener_ per l'input dell'utente:     
```          
 _panel.addMouseListener(new java.awt.event.MouseAdapter() {    
			public void mouseClicked(java.awt.event.MouseEvent e) {    
				cardLayout.show(cardPanel, "main")_
```                  
   
***

* Metodo createMainPanel:    
1. Viene disegnata l'immagine nitida:    
```     
 _if (clearImage != null) {    
	                g.drawImage(clearImage, 0, 0, getWidth(), getHeight(), this);_
```               
2. Viene disegnata la scritta "MATCHPOINT" (con le stesse caratteristiche del metodo precedente).    
3. Si procede al caricamento dell'immagine nitida sullo schermo:    
  ```     
_URL clearImageUrl = getClass().getResource(clearImagePath);     
	    if (clearImageUrl != null) {    
	        this.clearImage = new ImageIcon(clearImageUrl).getImage();     
	    } else {     
	        System.out.println("Errore nel caricamento dell'immagine : " + clearImagePath);    
	    }_
```                  
4. Impostazione gridBag ???    
5. Si procede con l'implementazione dei diversi bottone con cui l'utente (giocatore o gestore) potrà interagire per svolgere determinate azioni. Viene inizialmente creato uno spazio vuoto, ottenuto grazie all'implementazione di un pannello invisibile (per distaccare il nome dell'applicazione dai pulsanti sottostanti).    
5.1: Andando in ordine, sulla prima riga della griglia ????, compaiono due bottoni, uno a fianco all'altro: "_registerGiocatore_" e "_registerGestore_", che permettono la registrazione del Giocatore e del Gestore dei campi. Sono aggiunti a schermo rispettivamente con le seguenti istruzioni:     
```      
//Bottone registerGiocatore     
_gbc.gridx = 0;    
	    gbc.gridy = 1; // Riga successiva    
	    gbc.gridwidth = 1; // Reset larghezza    
	    gbc.anchor = GridBagConstraints.CENTER; // Allineamento centrale    
	    Dimension largeButtonSize = new Dimension(250, 80);    
	    JButton registerGiocatoreButton = createFlatButton("Register Giocatore",     
	        e -> cardLayout.show(cardPanel, "playerRegister"), largeButtonSize);    
	    panel.add(registerGiocatoreButton, gbc);_    
```     

```    
//Bottone registerGestore        
_gbc.gridx = 1; // Colonna successiva    
	    gbc.gridy = 1;    
	    JButton registerGestoreButton = createFlatButton("Register Gestore",     
	        e -> cardLayout.show(cardPanel, "managerRegister"), largeButtonSize);    
	    panel.add(registerGestoreButton, gbc);_
```         
5.2: Passando alla riga successiva, è presente il bottone "_login_", che permette il login sia ai giocatori che ai gestori (riconosciuti in base alle loro credenziali collegate nel Database):     
    
```   
//Bottone login     
_gbc.gridx = 0;
	    gbc.gridy = 2; // Riga successiva
	    gbc.gridwidth = 2; // Occupa entrambe le colonne
	    JButton loginButton = createFlatButton("Login", 
	        e -> cardLayout.show(cardPanel, "login"), new Dimension(250, 80));
	    panel.add(loginButton, gbc);_
```             

5.3: Infine, sull'ultima riga, è presente il bottone "_Quit_", che permette all'utente di uscire dall'applicazione:    
```     
//Bottone quit     
_gbc.gridx = 0;    
	    gbc.gridy = 3; // Riga successiva sotto il bottone "Login"    
	    gbc.gridwidth = 2; // Centrare il bottone     
	    JButton quitButton = createFlatButton("Quit",     
	        e -> System.exit(0), new Dimension(300, 40)); // Azione per chiudere l'applicazione     
	    quitButton.setForeground(Color.GRAY); // Sfondo grigio    
        quitButton.setBackground(Color.DARK_GRAY); // Sfondo al passaggio del mouse     
	    panel.add(quitButton, gbc);_        
```     

***

*  Metodo showPanel:    
Questo metodo permette di mostrare un pannello dato il suo nome:    
 ```     _try {    
			cardLayout.show(cardPanel, name);    
		} catch (Exception e) {    
			e.printStackTrace();_
```         

***

*   Metodo createFlatButton:    
Il metodo in questione comporta un aggiornamento dei pulsanti per renderli compatibili con il tema "_FlatLaf_" (viene anche aggiunto il _listener_ per i bottoni):    
```     
  _JButton button = new JButton(text);     
	    button.addActionListener(action);     
button.setFont(new Font("Arial", Font.BOLD, 22)); // Font più grande per i pulsanti più grandi    
	    button.putClientProperty("JButton.buttonType", "roundRect"); // Tipo di bottone arrotondato     
	    button.setBackground(new Color(32, 178, 170)); // Colore sfondo     
	    button.putClientProperty("JButton.hoverBackgroundColor", new Color(28, 144, 138)); // Colore al passaggio del mouse     
	    button.setForeground(new Color(220, 250, 245)); // Colore del testo    
	    button.setFocusPainted(false); // Rimuove il bordo al click     
	    button.setPreferredSize(size); // Dimensione personalizzata    
	    return button;_     
```     
###  **CreateGestorePanel**   

### 2.2 Requisiti GUI
Spiegazione interfaccia grafica e diagramma macchina stati GUI   
In questo paragrafo si approfondirà nel dettaglio le caratteristiche dell'interfaccia grafica con le relative giustificazioni.   
- **Logo**   
Il colore predominante del progetto è verde acqua, che risulta essere presente nel logo, nello sfondo e nei bottoni utilizzati nell'interfaccia grafica ed esso lega tutte le varie componenti GUI.
In primis il team ha scelto il logo del progetto che ha come dettaglio più evidente proprio un'icona che ricorda molto quella utilizzata dalla celebre Software Google Maps, ciò è stato scelto dal team di sviluppo proprio perché una funzionalità fondamentale di "MatchPoint" è proprio quella di proporre i campi nella zona in cui l'utente si trova per facilitare la ricerca ed evitare di dover fargli cercare manualmente il campo d'interesse. Dietro questo elemento vi è un globo che rappresenta il fatto che il software, nonostante in una prima fase di rilascio il team si è focalizzato principalmente sull'implementazione in Italia, mira a coprire tutta la Terra. Inoltre sono presenti delle palline che richiamano una buona parte degli sport praticati, come ad esempio la pallina di tennis al centro dell'elemento che ricorda quello di Google Maps. Ovviamente, come anticipato in precedenza, il colore predominante del logo è il verde acqua.
- **Sfondo**   
Una volta scelto il logo bisogna presentare una vera e propria schermata interattiva, ciò è stato possibile utilizzando SWING, sfruttando molto anche JFrame, JTextFIeld, JLabel e tutto ciò che ne consegue. In particolare il team ha scelto un'immagine  che riprendesse il colore principale del progetto con però uno sfondo che comprende uno sport che non è stato ancora preso in considerazione dal logo, ma predominante quando si parla di prenotazioni di campi, ovvero il calcio; infatti è presente una porta che richiama tale sport. Non si ha voluto mettere troppi elementi che avrebbero appesantito troppo lo sfondo e avrebbero reso l'interfaccia meno comprensibile e più incasinata. Sia il logo che questa immagine sono state fatte generare da un IA che ha disegnato ciò che il team ha specificatamente chiesto, in modo tale da avere un'immagine originale. (continuare spiegando la parte sfocata con la scritta...).  
- **Titolo**  
(scritta "MatchPoint")   
- **Bottoni Login e Register**   
(bottoni login, register gestore e register giocatore)   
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
