# **CHAT UDP CLIENT/SERVER**

### SCOPO
Il progetto permette una chat tra più client, collegati ad un unico server, di comunicare tra loro.

Il client, rispetto al ClientEcho, deve rimanere sempre in ascolto anche se non invia nulla perché attraverso il server (anch'esso sempre in ascolto) può ricevere messaggi da altri utenti (client).

### MODIFICHE DA EFFETTUARE
1. L'utente deve poter aggiungere il proprio _username_ una volta stabilita la connessione al server, in modo da potersi distinguere da altri utenti client collegati in chat.
2. Aggiungere un' _interfaccia grafica_ per rendere la chat più user'friendly e quindi più semplice da utilizzare.
3. Inserire una funzione che _invia gli ultimi 10 messaggi_ presenti in chat a ciascun nuovo client che si connette al server.

### TEORIA DEI SOCKET
Alla base della creazione di una chat UDP tra client e server c'è l'utilizzo dei SOCKET.
**I socket sono un canale di comunicazione che permette di inviare e ricevere dati tra due o più host.** Questo è possibile attraverso una coppia (IP,PORTA). 
Nel codice per inizializzare i socket e creare un collegamento bisogna usare la classe **DatagramSocket()**(fornita in automatico da NetBeans).

Nel caso del server, creo un socket e come parametro passo il numero di porta che serve per capire dove va ricevuto il pacchetto. Nel caso del client invece quando creo un socket non gli passo il numero di porta.
Codice per client:   DatagramSocket socket = new DatagramSocket();
Codice per server:   DatagramSocket socket = new DatagramSocket(port);

## SERVER
Come abbiamo già detto il Server rimane sempre in ascolto e ha bisogno di un solo thread (necessario per la connessione).
La riga di codice utilizzata per far partire il thread è: **thread.start();** ma dobbiamo ricordarci che il metodo associato nel thread è **public void run()**.

Nella thread viene creata una classe _CLIENTS_ che memorizza l'indirizzo e la porta di tutti i clients che si collegano al server e servirà per poter inviare a tutti i client connessi i messaggi ricevuti da un client.
Nel metodo **run()** creo un buffer che contenga il messaggio ricevuto o da inviare e, usando la classe _DatagramPacket_, creo un datagramma usando il buffer.

_**CODICE:**_ DatagramPacket request = new DatagramPacket(buffer, buffer.length);

Dopo l'inizializzazione delle vari classi, il Server si metterà in attesa di ricevere messaggi e di conseguenza dopo aver salvato indirizzo e porta del client creerà una stringa (composta dal messaggio ricevuto) e lo invierà come risposta a tutti i client connessi.

**!!** Se il messaggio che si riceve è "quit", il client viene rimosso dalla chat e si scollega dal server. **!!**

## CLIENT
Nel creare una chat siamo partiti studiando il ClientEcho e su esso abbiamo riportato modifiche fino a farlo diventare una ClientChat. La differenza tra i due Client è:
* il ClientEcho dopo l'invio del messaggio non rimaneva più in ascolto mentre il ClientChat rimane sempre in ascolto anche se non invia nulla perché può ricevere altri messaggi (come gia detto prima).

Il progetto client è composto da tre classi (un main e due thread).
Il main si occupa di:
* inizializzare l'indirizzo IP (127.0.0.1 ---> localhost) e la porta;
* dopo aver creato un socket, avvia i due thread.

I due thread sono rispettivamente **SendUserInputToServer** e **ReceiveFromServerAndPrint** .
Il primo thread si occupa (come gia dice il nome) di prendere il messaggio del Client e inviarlo al Server. Crea un **buffer** nel quale, dopo averlo convertito in byte, inserisce il messaggio che l'utente ha inserito e in seguito crea un **datagramma** (con la classe DatagramPacket) inserendo come parametri il buffer, la sua lunghezza, l'indirizzo e la porta).

CODICE: userDatagram = new DatagramPacket(buffer, buffer.length, address, UDP_port);

Infine invia tutto il pacchetto al server.

Il secondo thread si occupa invece della ricezione dei messaggi dal server.
Inizialmente crea un buffer ([100]) e un datagramma (contenente il buffer) nel quale verrà poi inserito il messaggio ricevuto.
Infine il messaggio verrà trasformato in stringa e stampato in output.

### MODIFICHE APPORTATE
1. Nella classe **SendUserToServer** ho permesso all'utente di inserire il suo _username_ così da poter essere riconosciuto dagli altri client.
Quindi dopo aver inserito l'username da tastiera, ho dovuto unire nella variabile messaggio sia l'username che il messaggio da inviare.

CODICE:
 
        System.out.println("usarname: ");         
        
        String user= tastiera.nextLine();
        
        messaggio = user+": "+tastiera.nextLine();

2. La seconda modifica riportata è stata la possibilità di un nuovo client, che si collega al server, di **visualizzare gli ultimi 10 messaggi** .
Questo è stato possibile attraverso l'utilizzo di una _LinkedList_ dove vengono salvati e perennemente aggiornati gli ultimi 10 messaggi e al collegamento di un nuovo client vengono stampati in output attraverso un for.
Con l'utilizzo di un if/else controllo che la LinkedList contenga sempre 10 messaggi; in caso contrario aggiungo gli ultimi messaggi (questo quando si è all'inizio di un chat). Quando invece il client ha inviato un nuovo messaggio e la LinkedList contiene già 10 messaggi, devo rimuovere il primo inserito e inserire l'ultimo inviato.

3. L'ultima modifica che ho fatto è stata quella di inserire l'interfaccia grafica del Client. Inserendo un JFrame nel progetto client ho creato una semplice interfaccia grafica che permette di inserire il nostro username e il testo che io voglio inviare. Quando viene premuto il tasto INVIO attraverso una funzione stampa il messaggio in un'area chat creata apposta così: 

`**nome: testoMessaggio**`