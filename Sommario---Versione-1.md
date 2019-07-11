Welcome to the Real-Time-MixedReality wiki!

L'informatica applicata alla realtà virtuale ha subito negli ultimi anni una forte crescita, grazie anche alle numerose applicazioni per smartphone, tablet e pc che ne fanno uso.
Dalla realtà virtuale con un breve passo si può passare alla realtà mista: definita come un intermezzo tra virtuale e reale, questo tipo di realtà sta diventando sempre più richiesta e trova applicazioni in molti ambiti, dal gaming alla medicina, passando per l'ingegneristica e la filmografia.
Lo scopo di questo progetto è quello di creare un'applicazione che permetta di costruire la realtà mista in maniera real-time, portabile e scalabile su tutti i dispotivi mobili.
Avendo a disposizione un cellulare Huawei P10 e un sensore a tempo di volo Pico Flexx, in questo progetto viene presentato il punto di partenza per l'applicazione, che consiste nella cattura e nell'allineamento temporale di due diversi stream dati.
L'ambiente di lavoro scelto è Android Studio, con codice scritto in Java e in C++, quest'ultimo inserito nel progetto come codice nativo accessibile tramite Java Native Interface(JNI).
Sono state create per ora due modalità alternative che l'utente può scegliere all'avvio dell'applicazione: una manuale ed una automatica.
Tramite modalità manuale, viene registrato un normale video per quanto riguarda la telecamera del cellulare ed un file dati per il sensore Pico.
Una volta che l'utente decide di terminare la ripresa, il video viene diviso in frames, che vengono salvati in un'apposita cartella sul cellulare, mentre il file contenente i dati di Pico viene diviso in più file di una diversa estensione, uno per ogni frame, contenente i dati della nuvola di punti registrata dal sensore. 
Per quanto riguarda la modalità automatica, invece, non appena telecamera e sensore vengono avviate, parte il salvataggio dei dati in due differenti buffer. I dati che vengono salvati nei buffer sono formati dal bitmap corrispondente al frame catturato e ad un timestamp fornito dal sistema di Android Studio.
Una volta finite le registrazioni, i frames vengono allineati temporalmente tramite una funzione apposita e poi salvati come immagini in una cartella per la loro visualizzazione.
La tecnica usata per l'allineamento temporale garantisce una buona affidabilità ed un tempo d'esecuzione che non incide sull'aspetto real time dell'applicazione.