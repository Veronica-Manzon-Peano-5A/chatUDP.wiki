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
