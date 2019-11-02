# **CHAT UDP CLIENT/SERVER**

### SCOPO
Il progetto permette una chat tra più client, collegati ad un unico server, di comunicare tra loro.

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

