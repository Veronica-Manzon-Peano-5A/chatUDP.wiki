# **CHAT UDP CLIENT/SERVER**

Alla base della creazione di una chat UDP tra client e server c'è l'utilizzo dei SOCKET.
I socket sono un canale di comunicazione che permette di inviare e ricevere dati tra due o più host. Questo è possibile attraverso una coppia (IP,PORTA). 
Nel codice per inizializzare i socket e creare un collegamento bisogna usare la classe **DatagramSocket()**(fornita in automatico da NetBeans).

Nel caso del server, creo un socket e come parametro passo il numero di porta che serve per capire dove va ricevuto il pacchetto. Nel caso del client invece quando creo un socket non gli passo il numero di porta.
Codice per client:   
